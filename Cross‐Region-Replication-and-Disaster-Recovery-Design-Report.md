### Saayam PostgreSQL platform: Virginia (US) ↔ Ireland (EU) 
**Scope:** Users data structure → replication method selection → disaster recovery (with authentication continuity)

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

In a single table, we mix **authentication identifiers** (email), **profile PII** (names, phone, address, location), and **operational attributes** (timezone, wizard fields). If we replicate this table as it is, we replicate restricted fields. If we exclude the table entirely, we break foreign keys and destroy operational usefulness of replicated data. So the table itself forced us into a selective replication strategy.

### 2.2 Our ID strategy eliminates collision risk and enables “coexistence”

We validated that our platform’s `user_id` is not a plain integer key. Instead, Virginia generates `SID-...` IDs via sequence and trigger:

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

Ireland uses a separate generator that produces `EU-...`.

**Architectural impact:** this prefix scheme is not cosmetic—it gives us an embedded “region namespace.” It means our Ireland database can safely store `SID-...` rows alongside `EU-...` rows with **no primary key collisions**. Without this property, we would have needed offset ranges, odd/even sequences, or a full UUID migration.

---

## 3. Replication Options Considered (and Why We Rejected Some)

### 3.1 Option A — RDS cross-region read replicas (Rejected)

**What it is:** physical replication of the entire instance/storage stream.

**Why it failed our requirements:** it is “all-or-nothing.” Even if the feature is reliable, it does not allow us to say “replicate everything except columns like `addr_ln1` and `last_location`.” Because our GDPR constraint is explicit—EU PII must not leave EU—this approach is structurally incompatible with selective data movement.

**Decision:** rejected due to lack of table/column filtering.

---

### 3.2 Option B — Excluding the Users table entirely (Rejected)

We initially asked: “Can we just exclude the `users` table from replication?” The answer became “not safely,” because our system has many tables referencing `users.user_id`. If we replicate child tables but omit parent rows, we get two bad outcomes:

1. **FK failures during replication** (if constraints are enforced).
2. **Orphaned rows and broken joins** (if we bypass constraints).

Operationally, this makes our Ireland dataset unreliable and reduces our DR value because we cannot resolve even the minimal identity needed for analytics, customer support, or continuity logic.

**Decision:** rejected because it either breaks replication or breaks integrity.

---

### 3.3 Option C — PostgreSQL native logical replication via publications (Partially viable, not selected)

This gives table-level selection:

```sql
-- Example concept (not our chosen final)
CREATE PUBLICATION pub_global FOR TABLE orders, logs, tickets;
-- Notice: users excluded or a shadow table used instead
```

**Why it was not selected as the primary solution:** it does not provide clean column-level filtering. To replicate only safe columns of `users`, we would need a “shadow table” or view materialization (e.g., `users_stub`) plus triggers on the target to merge into `users`. That introduces a custom replication framework (more objects, more edge cases, more maintenance during schema changes).

**Decision:** not selected because it increases custom operational complexity compared to a managed filter mechanism.

---

### 3.4 Option D — AWS DMS with CDC and transformation rules (Selected)

**What it gives us:** DMS can replicate tables logically, and crucially it can **remove or transform specific columns** before changes are applied on the target. That means our replication plane can become our **privacy enforcement boundary**.

**Core reason we selected it:** It is the only approach in our evaluated set that directly satisfies all three constraints simultaneously:

* preserve referential integrity (replicate `user_id` rows),
* block profile PII columns,
* still replicate authentication fields required for DR login.

---

## 4. Final Design: “Regional Master + Replicated Authentication-Capable Stubs”

### 4.1 What we decided Ireland should contain

In Ireland, our `users` table contains two classes of rows:

1. **EU users (`EU-...`)**: full profile and authentication, because Ireland is their home region.
2. **Virginia users (`SID-...`)**: **stub rows** that contain only the minimum fields we allow across regions.

The stub exists for two purposes:

* **Data integrity:** child tables referencing `SID-...` remain valid in Ireland.
* **DR login continuity:** if Virginia is unavailable, the user can still authenticate in Ireland using email/password or Google/Yahoo.

### 4.2 How we categorize `users` columns for replication

We explicitly separated columns into “Allowed in cross-region replication” vs “Blocked”.

**Allowed (replicate to Ireland for SID users):**

* `user_id` (required for FK integrity)
* `primary_email_address` (email login lookup)
* `password_hash` (direct login verification; hashed/salted)
* `oauth_provider`, `oauth_provider_id` (Google/Yahoo mapping)
* minimal operational control fields that affect access (e.g., `user_status_id`) if needed

