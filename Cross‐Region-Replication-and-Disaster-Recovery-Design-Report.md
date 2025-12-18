### Saayam PostgreSQL platform: Virginia (US) ↔ Ireland (EU) 
**Scope:** Users data structure → replication method selection → disaster recovery (with authentication continuity)<br>
**Primary constraints:** GDPR residency (EU user data must not leave EU), Users table is referenced by many tables (FK integrity), mixed authentication (email/password + Google/Yahoo), region-unique IDs (`SID-…` vs `EU-…`).

### 1. Introduction

Our platform operates on two PostgreSQL instances: Virginia and Ireland, across multiple environments (dev, qa, stage, prod). We want operational continuity with multi-region resilience, but our system contains regulated personal data. The main requirement is that **EU user personal data must not leave the EU**. At the same time, our data model heavily references `users.user_id` from many tables. This means we cannot treat `users` as “optional” in replication without causing integrity or usability issues in downstream tables.

Our framework revolves around the following question:
1. **How do we represent users in each region so that referential integrity is preserved without replicating restricted PII?**
2. **Which replication mechanism allows us to selectively control what moves across regions (table/column-level)?**
3. **How do we provide disaster recovery behavior where Virginia users can still authenticate in Ireland if Virginia is down, without replicating full profiles?**

### 2. Users Table Structure Analysis (Virginia)

### 2.1 What our Virginia `users` table contains (and why it is not enough for replication)

Our Virginia table looks like:

```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.users (
    user_id VARCHAR(255) PRIMARY KEY,
    full_name VARCHAR(255) NULL,
    first_name VARCHAR(255) NULL,
    last_name VARCHAR(255) NULL,
    primary_email_address VARCHAR(255) NULL,
    primary_phone_number VARCHAR(255) NULL,
    addr_ln1 VARCHAR(255) NULL,
    city_name VARCHAR(255) NULL,
    zip_code VARCHAR(255) NULL,
    last_location point,
    time_zone VARCHAR(255) NULL,
    profile_picture_path VARCHAR(255) NULL,
    gender VARCHAR(255) NULL,
    language_1 VARCHAR(255) NULL,
    language_2 VARCHAR(255) NULL,
    language_3 VARCHAR(255) NULL,
    promotion_wizard_stage INT NULL,
    promotion_wizard_last_update_date TIMESTAMP,
    last_update_date TIMESTAMP,
    ...
);
```

In a single table, we mix **authentication identifiers** (email), **profile PII** (names, phone, address, location), and **operational attributes** (timezone, wizard fields). If we replicate this table as it is, we replicate restricted fields. If we exclude the table entirely, we break foreign keys and destroy the operational usefulness of replicated data. So the table schema is forcing us into a selective replication strategy.

### 2.2 Our Sequential generator eliminates collision risk and enables “coexistence”

Our `user_id` is not a plain integer key. Instead, Virginia generates `SID-...` IDs via sequence and trigger:

```sql
CREATE SEQUENCE virginia_dev_saayam_rdbms.user_id_seq START WITH 1 INCREMENT BY 1;

CREATE FUNCTION virginia_dev_saayam_rdbms.generate_sid()
RETURNS TRIGGER AS $$
DECLARE
    seq_id INT;
    new_id VARCHAR(20);
BEGIN
    seq_id := nextval('user_id_seq');
    new_id := 'SID-00-' || LPAD(FLOOR(seq_id / 1000000)::TEXT, 3, '0') || '-' ||
              LPAD(FLOOR((seq_id % 1000000) / 1000)::TEXT, 3, '0') || '-' ||
              LPAD((seq_id % 1000)::TEXT, 3, '0');
    NEW.user_id := new_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_users
BEFORE INSERT ON virginia_dev_saayam_rdbms.users
FOR EACH ROW EXECUTE FUNCTION virginia_dev_saayam_rdbms.generate_sid();
```

Ireland uses a separate generator that produces `EU-...`. This prefix gives us an embedded “region namespace.” It means our Ireland database can safely store `SID-...` rows alongside `EU-...` rows with **no primary key collisions**. Without this, we would have needed offset ranges, odd/even sequences, or a full UUID migration.

### 3. Replication Options Considered

### 3.1 RDS cross-region read replicas (Rejected)

**What it is:** Physical, block-level replication of the entire database storage.<br>
**Why it failed our requirements:** It is an "all-or-nothing" process. We cannot tell an RDS replica to "skip" specific columns like full_name or last_location.<br>
**Decision:** Rejected. It is structurally incompatible with GDPR because it would force a full transfer of PII across regions.

### 3.2 Excluding the Users table entirely

**What it is:** Replicating all operational tables (Orders, Logs) but skipping the users table.<br>
**Why it failed:** It breaks Referential Integrity. If an Order for user_id: SID-123 is replicated to Ireland, but the users table in Ireland has no record of SID-123, the database will throw a Foreign Key (FK) error.<br>
**Decision:** Rejected. It leads to orphaned rows and breaks all analytics and support features in the secondary region.

