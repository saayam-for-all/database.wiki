The platform **Saayam For All** operates across three geographic regions:<br>
**Virginia, USA** - the primary/base region<br>
**Ireland, EU** - the EU-specific region<br>
**Stocklohm, EU** - the second EU-specific region<br>

The platform manages beneficiaries and volunteers, and helps with requests globally. The core schema challenge was: how to build a unified global system while keeping EU user data compliant with GDPR and data residency laws.

### What is Already There?
**Existing Setup:**
1. A user's table in Virginia with PII (name, email, phone, address, etc.)
2. A sequence generator generate_sid() that creates IDs in the format SID-00-XXX-XXX-XXX
3. Virginia handles Non-EU users; Ireland handles EU users (SID-EU-XXX-XXX-XXX)
4. All other tables (requests, actions, skills, volunteers_assigned, etc.) referenced user_id as a foreign key

**The Problem:<br>**
The existing user_id is both a database primary key and a regional identity marker. There was no concept of a "global" identifier that could safely travel across regions without carrying PII or violating compliance rules.

**The Core Issues Identified<br>**
**Issue 1** — Data Residency & GDPR of EU user PII (name, email, address) cannot legally rest in a US-based database. If you store an EU user's record in Virginia, you're violating data residency rules. But if Virginia can't see EU user data, how does it process help requests for those users?<br>
**Issue 2** — Foreign Key Constraints: All operational tables (requests, actions, comments) use user_id as a foreign key. If an EU user's user_id lives only in Ireland, Virginia can't link a help request to that user without breaking referential integrity.<br>
**Issue 3** — The Sequence Generator Clash Virginia's sequence generates SID-00-... and Ireland's generates SID-EU-.... You cannot insert one region's ID format into the other region's tables without breaking the sequence format validation.<br>
**Issue 4** — Disaster Recovery (DR) If Virginia goes down, Ireland must temporarily register all users (including Non-EU ones). But Ireland's sequence generator doesn't know where Virginia stopped. When Virginia comes back, how do you sync without creating duplicate IDs?

_Let's think of dealing with these core issues one by one._

### Issue 1 — Data Residency & GDPR of EU users
**Approach 1: Direct Unique ID<br>**
Just create **_a unique ID and insert it across all regions - no restriction on the ID_**, so that it can live anywhere. <br>
But it doesn't address how the ID is formatted to satisfy the existing sequence generators, how the foreign key constraints on user_id are handled. Vague - doesn't specify what happens structurally to dozens of tables.

**Approach 2: Composite Primary Key (global_id, user_id) in the Users table<br>**
Alter all operational tables to use a **_combination of two keys - the new global ID and the existing regional user_id_**. For EU users in Virginia, the user_id field would be filled with a static placeholder like EXTERNAL_EU. Keeps database constraints satisfied. Virginia can store EU user requests using the composite key. <br>
But it requires altering every operational table in every region - massive DDL refactoring. The placeholder string EXTERNAL_EU is messy; it doesn't play well with typed sequence generators. Every query now requires awareness of whether the row is a "real" user or a "placeholder" user, and adds complexity to joins and debugging.

**Approach 3: Shadow Profile Approach<br>**
When an EU user is created, Virginia's sequence generator still runs and **_creates a "shadow" user record_** (e.g., SID-00-001) — but this record contains zero PII. It only holds the user_id and a global_id column pointing to Ireland. All existing tables continue using user_id as normal. Zero changes to existing table structures. All foreign key relationships stay intact. The system functions exactly as it does today. <br>
But if the shadow record gets out of sync with Ireland, data consistency breaks silently.

**Approach 4: Complete Decoupling (Microservices Way)<br>**
**_Remove user_id as a foreign key_** from all global/operational tables entirely. **_Replace it with global_id_**. Keep user_id only in PII-heavy regional tables. Clean separation. Global tables do not know regional sequences. Virginia can accept records for any user in the world without needing their profile stored locally. <br>
Most invasive refactor — foreign key constraints must be dropped from many tables. Moves validation from the database layer to the application layer, increasing application-side risk, and requires careful handling to avoid "orphan" records in operational tables.