**Blocked (stay regional):**

* identity/profile fields (`full_name`, `first_name`, `last_name`)
* contact details (`primary_phone_number`)
* address/location (`addr_ln1/2/3`, `city_name`, `zip_code`, `last_location`)
* profile media (`profile_picture_path`)
* sensitive flags/consents (`privacy_json`, if present)
* anything else we classify as PII or higher-risk personal data

This classification is the governance contract we enforce via DMS.

---

## 5. Implementation Details With Snippets and Explanations

### 5.1 Virginia schema changes to support authentication continuity

We identified a critical DR reality: if we replicate only IDs, Virginia users cannot log in during failover. Therefore we add minimal authentication fields to Virginia `users` (if not already present) so they can be replicated.

```sql
ALTER TABLE virginia_dev_saayam_rdbms.users
  ADD COLUMN IF NOT EXISTS password_hash VARCHAR(255) NULL,
  ADD COLUMN IF NOT EXISTS oauth_provider VARCHAR(50) NULL,
  ADD COLUMN IF NOT EXISTS oauth_provider_id VARCHAR(255) NULL;

CREATE INDEX IF NOT EXISTS idx_users_email
  ON virginia_dev_saayam_rdbms.users (primary_email_address);

CREATE INDEX IF NOT EXISTS idx_users_oauth
  ON virginia_dev_saayam_rdbms.users (oauth_provider, oauth_provider_id);
```

**Explanation:**

* `password_hash` enables email/password login without storing plaintext passwords.
* `oauth_provider` + `oauth_provider_id` lets our system map Google/Yahoo identity to our internal `user_id`.
* The indexes prevent a failover surge from turning login into a sequential scan problem.

---

### 5.2 Ireland trigger hardening so EU generator does not overwrite incoming SID IDs

Because Ireland has its own `EU-...` generator, we must ensure replicated inserts from Virginia do not get “EU-ified.” The correct trigger behavior is: **generate an ID only when `NEW.user_id` is NULL**.

```sql
CREATE OR REPLACE FUNCTION ireland_rdbms.generate_eu_if_missing()
RETURNS TRIGGER AS $$
BEGIN
  -- Preserve IDs arriving from replication (e.g., 'SID-...')
  IF NEW.user_id IS NOT NULL THEN
    RETURN NEW;
  END IF;

  -- Otherwise generate EU ID (placeholder for our EU logic)
  -- NEW.user_id := 'EU-00-...' || ...;
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS before_insert_users ON ireland_rdbms.users;

CREATE TRIGGER before_insert_users
BEFORE INSERT ON ireland_rdbms.users
FOR EACH ROW
EXECUTE FUNCTION ireland_rdbms.generate_eu_if_missing();
```

**Explanation:**
If we do not implement this guard, the Ireland trigger can overwrite `SID-...` with `EU-...`, which would instantly break foreign key references from replicated Virginia tables and destroy the identity mapping for DR login. This is a common multi-region pitfall when both regions have “generate ID on insert” triggers.

---

### 5.3 Ireland schema constraints: ensuring stub rows are insertable

If any PII columns are defined `NOT NULL` in Ireland, DMS will fail to insert stub rows. We therefore align Ireland schema constraints with our stub model.

Example (only apply where NOT NULL exists):

```sql
ALTER TABLE ireland_rdbms.users ALTER COLUMN full_name DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN primary_phone_number DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN addr_ln1 DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN city_name DROP NOT NULL;
ALTER TABLE ireland_rdbms.users ALTER COLUMN zip_code DROP NOT NULL;
```

**Explanation:**
Stub rows intentionally omit profile attributes. Schema must accept that omission, otherwise our replication “privacy filter” becomes a replication failure mechanism.

---

### 5.4 DMS mapping: include Users table, remove PII columns, keep auth bundle

Below is a representative DMS mapping approach. We include all tables (or all required operational tables), and then we add a set of column-level transformation rules for `users`.

```json
{
  "rules": [
    {
      "rule-type": "selection",
      "rule-id": "1",
      "rule-name": "IncludeAllTables",
      "object-locator": { "schema-name": "virginia_dev_saayam_rdbms", "table-name": "%" },
      "rule-action": "include"
    },

    {
      "rule-type": "transformation",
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
      "rule-id": "12",
      "rule-name": "Users_Remove_addr_ln1",
      "rule-target": "column",
      "object-locator": {
        "schema-name": "virginia_dev_saayam_rdbms",
        "table-name": "users",
        "column-name": "addr_ln1"
      },
      "rule-action": "remove-column"
    }

    // Repeat remove-column for addr_ln2, addr_ln3, city_name, zip_code,
    // last_location, profile_picture_path, gender, etc.
    // IMPORTANT: Do NOT remove primary_email_address, password_hash,
    // oauth_provider, oauth_provider_id (these are DR login essentials).
  ]
}
```