### 3.3 Option A — PostgreSQL native logical replication via publications
### What It Is: 
PostgreSQL Native Logical Replication is a database engine-level feature introduced in PostgreSQL 10+ that uses the Publication/Subscription model. Think of it as a "producer-consumer" pattern built directly into the database:<br>
_Publication (Producer):_ The source database (Virginia) declares which tables it wants to share.<br>
_Subscription (Consumer):_ The target database (Ireland) connects to Virginia and continuously pulls changes.<br>
_WAL Decoding:_ Virginia's Write-Ahead Log (the transaction journal) is decoded into logical change events (INSERT, UPDATE, DELETE) and streamed to Ireland.<br>
_The key limitation:_ It only works at the table level, not at the column level. You cannot tell PostgreSQL "replicate the users table but exclude the full_name column." It's all-or-nothing per table.

### What Happens? 
The Core Challenge GDPR Compliance:** Since you cannot filter columns natively, you must architect around this limitation by creating a "shadow table" or "stub table" in Virginia:<br>

Virginia Database:<br>
├── users (full profile with PII)<br>
│   ├── user_id: SID-001<br>
│   ├── full_name: "John Doe"<br>
│   ├── primary_email_address: "john@example.com"<br>
│   ├── password_hash: "$2b$12$..."<br>
│   ├── address: "123 Main St"<br>
│   └── phone: "+1-555-0100"<br>
│<br>
└── users_global_stub (authentication-only shadow table)<br>
    ├── user_id: SID-001<br>
    ├── primary_email_address: "john@example.com"<br>
    ├── password_hash: "$2b$12$..."<br>
    ├── oauth_provider: "google"<br>
    └── oauth_provider_id: "1234567890"<br>

The shadow table contains only the "safe" columns—the authentication bundle needed for DR login, but none of the PII fields like name, address, or phone.<br>

### Operational Reality: 
Every time a Virginia user updates their profile.
1. The main users table is updated
2. A trigger on the users table fires
3. The trigger updates the corresponding row in users_global_stub
4. PostgreSQL's logical replication then sends the users_global_stub change to Ireland
5. Ireland receives only the filtered data<br>

This means you're maintaining two versions of user data in Virginia at all times, synchronized via triggers. Instead, we can have another table for logon details and another for the rest of the PII, but we need JOINs for even a simple query. This needs a schema change with now setup.

### What Tools/Libraries You Need:
PostgreSQL 10+ (both regions), permission to modify wal_level and other replication parameters, REPLICATION privilege, pglogical extension (bidirectional), Database migration tool

### How it is Done:
**Phase 1: Virginia Configuration (Source Database)**<br>

_Step 1.1: Enable Logical Replication<br>_
```sql
ALTER SYSTEM SET wal_level = 'logical';
ALTER SYSTEM SET max_wal_senders = 10;
ALTER SYSTEM SET max_replication_slots = 10;
-- Restart the database instance
-- (AWS RDS: Reboot the instance from console)
```

_Step 1.2: Create the Shadow Table<br>_
```sql
CREATE TABLE virginia_dev_saayam_rdbms.users_global_stub (
    user_id VARCHAR(50) PRIMARY KEY,
    primary_email_address VARCHAR(255) NOT NULL,
    password_hash VARCHAR(255),
    oauth_provider VARCHAR(50),
    oauth_provider_id VARCHAR(255),
    user_status_id INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

_Step 1.3: Create the Synchronization Trigger<br>_
Function to sync main users table to stub table<br>
<br>
_Step 1.4: Initial Data Sync<br>_
Populate stub table with existing users<br>
<br>
_Step 1.5: Create the Publication<br>_
```sql
-- Create replication user
CREATE USER replication_user WITH REPLICATION PASSWORD 'secure_password_here';
GRANT SELECT ON ALL TABLES IN SCHEMA virginia_dev_saayam_rdbms TO replication_user;
-- Create publication with selective tables
CREATE PUBLICATION global_pub FOR TABLE 
    virginia_dev_saayam_rdbms.orders,
    virginia_dev_saayam_rdbms.users_global_stub,  -- NOT the main users table!
    virginia_dev_saayam_rdbms.transactions,
    virginia_dev_saayam_rdbms.logs,
    virginia_dev_saayam_rdbms.tickets;
```
**Phase 2: Ireland Configuration (Target Database)**<br>

_Step 2.1: Prepare the Target Schema<br>_
Ensure Ireland's users table can accept stub rows<br>
```sql
ALTER TABLE ireland_rdbms.users ALTER COLUMN full_name DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN primary_phone_number DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN addr_ln1 DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN city_name DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN zip_code DROP NOT NULL;
```

_Step 2.2: Harden the ID Generator Trigger<br>_
Prevent the EU generator from overwriting incoming SID IDs<br>
```sql
CREATE OR REPLACE FUNCTION ireland_rdbms.generate_eu_if_missing()
RETURNS TRIGGER AS $$
BEGIN
    -- If user_id already exists (from replication), preserve it
    IF NEW.user_id IS NOT NULL THEN
        RETURN NEW;
    END IF;
    
    -- Otherwise generate EU ID for locally-created users
    NEW.user_id := 'EU-00-' || nextval('user_id_seq')::TEXT;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_users