**Approach 5: The Global ID (GID) in a new table called global_users mapping table<br>**
A **_GID generated at the Volunteer_** Microservice level (not in the database). This is the universal token that represents a user across all regions. Contains zero PII. Is not tied to any sequence generator. Can safely live in Virginia, Ireland, or anywhere without compliance issues. Is generated before the database transaction begins, so it's available to insert into both users and the mapping table atomically.<br>
Why not generate it in the database? If you use a DB trigger to generate the GID, you create a hidden dependency. If you ever change databases, migrate schemas, or debug a DR incident, you'd need to account for that trigger. Service-layer generation is transparent and database-agnostic.<br>
But what about the situations of disaster recovery? How are we handling the sync process? There has to be a clear line of flow for the administrators and engineers, even before the implementation of the schema. There is no rethinking of maybe.

### Issue 2 — Foreign Key Constraints
For every operational record, there is a user_id link to connect to the details of that particular user. There is no possible way to store the record if that user_id isn't present anywhere for the link in the instance. Either we have to create a table (users, in our case) that has all the user_id of all the instances, even if the other attributes aren't stored, or have a globally recognized identifier. 

### Issue 3 & 4 — The Sequence Generator Clash and the Disaster Recovery Process
The existing generate_sid() sequence logic is:<br>
**_us-east-1:_** Virginia region generates **_SID-00-XXX-XXX-XXX_**<br>
**_eu-west-1:_** Ireland region generates **_SID-EU-XXX-XXX-XXX_**<br>

In a normal execution, the user_id would be created with their respective sequence generators in their respective instance. Then what happens in a disaster? How will the new traffic from Virginia to Ireland be handled? The answer to this is that the Ireland region always contains the Virginia user data, so the user creation to request handling of an existing Virginia user can be handled. 

But what about the **_new Virginia users created in the Ireland region?_**
One of the best approaches is having **_a dual sequence generator in the Ireland region_**. The existing generate_sid() sequence logic is kept intact but made smarter.

We can include an **_is_eu flag_** in the existing users table that is given by the volunteer microservice, which comes with the user details that need to be inserted. 

In the **_generator of the Ireland region_**: <br>
If **_is_eu = TRUE_**, it generates **_SID-EU-XXX-XXX-XXX_**<br>
If **_is_eu = FALSE_**, it generates **_SID-00-XXX-XXX-XXX_**

This avoids creating the user record as an EU type, and when the Virginia region is up again, during the sync up within that timeline, all the newly created Virginia users in Ireland will be copied to the Virginia region, and if any new records of Ireland users are created, their id's need to be figured out! The UID remains the regional primary key for PII-heavy tables. 

But there is an issue here: **_how would the database know what the last countdown for the Virginia user who was just created was when Virginia is down?_** If we don't know the last count, the sequence generator in Ireland would start from the beginning, creating duplicate records during sync-up. 

To prevent ID collisions during a disaster (when Ireland must register non-EU users), each region's sequence can be **_pre-allocated to a non-overlapping range_**.<br>
**_Virginia:_** sequence starts at **_1–1,000,000,000,000_** (1 trillion)<br>
**_Ireland:_** sequence starts at **_2,000,000,000,000-n_** (2 trillion)

This means,<br>
**_Virginia users in Virginia: SID-00-001-XXX-XXX_**<br>
**_Virginia users in Ireland (registered during DR): SID-00-002-XXX-XXX_**<br>
They can never collide, no matter how long Virginia is offline

The **_generate_sid() function's math_** also needs to be updated to support trillion-scale ranges by increasing the **_base divisors from 1,000,000 to 1,000,000,000_**.

This clears the creation of Virginia users in the Ireland region during a disaster. After the issue, during the sync-up, the Virginia users are copied back to the Virginia region using the **_Sequence Range Partitioning concept_**.