**Explanation:**
This JSON is our “privacy wall” expressed as code. DMS reads changes from Virginia, and before applying them to Ireland it strips prohibited columns. That ensures those fields never land in Ireland. Operationally, this mapping file becomes part of our compliance boundary and must be maintained under change control.

---

## 6. Disaster Recovery Architecture: What We Considered and Why We Chose This Model

### 6.1 DR concept we rejected: “ID-only stubs”

We initially considered replicating only `user_id` for Virginia users into Ireland, leaving all other attributes NULL. This would preserve foreign keys and allow replicated child rows to load. However, it fails our DR requirement: during a Virginia outage, our platform still needs to authenticate Virginia users, and authentication requires a lookup key and verification material (email/password hash or OAuth provider identifiers). ID-only stubs do not contain that information, so login would fail.

### 6.2 DR concept we rejected: “Exclude Users and bypass FK constraints”

We also considered excluding `users` entirely and bypassing FK checks to allow replication of child tables. This might keep replication running, but it produces a logically inconsistent dataset and makes Ireland significantly less useful during an incident. We would be trading short-term replication success for long-term operational confusion and degraded analytics, support, and application behavior.

### 6.3 Final DR model: “Authentication-capable stubs + graceful degradation”

Our final DR model is a controlled tradeoff: Ireland can authenticate Virginia users and serve most operational data, but it will not display or edit profile PII for those users because that data remains regional.

**What DR looks like in practice when Virginia is down:**

* A Virginia user hits Ireland.
* Login succeeds using:

  * `primary_email_address + password_hash` for direct login, or
  * `oauth_provider + oauth_provider_id` for Google/Yahoo login.
* The user can access replicated operational data (orders, requests, logs, etc.).
* Profile pages degrade gracefully: name/address/phone/location are unavailable and the UI shows a “limited mode” banner.

This achieves **availability without expanding the PII footprint** beyond what we intentionally allow for continuity.

---

## 7. Operational Runbook Summary (Failover / Failback)

### 7.1 Failover (Virginia → Ireland)

During a Virginia outage:

1. Our routing layer directs Virginia traffic to Ireland endpoints.
2. Ireland authenticates Virginia users using the replicated login bundle.
3. Our system enforces limited mode for `SID-...` users (profile features disabled or read-limited).
4. We monitor DMS replication lag and Ireland DB health.

### 7.2 Failback (Ireland → Virginia)

After Virginia recovery:

1. Validate Virginia DB integrity and application readiness.
2. Restore routing gradually to avoid oscillation.
3. Validate authentication and key user workflows.
4. Perform post-incident review: confirm DMS mappings still enforce privacy boundaries and no schema drift introduced risk.

---

## 8. Advantages and Disadvantages of the Final Chosen Design

### Advantages

This design preserves referential integrity in Ireland because `user_id` exists for all replicated Virginia child records. It enables real DR continuity because Virginia users can still authenticate in Ireland using either direct login or social login, without needing full profile replication. It also scales safely because our `SID-...` and `EU-...` namespaces avoid collision and overwrite risk.

### Disadvantages

The principal cost is governance and maintenance. Because we kept a single `users` table rather than physically splitting accounts vs profiles, our DMS “remove-column” rules must be maintained whenever schema changes occur. Any new PII column added to `users` must be explicitly blocked, or we risk unintentional replication. Our platform also must support limited-mode UX behavior during failover, since profile fields for remote users will be intentionally absent.

---

## 9. What We Recommend as the “Next Hardening Step” (Still within our current design)

To make this design auditable and safer long-term, we should implement two controls:

1. **A documented “PII column registry”** for `users` that lists what is replicated vs blocked, and ties directly to the DMS mapping file.
2. **A pre-deploy schema check** (CI gate) that detects new columns on `users` and fails deployments unless the DMS mapping is updated accordingly.

These controls reduce the risk that schema evolution breaks our compliance boundary.

---

If you paste the **Ireland `users` table DDL** (especially its trigger and any NOT NULL constraints), I will produce a **final, environment-ready script pack** in one consolidated output:

1. Virginia `ALTER TABLE` script (auth columns + indexes)
2. Ireland trigger-safe generator script (preserve incoming SID IDs)
3. Ireland constraint alignment script (nullable PII fields)
4. Full DMS mapping JSON listing every blocked column from your current `users` schema (not a template—explicit and auditable)