BEFORE INSERT ON ireland_rdbms.users
FOR EACH ROW
EXECUTE FUNCTION ireland_rdbms.generate_eu_if_missing();
```

_Step 2.3: Create Table Mapping Trigger<br>_
Since Virginia is replicating users_global_stub, but Ireland needs it in the users table. For that, create a local stub table to receive replicated data and then a trigger to merge stub data into the main users table in the Ireland region.<br>
<br>
_Step 2.4: Create the Subscription<br>_
```sql
CREATE SUBSCRIPTION global_sub
CONNECTION 'host=virginia-db-endpoint.us-east-1.rds.amazonaws.com 
           port=5432 
           dbname=virginia_prod 
           user=replication_user 
           password=secure_password_here
           sslmode=require'
PUBLICATION global_pub;
```

### Disaster Recovery:
_Scenario: Virginia Region Goes Down<br>_

**What Happens Automatically:**
* Ireland already contains stub rows for all Virginia users (SID-001, SID-002, etc.)
* Each stub row has primary_email_address, password_hash, and OAuth provider details
* Foreign keys from orders, transactions, and other tables remain valid because user_id exists

**DR Failover Steps:**
* Step 1: Route Traffic to Ireland
* Step 2: User Login During Outage managed at the Application and UI level
* Step 3: Monitor Replication Status

**Failback: Returning to Virginia<br>**
This is where native replication becomes very painful.

_The Problem:<br>_
During the outage, Virginia users continued using Ireland<br>
They might have:<br>
- Changed their passwords<br>
- Updated email addresses<br>
- Created new orders<br>
- Modified existing data<br>

This new data exists in Ireland, but NOT in Virginia<br>
PostgreSQL logical replication is unidirectional by default—it doesn't have built-in conflict resolution.<br>

_Manual Failback Process:_
- Step 1: Stop Ireland Writes<br>
- Step 2: Extract Changed Data<br>
- Step 3: Manually Sync Back to Virginia<br>
- Step 4: Verify Sync and Resume Normal Operations<br>
- Step 5: Resume Traffic to Virginia<br>

_The Risk:<br>_
Human error in the manual sync script can cause data loss or corruption. There's no automatic conflict detection if both regions modified the same record differently.

_Ongoing Maintenance Burden:<br>_
Every time you add a column to users in, one must always:<br>
- Decide if it's PII (should it be replicated?)<br>
- If safe to replicate: Add it to users_global_stub<br>
- Update the sync trigger to include the new column<br>
- Update the Ireland merge trigger<br>

### 3.4 Option B: AWS DMS with CDC and Transformation Rules
### What it is
AWS Database Migration Service (DMS) is a **managed cloud service** that acts as an intelligent middleware layer between your databases. Unlike native replication, where the databases talk directly to each other, DMS sits in the middle and provides these capabilities:

- **Change Data Capture (CDC)**: Continuously monitors Virginia's transaction log (like PostgreSQL's WAL) and detects every INSERT, UPDATE, DELETE
- **Transformation Engine**: Can modify data in-flight—rename columns, remove columns, filter rows, change data types
- **Schema Conversion**: Can even translate between different database engines (PostgreSQL → MySQL, Oracle → PostgreSQL, etc.)
- **Managed Infrastructure**: AWS handles the replication server hardware, scaling, patching, and monitoring

Think of DMS as a **programmable data firewall** that enforces your privacy rules as a governance boundary, not as a database feature you have to maintain.

### If chosen? - The Architecture
```
Virginia PostgreSQL (Source)
         ↓
    [DMS Replication Instance]
    - Reads WAL logs
    - Applies transformation rules (your "privacy filter")
    - Removes: full_name, phone, address, etc.
    - Keeps: user_id, email, password_hash, oauth fields
         ↓