### Issue 1 — Data Residency & GDPR of EU users — Continued
Now coming back to Issue 1, if we entirely remove the user_id creation and have GID creation at the microservice level, all the regionally dependent tables would be left alone, need a different method to differentiate the users.<br>
That's why we are considering adding **_only the user_id of the Ireland region in the Virginia region during disaster_** for our schema-level implementation, considering the schema ID is not PII data that comes into GDPR. This would simplify the process, eliminating issue 2, backed by the sequence generators, instead of going around on the GID, their creation and maintenance. 

**NOTE:** The same concept can be applied to Ireland Disaster Recovery process. When the Ireland region is down, all the newly created users' records should be stored in the Stocklohm first. Instead of having a dual sequence generator, we can have an Ireland region sequence generator with the Sequence Range Partitioning concept.

### Conclusion:
We are not going to remove the **_user_id_** as the primary key. Keep the user_id as our key point with an **_is_eu_** flag for support. 

In the Virginia region, the user_id will have a sequence generator that creates the non-EU users. And all the Ireland region users' user_ids will be stored in the Virginia Users' table for the operational table to work. When the Virginia region is down, the new Virginia users are created in the Ireland region, which has a dual sequence generator and a different starting count of user_ids. When the region is up again, the details are copied back to the Virginia region. Any newly created Ireland users' user_ids will also be synced. When the Ireland region is down, the Stocklohm region created the EU users with a different starting count of EU IDs. When the region is up, all the EU user records created would be copied to the Ireland region, and their IDs are stored in the Users table of the Virginia region.

The is_eu check is really only meaningful during user creation routing, and that routing decision is made by the Volunteer Microservice — not the database.

### Complete User creation workflow

**Normal operation: non-EU 'A' user**
1. The volunteer team gets the user data with the region confirmation.
2. Service checks is_eu = FALSE → goes for DB connection - Virginia
3. Opens a database transaction (BEGIN)
4. Inserts 'A' into the users table → trigger generates user_id and flag as FALSE.
5. Commits (COMMIT)
6. During the sync-up, this record is stored in the Ireland region and the Stocklohm region at their own Asynchronous Replication.

**Normal operation: EU 'B' user**
1. The volunteer team gets the user data with the region confirmation.
2. Service checks is_eu = TRUE → goes for DB connection - Ireland
3. Opens a database transaction (BEGIN)
4. Inserts 'A' into the users table → trigger generates user_id and flag as TRUE.
5. Commits (COMMIT)
6. Insert the user_id created in Ireland into the Virginia users table using API/ another transaction, maintaining the CAP theorem.
7. During the asynchronous replication, this record is stored in the Stocklohm region.

**Virginia goes offline: non-EU 'C' user**
1. The volunteer team gets the user data with the region confirmation.
2. Service checks is_eu = FALSE → goes for DB connection - Ireland as Virginia is unreachable 
3. Opens a database transaction (BEGIN)
4. Inserts 'A' into the users table with Ireland's trigger generating SID-00-002-XXX (from its 2-trillion range)
5. Commits (COMMIT)
6. During the asynchronous replication, this record is stored in the Stocklohm region.
7. When the Virginia region is up, sync back the record to the Virginia region. 

### Table Classification
Based on the full DDL list, every table was classified into three categories:<br>
_Static Reference tables (no user link needed):_ country, state, city, help_categories, request_status, request_priority, sla, notification_types, identity_type, and others — these are global lookup tables with no user identity.<br>
_PII related (stay regional, contain PII or sensitive operational data):_ user_locations, volunteer_locations, user_availability, volunteer_applications, volunteer_details, user_additional_details, user_signoff, volunteer_rating, user_notification_preferences, user_notification_status, notifications<br>
_Operational tables (global operational tables, cross-region safe):_ request, action, volunteers_assigned, user_skills, org_skills, help_categories_map, user_category, fraud_requests, req_add_info, req_comments, request_for, request_isleadvol, user_org_map, organizations, volunteer_organizations

