**[ireland_alignment_pallavi.sql](https://github.com/user-attachments/files/31890542/ireland_alignment_pallavi.sql)**

Need to review the parts of sections 13 & 14 and 9 (for the automatic seq generators)

### Sequence Generator - **Users**
```sql
-- ============================================================
-- IRELAND
-- Normal EU -> SID-EU-, range 1 → 20B
-- DR Virginia (non-EU failover) -> SID-00-, range 20B → 40B
-- ============================================================

CREATE SEQUENCE ireland_dev_saayam_rdbms.user_id_eu_seq
START WITH 1
INCREMENT BY 1
MINVALUE 1
MAXVALUE 19999999999
NO CYCLE;

CREATE SEQUENCE ireland_dev_saayam_rdbms.user_id_dr_seq
START WITH 20000000000
INCREMENT BY 1
MINVALUE 20000000000
MAXVALUE 39999999999
NO CYCLE;

CREATE OR REPLACE FUNCTION ireland_dev_saayam_rdbms.generate_sid()
RETURNS TRIGGER AS $$
DECLARE
seq_id BIGINT;
padded TEXT;
prefix TEXT;
BEGIN
IF NEW.is_eu THEN
seq_id := nextval('ireland_dev_saayam_rdbms.user_id_eu_seq');
prefix := 'SID-EU-';
ELSE
seq_id := nextval('ireland_dev_saayam_rdbms.user_id_dr_seq');
prefix := 'SID-00-';
END IF;
padded := LPAD(seq_id::TEXT, 15, '0');
NEW.user_id := prefix ||
SUBSTRING(padded FROM 1 FOR 3) || '-' ||
SUBSTRING(padded FROM 4 FOR 3) || '-' ||
SUBSTRING(padded FROM 7 FOR 3) || '-' ||
SUBSTRING(padded FROM 10 FOR 3) || '-' ||
SUBSTRING(padded FROM 13 FOR 3);
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_users
BEFORE INSERT ON ireland_dev_saayam_rdbms.users
FOR EACH ROW
EXECUTE FUNCTION ireland_dev_saayam_rdbms.generate_sid();

-- ============================================================
-- STOCKHOLM
-- DR Virginia (non-EU failover) -> SID-00-, range 40B → 60B
-- DR Ireland (EU failover) -> SID-EU-, range 20B → 40B
-- ============================================================

CREATE SEQUENCE stockholm_dev_saayam_rdbms.user_id_dr_seq
START WITH 40000000000
INCREMENT BY 1
MINVALUE 40000000000
MAXVALUE 59999999999
NO CYCLE;

CREATE SEQUENCE stockholm_dev_saayam_rdbms.user_id_eu_dr_seq
START WITH 20000000000
INCREMENT BY 1
MINVALUE 20000000000
MAXVALUE 39999999999
NO CYCLE;

CREATE OR REPLACE FUNCTION stockholm_dev_saayam_rdbms.generate_sid()
RETURNS TRIGGER AS $$
DECLARE
seq_id BIGINT;
padded TEXT;
prefix TEXT;
BEGIN
IF NEW.is_eu THEN
seq_id := nextval('stockholm_dev_saayam_rdbms.user_id_eu_dr_seq');
prefix := 'SID-EU-';
ELSE
seq_id := nextval('stockholm_dev_saayam_rdbms.user_id_dr_seq');
prefix := 'SID-00-';
END IF;
padded := LPAD(seq_id::TEXT, 15, '0');
NEW.user_id := prefix ||
SUBSTRING(padded FROM 1 FOR 3) || '-' ||
SUBSTRING(padded FROM 4 FOR 3) || '-' ||
SUBSTRING(padded FROM 7 FOR 3) || '-' ||
SUBSTRING(padded FROM 10 FOR 3) || '-' ||
SUBSTRING(padded FROM 13 FOR 3);
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_users
BEFORE INSERT ON stockholm_dev_saayam_rdbms.users
FOR EACH ROW
EXECUTE FUNCTION stockholm_dev_saayam_rdbms.generate_sid();
```

### Sequence Generator - **Requests**
```sql
-- ============================================================
-- IRELAND (DR Virginia) — REQ-, range 1T → 1,999,999,999,999
-- ============================================================

CREATE SEQUENCE ireland_dev_saayam_rdbms.request_id_dr_seq
START WITH 1000000000000
INCREMENT BY 1
MINVALUE 1000000000000
MAXVALUE 1999999999999
NO CYCLE;

CREATE OR REPLACE FUNCTION ireland_dev_saayam_rdbms.generate_req_id()
RETURNS TRIGGER AS $$
DECLARE
seq_id BIGINT;
padded TEXT;
BEGIN
seq_id := nextval('ireland_dev_saayam_rdbms.request_id_dr_seq');
padded := LPAD(seq_id::TEXT, 13, '0');
NEW.req_id := 'REQ-' ||
SUBSTRING(padded FROM 1 FOR 3) || '-' ||
SUBSTRING(padded FROM 4 FOR 3) || '-' ||
SUBSTRING(padded FROM 7 FOR 3) || '-' ||
SUBSTRING(padded FROM 10 FOR 4);
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_requests
BEFORE INSERT ON ireland_dev_saayam_rdbms.requests
FOR EACH ROW
EXECUTE FUNCTION ireland_dev_saayam_rdbms.generate_req_id();
```

### Sequence Generator - **Organizations**
```sql
-- ============================================================
-- IRELAND (DR Virginia) — ORG-, range 1T → 1,999,999,999,999
-- ============================================================

CREATE SEQUENCE ireland_dev_saayam_rdbms.org_id_dr_seq
START WITH 1000000000000
INCREMENT BY 1
MINVALUE 1000000000000
MAXVALUE 1999999999999
NO CYCLE;

CREATE OR REPLACE FUNCTION ireland_dev_saayam_rdbms.generate_org_id()
RETURNS TRIGGER AS $$
DECLARE
seq_id BIGINT;
padded TEXT;
BEGIN
seq_id := nextval('ireland_dev_saayam_rdbms.org_id_dr_seq');
padded := LPAD(seq_id::TEXT, 13, '0');
NEW.org_id := 'ORG-' ||
SUBSTRING(padded FROM 1 FOR 3) || '-' ||
SUBSTRING(padded FROM 4 FOR 3) || '-' ||
SUBSTRING(padded FROM 7 FOR 3) || '-' ||
SUBSTRING(padded FROM 10 FOR 4);
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_organizations
BEFORE INSERT ON ireland_dev_saayam_rdbms.organizations
FOR EACH ROW
EXECUTE FUNCTION ireland_dev_saayam_rdbms.generate_org_id();
```

## Timeline Followed
_First Call: 9/6/2026 - 10:19 PM_ Exec, Leads, Microservices

_Second Call with poll to microservices - 9/7/2026 - 4:14 AM_ Exec, Leads

### Modifications
_Section 1: RENAME TABLES_ - 10:51 PM IST

_Section 2: ADD MISSING COLUMNS_ - 11:07 PM IST

_Section 3: RENAME / RELABEL COLUMNS_ - 11:09 PM IST

_Section 4: COLUMN TYPE / LENGTH FIXES_ - 11:11 PM IST

_Section 5: last_updated_at PRECISION FIX  (timestamp -> timestamp(6))_ - 11:13 PM IST

_Section 6: NOT NULL / DEFAULT FIXES_ - 11:15 PM IST

_Section 7: ADD MISSING CONSTRAINTS (PK / UNIQUE / FK)_ - 11:16 PM IST

_Section 8: ADD MISSING INDEXES_ - 11:16 PM IST

_Section 9: SEQUENCES_ - 11:24 PM IST

_Section 10: FUNCTION_  -  generate_fraud_req_id() - 11:24 PM IST

_Section 11: TRIGGERS_ - 11:24 PM IST

_Section 12: NEW TABLE_  -  donors - 11:26 PM IST

_Section *: SEQUENCE GENERATOR_ - 11:46 PM IST