Ireland PostgreSQL (Target)
- Receives "clean" stub rows
- All PII already stripped before arrival
```

**The Critical Difference:** There's no shadow table in Virginia. The main users table remains unchanged. DMS reads from the actual users table but strips prohibited columns before they leave the Virginia network.

**What team does?**

Backend:
* Work with normal PostgreSQL tables (no triggers, no shadow tables)
* Add new columns to users as usual
* Only need to update the DMS mapping JSON when adding PII fields

DevOps:
* Monitor a managed service (DMS console) instead of custom replication scripts
* AWS handles server patching, scaling, and failover of the DMS instance itself
* Clear audit logs showing exactly which columns were filtered

Compliance:
* The DMS mapping file becomes your "compliance artifact"—a single JSON document that explicitly lists what crosses regions
* Auditors can verify the configuration without reading trigger code

### What tools?
AWS Services (Core Requirements)
* AWS DMS Service: The replication engine itself
1. Replication Instance: An EC2 instance managed by AWS (you choose size: dms.c5.large, dms.r5.xlarge, etc.)
2. Source Endpoint: Connection details for Virginia PostgreSQL
3. Target Endpoint: Connection details for Ireland PostgreSQL
4. Replication Task: The job definition that runs continuously
* AWS VPC and Security Groups: Network connectivity
1. Security group rules allowing DMS → Virginia (port 5432)
2. Security group rules allowing DMS → Ireland (port 5432)
3. VPC peering or Transit Gateway for cross-region connectivity
* AWS IAM: Permissions
1. IAM role for DMS to access CloudWatch Logs
2. IAM role for DMS to access Secrets Manager (for database credentials)
* AWS CloudWatch: Monitoring
1. Logs for replication events
2. Metrics for replication lag, errors, throughput

Database Requirements
* PostgreSQL 10+ in both regions (DMS supports 9.4+ but newer is better)
* Amazon S3: DMS can log detailed CDC changes to S3 for audit purposes

### How is it done?
Phase 1: Virginia Database Preparation
Step 1.1: Enable Logical Replication
-- Enable WAL logical decoding (requires restart)
ALTER SYSTEM SET wal_level = 'logical';
ALTER SYSTEM SET max_wal_senders = 10;
ALTER SYSTEM SET max_replication_slots = 10;

-- For RDS: Modify parameter group, then reboot instance

Step 1.2: Add Authentication Columns
-- Ensure authentication fields exist
ALTER TABLE virginia_dev_saayam_rdbms.users
  ADD COLUMN IF NOT EXISTS password_hash VARCHAR(255) NULL,
  ADD COLUMN IF NOT EXISTS oauth_provider VARCHAR(50) NULL,
  ADD COLUMN IF NOT EXISTS oauth_provider_id VARCHAR(255) NULL;

-- Create indexes for DR login performance
CREATE INDEX IF NOT EXISTS idx_users_email
  ON virginia_dev_saayam_rdbms.users (primary_email_address);

CREATE INDEX IF NOT EXISTS idx_users_oauth
  ON virginia_dev_saayam_rdbms.users (oauth_provider, oauth_provider_id);

Step 1.3: Create DMS Replication User
-- Create dedicated user for DMS
CREATE USER dms_replication_user WITH PASSWORD 'secure_password_123';

-- Grant necessary permissions
GRANT CONNECT ON DATABASE virginia_prod TO dms_replication_user;
GRANT USAGE ON SCHEMA virginia_dev_saayam_rdbms TO dms_replication_user;
GRANT SELECT ON ALL TABLES IN SCHEMA virginia_dev_saayam_rdbms TO dms_replication_user;

-- Grant replication permission (required for CDC)
ALTER USER dms_replication_user WITH REPLICATION;

-- For future tables
ALTER DEFAULT PRIVILEGES IN SCHEMA virginia_dev_saayam_rdbms
  GRANT SELECT ON TABLES TO dms_replication_user;

Phase 2: Ireland Database Preparation
Step 2.1: Adjust Schema Constraints
-- Allow NULL values for PII columns (since they'll be stripped)
ALTER TABLE ireland_rdbms.users ALTER COLUMN full_name DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN first_name DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN last_name DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN primary_phone_number DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN addr_ln1 DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN addr_ln2 DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN city_name DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN zip_code DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN last_location DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN profile_picture_path DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN gender DROP NOT NULL;

Step 2.2: Harden ID Generator Trigger
-- Prevent EU generator from overwriting incoming SID IDs
CREATE OR REPLACE FUNCTION ireland_rdbms.generate_eu_if_missing()
RETURNS TRIGGER AS $$
BEGIN
    -- Critical: Check if ID already exists (from DMS replication)
    IF NEW.user_id IS NOT NULL THEN
        RETURN NEW;  -- Preserve SID-xxx IDs from Virginia
    END IF;
    
    -- Generate EU ID only for locally-created users
    NEW.user_id := 'EU-00-' || nextval('user_id_seq')::TEXT;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS before_insert_users ON ireland_rdbms.users;

CREATE TRIGGER before_insert_users
BEFORE INSERT ON ireland_rdbms.users
FOR EACH ROW
EXECUTE FUNCTION ireland_rdbms.generate_eu_if_missing();

Step 2.3: Create Target User for DMS
-- Create user that DMS will use to write to Ireland
CREATE USER dms_target_user WITH PASSWORD 'secure_password_456';

-- Grant write permissions
GRANT CONNECT ON DATABASE ireland_prod TO dms_target_user;
GRANT USAGE ON SCHEMA ireland_rdbms TO dms_target_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA ireland_rdbms TO dms_target_user;

-- For sequences (if needed)
GRANT USAGE, SELECT ON ALL SEQUENCES IN SCHEMA ireland_rdbms TO dms_target_user;
```
Phase 3: AWS DMS Setup
Step 3.1: Create Replication Instance**