### Things to be noted
**The users Table (Regional PII Management)**<br>
This is the most critical change.<br>
**_Virginia:_** This table will now serve as a "Global Registry" of sorts. While it only stores PII for non-EU users, it will now also store the user_id records for EU users (without their PII) to satisfy foreign key constraints for operational tables.<br>
**_Ireland:_** This table remains the primary store for EU user PII.<br>
**_Schema Change:_**Implementing an is_eu boolean flag in all the regions of the Users table. This flag is essential for the application layer to determine whether to route a record to Virginia or Ireland during user creation.

`ALTER TABLE virginia_dev_saayam_rdbms.users `<br>
`ADD COLUMN is_eu BOOLEAN DEFAULT FALSE;`

`ALTER TABLE ireland_dev_saayam_rdbms.users ` <br>
`ADD COLUMN is_eu BOOLEAN DEFAULT TRUE;`

`ALTER TABLE stocklohm_dev_saayam_rdbms.users ` <br>
`ADD COLUMN is_eu BOOLEAN DEFAULT TRUE;`

**Operational Tables (Foreign Key Integrity)**<br>
Tables such as request, action, volunteers_assigned, and req_comments are classified as Global Operational Tables.<br>
**_Change:_** Because we are keeping user_id as the primary key and foreign key, these tables do not require a massive DDL refactor.<br>
**_Workflow:_** To maintain referential integrity, when an EU user is created in Ireland, the user_id must be asynchronously (or via API) inserted into the Virginia users table. This ensures that when a global admin in Virginia looks at an action or request record, the database doesn't throw a foreign key violation error, even though the actual PII for that user resides securely in Ireland.

**Disaster Recovery (DR) and Sequence Ranges:**<br>
To prevent the "Sequence Generator Clash" (Issue 3 & 4), the sequence logic inside ddl_users.sql must be updated to support Sequence Range Partitioning<br>
**_Virginia Sequence Range_**: $1$ to $1,000,000,000,000$ (1 Trillion).<br>
**_Ireland Sequence Range:_** $2,000,000,000,000$ and above.<br>
**_Impact:_** If Virginia goes down, Ireland takes over registration of non-EU users using the $2$ Trillion+ range. This prevents ID collisions when the regions eventually sync back up.

**_The sequence generator code is in progress._**<br>
**Version 1: Hardcoded Prefix (SID-00-002-...)**<br>
This approach simply sets the prefix string manually. It is the most robust because it doesn't care what the underlying seq_id value is.<br>
Output: SID-00-002-004-010-003<br>
Why: You essentially tell the trigger: "Any non-EU user created here is an Ireland-DR user, so prefix with 002."

**Version 2: Keep the Trillion**<br>
This version uses a divisor of 1,000,000,000 (1 billion) to ensure the first 002 is captured.<br>
Math:2,000,004,010,003 / 1,000,000,000 = 2,000 (This results in 2000, which is 4 digits).<br>
Fix: To keep it to 3 digits, must accept that the "2" in 2 trillion is the marker. If we want 3 digits, calculate (seq_id / 1,000,000,000) % 1000.Output: SID-00-002-004-010-003<br>
Risk: Extremely fragile. If the sequence ever crosses into the 3-trillion range, we need to rewrite the math.

**Version 3: Reduced (Math-Based)**<br>
This uses the existing 1,000,000 divisor. As identified, LPAD truncates the larger magnitude.<br>
Output: SID-00-004-010-003<br>
Why: The trillions part (2,000,000) is stripped away by the modulo/division math used to fit the number into the 3-digit segments.

**_Still figuring out the generator approach: Is having the trillion-digit placeholder good for the platform?_** <br>
STD-00-000-XXX-XXX-XXX-XXX (Virginia created)<br>
STD-00-002-XXX-XXX-XXX-XXX (Ireland created)<br>
The Difference in Structure<br>
Current format: SID-00-002-XXX-XXX-XXX (3 segments, 9 Xs).<br>
The format you asked about: STD-00-002-XXX-XXX-XXX-XXX (4 segments, 12 Xs).<br>

If we want to use the format with 4 segments, you would need to:<br>
Modify the Trigger: Add a fourth || '-' || LPAD(...) block to the ID generation function.<br>
Update the Divisor Logic: To fill 4 segments (12 digits total), adjust the math so that the seq_id is divided and modulo-ed across four buckets instead of three.<br>

**_Hardcode prefix way_**<br>
`CREATE SEQUENCE ireland_dev_saayam_rdbms.seq_ireland_user_id START WITH 2000000000000 INCREMENT BY 1;`<br>
<br>
`CREATE OR REPLACE FUNCTION generate_sid_4seg()`<br>
`RETURNS TRIGGER AS $$`<br>
`DECLARE`<br>
    `seq_id BIGINT;`<br>
    `new_id TEXT;`<br>
    `region_prefix TEXT;`<br>
`BEGIN`<br>
    `-- 1. Determine region prefix (Hardcoded for safety)`<br>
    `-- In Virginia, use '001'; in Ireland, use '002'; in Stocklohm, use '003'`<br>
    `region_prefix := '002'; `<br>
<br>
    `-- 2. Get the next sequence value`<br>
    `seq_id := nextval('seq_non_eu_user_id'); `<br>
    <br>
    `-- 3. Format into 4 segments (12 digits total)`<br>
    `-- Example Output: STD-00-002-000-004-010-003`<br>
    `new_id := 'STD-00-' || region_prefix || '-' || `<br>
              `LPAD(FLOOR((seq_id % 1000000000000) / 1000000000)::TEXT, 3, '0') || '-' || `<br>
              `LPAD(FLOOR((seq_id % 1000000000) / 1000000)::TEXT, 3, '0') || '-' || `<br>
              `LPAD(FLOOR((seq_id % 1000000) / 1000)::TEXT, 3, '0') || '-' || `<br>
              `LPAD((seq_id % 1000)::TEXT, 3, '0');`<br>
<br>
    `NEW.user_id := new_id;`<br>
    `RETURN NEW;`<br>
`END;`<br>
`$$ LANGUAGE plpgsql;`<br>


1. Update CREATE SEQUENCE:<br>
Ensure every region has a sequence that starts at a unique "Trillion" block to guarantee no collisions:<br>
Virginia: START WITH 1000000000000 (1 Trillion)<br>
Ireland: START WITH 2000000000000 (2 Trillion)<br>

2. Synchronize All Regions:<br>
Deploy the generate_sid_4seg() function to every database instance. Each region's version of the function must have its own region_prefix hardcoded (e.g., 001 for Virginia, 002 for Ireland).

3. Update Foreign Keys:<br>
Format of the user_id is changed, ensure that all FOREIGN KEY constraints (like in request or volunteers_assigned) are configured with ON UPDATE CASCADE. This ensures that if we ever need to perform a cleanup or batch update, the references remain intact.

4. Database Migration:<br>
user_id is a PRIMARY KEY; one cannot simply ALTER the existing data without dropping dependent foreign keys first. 
* Create the new function.
* Adding the new logic to a new column (e.g., new_user_id).
* Updating dependent tables.
* Swapping the primary key.

_Pros:_ It is decoupled from the sequence math. One can change the sequence to start at 2,050,000,000,000 if we need to, and the ID would still cleanly say STD-00-002-.... It prevents "math drift," where a sequence change accidentally changes the ID prefix.<br>
_Cons:_ Have to manually edit the function if ever add another region

**_Mathematical Extraction (No Hardcoding)_**<br>
This approach calculates the prefix from the seq_id itself. It is fully dynamic.<br>

`-- Logic: (seq_id / 1,000,000,000,000) extracts the trillion-scale digit`<br>
`region_prefix := LPAD(FLOOR(seq_id / 1000000000000)::TEXT, 3, '0');`<br>
<br>
`new_id := 'STD-00-' || region_prefix || '-' || `<br>
          `LPAD(FLOOR((seq_id % 1000000000000) / 1000000000)::TEXT, 3, '0') || '-' || ...`<br>

_Pros:_ If decided to change the sequence start value later, the ID string updates automatically.<br>
_Cons:_ It is slightly more CPU-intensive (though negligible in Postgres) and requires that the sequence start exactly at a multiple of a trillion to look "clean" (e.g., starting at 2,000,000,000,000 gives you 002).