Via AWS Console:
```
1. Navigate to AWS DMS Console
2. Click "Replication instances" → "Create replication instance"
3. Configure:
   - Name: virginia-to-ireland-replication
   - Instance class: dms.c5.xlarge (choose based on data volume)
   - Engine version: 3.5.2 or latest
   - Allocated storage: 100 GB (auto-scales if needed)
   - VPC: Select your VPC
   - Multi-AZ: Yes (for production)
   - Publicly accessible: No
4. Click "Create"

Via AWS CLI:
aws dms create-replication-instance \
  --replication-instance-identifier virginia-ireland-repl \
  --replication-instance-class dms.c5.xlarge \
  --engine-version 3.5.2 \
  --allocated-storage 100 \
  --vpc-security-group-ids sg-0123456789abcdef0 \
  --availability-zone us-east-1a \
  --multi-az \
  --no-publicly-accessible

Step 3.2: Create Source Endpoint (Virginia)
aws dms create-endpoint \
  --endpoint-identifier virginia-source \
  --endpoint-type source \
  --engine-name postgres \
  --server-name virginia-db.us-east-1.rds.amazonaws.com \
  --port 5432 \
  --database-name virginia_prod \
  --username dms_replication_user \
  --password 'secure_password_123' \
  --ssl-mode require \
  --postgres-settings '{
    "PluginName": "pglogical",
    "SlotName": "dms_cdc_slot"
  }'

Test the connection:
aws dms test-connection \
  --replication-instance-arn arn:aws:dms:us-east-1:123456789012:rep:ABC123 \
  --endpoint-arn arn:aws:dms:us-east-1:123456789012:endpoint:virginia-source

Step 3.3: Create Target Endpoint (Ireland)
aws dms create-endpoint \
  --endpoint-identifier ireland-target \
  --endpoint-type target \
  --engine-name postgres \
  --server-name ireland-db.eu-west-1.rds.amazonaws.com \
  --port 5432 \
  --database-name ireland_prod \
  --username dms_target_user \
  --password 'secure_password_456' \
  --ssl-mode require

Step 3.4: Create the Table Mapping (Privacy Filter)
Save this as dms-mapping.json:
{
  "rules": [
    {
      "rule-type": "selection",
      "rule-id": "1",
      "rule-name": "IncludeAllTables",
      "object-locator": {
        "schema-name": "virginia_dev_saayam_rdbms",
        "table-name": "%"
      },
      "rule-action": "include"
    },
    
    {
      "
rule-type": "transformation",
"rule-id": "10",
"rule-name": "Users_Remove_full_name",
"rule-target": "column",
"object-locator": {
"schema-name": "virginia_dev_saayam_rdbms",
"table-name": "users",
"column-name": "full_name"
},
"rule-action": "remove-column"
},
{
  "rule-type": "transformation",
  "rule-id": "11",
  "rule-name": "Users_Remove_first_name",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "first_name"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "12",
  "rule-name": "Users_Remove_last_name",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "last_name"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "13",
  "rule-name": "Users_Remove_primary_phone_number",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "primary_phone_number"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "14",
  "rule-name": "Users_Remove_addr_ln1",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "addr_ln1"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "15",
  "rule-name": "Users_Remove_addr_ln2",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "addr_ln2"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "16",
  "rule-name": "Users_Remove_addr_ln3",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "addr_ln3"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "17",
  "rule-name": "Users_Remove_city_name",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "city_name"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "18",
  "rule-name": "Users_Remove_zip_code",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "zip_code"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "19",
  "rule-name": "Users_Remove_last_location",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "last_location"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "20",
  "rule-name": "Users_Remove_profile_picture_path",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "profile_picture_path"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "21",
  "rule-name": "Users_Remove_gender",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "gender"
  },
  "rule-action": "remove-column"
},

{
  "rule-type": "transformation",
  "rule-id": "22",
  "rule-name": "Users_Remove_privacy_json",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "privacy_json"
  },
  "rule-action": "remove-column"
}

**IMPORTANT:** This JSON is our **compliance boundary**. The columns NOT listed here (like `user_id`, `primary_email_address`, `password_hash`, `oauth_provider`, `oauth_provider_id`) will be replicated. Everything explicitly removed will never reach Ireland.

Step 3.5: Create Replication Task
```bash
aws dms create-replication-task \
  --replication-task-identifier virginia-ireland-task \
  --source-endpoint-arn arn:aws:dms:us-east-1:123456789012:endpoint:virginia-source \
  --target-endpoint-arn arn:aws:dms:eu-west-1:123456789012:endpoint:ireland-target \
  --replication-instance-arn arn:aws:dms:us-east-1:123456789012:rep:virginia-ireland-repl \
  --migration-type full-load-and-cdc \
  --table-mappings file://dms-mapping.json \
  --replication-task-settings '{
    "Logging": {
      "EnableLogging": true,
      "LogComponents": [{
        "Id": "TRANSFORMATION",
        "Severity": "LOGGER_SEVERITY_DEFAULT"
      }]
    },
    "ControlTablesSettings": {
      "ControlSchema": "dms_control",
      "HistoryTimeslotInMinutes": 5
    },
    "FullLoadSettings": {
      "TargetTablePrepMode": "DROP_AND_CREATE",
      "MaxFullLoadSubTasks": 8
    },
    "ChangeDataCaptureSettings": {
      "BatchApplyEnabled": true,
      "ParallelApplyThreads": 4
    }
  }'
```

**Step 3.6: Start the Replication**
```bash
aws dms start-replication-task \
  --replication-task-arn arn:aws:dms:us-east-1:123456789012:task:ABC123 \
  --start-replication-task-type start-replication
```

### Disaster Recovery
Scenario: Virginia Region Outage

Outage Begins
Virginia PostgreSQL: ❌ Unreachable
DMS Replication Instance: ⚠️ Cannot read from source
Ireland PostgreSQL: ✅ Fully operational

**What Ireland Already Has:**
- Complete `users` table with SID-xxx rows (authentication bundle intact)
- Complete `orders`, `transactions`, `logs`, `tickets` tables with valid foreign keys
- **Replication lag at time of outage**: Typically 1-10 seconds (DMS CDC is near real-time)

---

**10:05 AM - Failover Decision**

**Step 1: Verify Ireland Data Integrity**
```sql
-- Check last replicated timestamp
SELECT MAX(updated_at) FROM ireland_rdbms.users WHERE user_id LIKE 'SID-%';
-- Result: 2025-12-18 09:59:58 (2 seconds before outage)

-- Check record counts match expected
SELECT COUNT(*) FROM ireland_rdbms.users WHERE user_id LIKE 'SID-%';
-- Expected: ~1,000,000 Virginia users

SELECT COUNT(*) FROM ireland_rdbms.orders WHERE user_id LIKE 'SID-%';
-- Expected: ~5,000,000 Virginia orders
```

**Step 2: Update DNS/Load Balancer**
```bash
# Route53 failover (can be automated with health checks)
aws route53 change-resource-record-sets \
  --hosted-zone-id Z3M3LMPEXAMPLE \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.yourapp.com",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [{"Value": "52.18.123.45"}]
      }
    }]
  }'
```

**Step 3: Enable Application DR Mode**
```python
# Feature flag in your application
DR_MODE = True  # Set via environment variable or config service

def get_user_profile(user_id):
    user = db.query("SELECT * FROM users WHERE user_id = %s", user_id)
    
    if DR_MODE and user.user_id.startswith('SID-'):
        # Limited profile mode
        return {
            'user_id': user.user_id,
            'email': user.primary_email_address,
            'can_login': True,
            'can_view_orders': True,
            'can_edit_profile': False,  # PII not available
            'dr_mode_message': 'Some profile features temporarily unavailable due to maintenance'
        }
    else:
        # Full profile for EU users or normal operations
        return {
            'user_id': user.user_id,
            'name': user.full_name,
            'email': user.primary_email_address,
            'phone': user.primary_phone_number,
            'address': f"{user.addr_ln1}, {user.city_name}",
            'can_login': True,
            'can_edit_profile': True
        }
```

---

**10:15 AM - User Login During Outage**

**Email/Password Login:**
```python
def authenticate_email_password(email, password):
    # Works because primary_email_address and password_hash were replicated
    user = db.query("""
        SELECT user_id, password_hash 
        FROM ireland_rdbms.users 
        WHERE primary_email_address = %s
    """, email)
    
    if user and bcrypt.verify(password, user.password_hash):
        return generate_session_token(user.user_id)
    return None

# Example: Virginia user logs in
authenticate_email_password('john@virginia-user.com', 'password123')
# Returns: SID-123456 (succeeds!)
```

**OAuth Login (Google/Yahoo):**
```python
def authenticate_oauth(provider, provider_user_id):
    # Works because oauth_provider and oauth_provider_id were replicated
    user = db.query("""
        SELECT user_id 
        FROM ireland_rdbms.users 
        WHERE oauth_provider = %s AND oauth_provider_id = %s
    """, provider, provider_user_id)
    
    if user:
        return generate_session_token(user.user_id)
    return None

# Example: Virginia user logs in with Google
authenticate_oauth('google', '1234567890abcdef')
# Returns: SID-123456 (succeeds!)
```

**User Experience:**
- Login: ✅ Works perfectly
- View orders: ✅ All Virginia orders visible
- View transactions: ✅ Full transaction history
- View profile name/address: ⚠️ "Profile temporarily unavailable"
- Edit profile: ⚠️ Disabled with friendly message

---

**10:30 AM - Monitor Replication Status**
```sql
-- Check DMS task status (via CloudWatch or API)
aws dms describe-replication-tasks \
  --filters Name=replication-task-arn,Values=arn:aws:dms:... \
  --query 'ReplicationTasks[0].Status'
-- Result: "stopped" (expected, since source is down)

-- Check last successful CDC timestamp
SELECT * FROM ireland_rdbms.dms_control.awsdms_changes_log
ORDER BY timestamp DESC LIMIT 10;
```

---

**2:00 PM - Virginia Recovers**

**Step 1: Verify Virginia Database Health**
```sql
-- Check Virginia is actually healthy
SELECT COUNT(*) FROM virginia_dev_saayam_rdbms.users;
SELECT pg_is_in_recovery();  -- Should be false
```

**Step 2: Resume DMS Replication**
```bash
# DMS will automatically resume from its checkpoint
aws dms start-replication-task \
  --replication-task-arn arn:aws:dms:us-east-1:123456789012:task:ABC123 \
  --start-replication-task-type resume-processing
```

**What happens:** DMS has been tracking its position (CDC checkpoint). It will:
1. Connect to Virginia
2. Read WAL logs from where it left off at 09:59:58 AM
3. Apply any changes that happened in Virginia during recovery (if any)

---

**2:10 PM - Identify Ireland-Written Data (Failback Prep)**

During the outage, Ireland was the active region. Any changes users made need to sync back to Virginia.
```sql
-- Find all SID users who changed data during outage window
SELECT 
    user_id,
    primary_email_address,
    password_hash,
    updated_at
FROM ireland_rdbms.users
WHERE user_id LIKE 'SID-%'
  AND updated_at BETWEEN '2025-12-18 10:00:00' AND '2025-12-18 14:00:00'
ORDER BY updated_at;

-- Example results:
-- SID-123456, john@example.com, $2b$12$newHash, 2025-12-18 11:30:00 (password change)
-- SID-789012, jane@example.com, $2b$12$newHash, 2025-12-18 12:15:00 (password change)
```

---

**2:15 PM - Create Reverse DMS Task (Failback)**

This is where **DMS shines over native replication**.
```bash
# Create reverse replication task (Ireland → Virginia)
aws dms create-replication-task \
  --replication-task-identifier ireland-to-virginia-failback \
  --source-endpoint-arn arn:aws:dms:eu-west-1:123456789012:endpoint:ireland-target \
  --target-endpoint-arn arn:aws:dms:us-east-1:123456789012:endpoint:virginia-source \
  --replication-instance-arn arn:aws:dms:us-east-1:123456789012:rep:virginia-ireland-repl \
  --migration-type cdc \
  --table-mappings '{
    "rules": [{
      "rule-type": "selection",
      "rule-id": "1",
      "rule-name": "IncludeSIDUsers",
      "object-locator": {
        "schema-name": "ireland_rdbms",
        "table-name": "users"
      },
      "rule-action": "include",
      "filters": [{
        "filter-type": "source",
        "column-name": "user_id",
        "filter-conditions": [{
          "filter-operator": "ste",
          "value": "SID-%"
        }]
      }]
    }]
  }' \
  --cdc-start-time "2025-12-18T10:00:00Z"  # Start from outage time
```

**Start failback replication:**
```bash
aws dms start-replication-task \
  --replication-task-arn arn:aws:dms:us-east-1:123456789012:task:FAILBACK123 \
  --start-replication-task-type start-replication
```

**What DMS does:**
1. Reads Ireland's WAL logs from 10:00 AM onwards
2. Identifies all changes to SID-xxx users
3. Applies those changes to Virginia
4. Handles conflicts automatically (last-write-wins by timestamp)

---

**2:30 PM - Verify Failback Sync**
```sql
-- Compare critical records between regions
-- Virginia check
SELECT user_id, password_hash, updated_at
FROM virginia_dev_saayam_rdbms.users
WHERE user_id IN ('SID-123456', 'SID-789012');

-- Ireland check (should match)
SELECT user_id, password_hash, updated_at
FROM ireland_rdbms.users
WHERE user_id IN ('SID-123456', 'SID-789012');

-- Verify counts
SELECT COUNT(*) FROM virginia_dev_saayam_rdbms.users WHERE updated_at > '2025-12-18 10:00:00';
SELECT COUNT(*) FROM ireland_rdbms.users WHERE user_id LIKE 'SID-%' AND updated_at > '2025-12-18 10:00:00';
```

---

**2:45 PM - Resume Normal Operations**

**Step 1: Stop Reverse Replication**
```bash
aws dms stop-replication-task \
  --replication-task-arn arn:aws:dms:us-east-1:123456789012:task:FAILBACK123
```

**Step 2: Route Traffic Back to Virginia**
```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z3M3LMPEXAMPLE \
  --change-batch '{
    "Changes": [{
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.yourapp.com",
        "Type": "A",
        "TTL": 60,
        "ResourceRecords": [{"Value": "54.23.45.67"}]
      }
    }]
  }'
```

**Step 3: Disable DR Mode**
```python
DR_MODE = False  # Update feature flag
```

**Step 4: Verify Forward Replication Resumed**
```bash
aws dms describe-replication-tasks \
  --filters Name=replication-task-arn,Values=arn:aws:dms:... \
  --query 'ReplicationTasks[0].Status'
# Should be "running"
```

---

### **6. Ongoing Maintenance and Operations**

#### **Adding a New Column to `users`**

**Scenario:** Your team adds a new column `loyalty_tier` to the users table.

**Step 1: Developer adds column in Virginia**
```sql
ALTER TABLE virginia_dev_saayam_rdbms.users
  ADD COLUMN loyalty_tier VARCHAR(20) DEFAULT 'bronze';
```

**Step 2: Schema propagates to Ireland (same DDL)**
```sql
ALTER TABLE ireland_rdbms.users
  ADD COLUMN loyalty_tier VARCHAR(20) DEFAULT 'bronze';
```

**Step 3: Decision - Is this PII?**
- **Not PII**: `loyalty_tier` is operational data, safe to replicate
- **Action**: Do nothing! DMS will automatically replicate it
- **Why**: The DMS mapping says "include all tables" and only explicitly removes certain columns

**If it WAS PII (e.g., `medical_condition`):**
```json
// Add to dms-mapping.json
{
  "rule-type": "transformation",
  "rule-id": "23",
  "rule-name": "Users_Remove_medical_condition",
  "rule-target": "column",
  "object-locator": {
    "schema-name": "virginia_dev_saayam_rdbms",
    "table-name": "users",
    "column-name": "medical_condition"
  },
  "rule-action": "remove-column"
}
```

**Update the DMS task:**
```bash
aws dms modify-replication-task \
  --replication-task-arn arn:aws:dms:... \
  --table-mappings file://dms-mapping-updated.json
```

---

#### **Monitoring DMS Health**

**CloudWatch Metrics to Watch:**
```bash
# Replication lag (how far behind is Ireland?)
aws cloudwatch get-metric-statistics \
  --namespace AWS/DMS \
  --metric-name CDCLatencySource \
  --dimensions Name=ReplicationInstanceIdentifier,Value=virginia-ireland-repl \
  --start-time 2025-12-18T00:00:00Z \
  --end-time 2025-12-18T23:59:59Z \
  --period 300 \
  --statistics Average

# Typical healthy values: 1-10 seconds
# Alert if > 60 seconds
```

**DMS Task Logs:**
```bash
# View transformation logs (shows which columns were removed)
aws logs filter-log-events \
  --log-group-name /aws/dms/tasks/virginia-ireland-task \
  --filter-pattern "TRANSFORMATION"

# Example log entry:
# [TRANSFORMATION] Removed column 'full_name' from table 'users' for row user_id='SID-123456'
```

**Database-Side Monitoring:**
```sql
-- Virginia: Check replication slot is active
SELECT slot_name, active, restart_lsn
FROM pg_replication_slots
WHERE slot_name = 'dms_cdc_slot';

-- Ireland: Check last received data
SELECT MAX(updated_at) FROM ireland_rdbms.users WHERE user_id LIKE 'SID-%';
```

---

### **7. Cost Comparison**

#### **Option A: Native Replication Costs**
- **Direct costs**: $0 (built into PostgreSQL)
- **Indirect costs**:
  - Developer time: 40-60 hours initial setup
  - Ongoing maintenance: 4-8 hours/month (trigger updates, schema changes)
  - Shadow table storage: ~20% additional database size
  - Risk cost: Potential data loss during manual failback

**Total estimated annual cost:** ~$15,000-25,000 in engineering time

#### **Option B: DMS Costs**
- **DMS replication instance**: ~$500-800/month (dms.c5.xlarge)
- **Data transfer**: ~$0.02/GB (Ireland → Virginia)
- **CloudWatch logs**: ~$50/month
- **Engineering time**:
  - Initial setup: 8-12 hours
  - Ongoing maintenance: 1-2 hours/month (just mapping updates)

**Total estimated annual cost:** ~$7,000-10,000 (mostly AWS services, minimal engineering)

**DMS is actually cheaper** when you factor in engineering time and reduced operational risk.

---

### **8. Key Advantages of DMS Over Native Replication**

| Aspect | Native Replication | AWS DMS |
|--------|-------------------|---------|
| **Column filtering** | Manual (shadow tables + triggers) | Native (JSON rules) |
| **Failback complexity** | High (manual SQL scripts) | Low (reverse DMS task) |
| **Audit trail** | Buried in trigger code | Clear CloudWatch logs |
| **Schema changes** | Requires trigger updates | Often automatic |
| **Conflict resolution** | Manual | Built-in (timestamp-based) |
| **Monitoring** | Custom scripts needed | Built-in CloudWatch |
| **Cross-engine support** | PostgreSQL only | Works with MySQL, Oracle, etc. |
| **Human error risk** | High (custom code) | Low (managed service) |

---

### **9. When to Choose Each Option**

**Choose Option A (Native Replication) if:**
- You have strong PostgreSQL DBA expertise in-house
- You want zero AWS service dependencies
- Your schema is very stable (few changes)
- You have strict latency requirements (native is ~100ms faster)
- Budget is extremely tight and engineering time is cheap

**Choose Option B (DMS) if:**
- You need strong compliance auditability
- Your schema changes frequently
- You value operational simplicity
- You want managed failback capabilities
- You might need to migrate to different database engines in the future
- You want to reduce human error in DR scenarios

This comprehensive breakdown should give you everything you need to make an informed decision and implement either solution. The key takeaway: **Option A gives you more control but requires more expertise; Option B gives you less to manage but with ongoing AWS costs.**