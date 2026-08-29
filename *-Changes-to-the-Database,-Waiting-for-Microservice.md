### This page lists the ongoing and completed changes for the other microservice teams. The issues resolved on GitHub might take time to be implemented in the database because the pipeline isn't set up yet, and we are manually updating it.

## [Architectural Decision Record: User Identity & Multi‐Region Data Residency](https://github.com/saayam-for-all/database/wiki/**-Architectural-Decision-Record:-User-Identity-&-Multi%E2%80%90Region-Data-Residency)

Following the proposal, the schema changes are being implemented in the database:
Phase 1 - Architecture & MVP-Level DB Upgrades (Sequence Generators & Naming Conventions) - 2026-08-09 20:38 IST
Phase 2: Microservices Functionality & Pluralization - 2026-08-17 00:13 IST

### Pluralization (done on 8/17/2026)
```sql
ALTER TABLE virginia_dev_saayam_rdbms.action RENAME TO actions;
ALTER TABLE virginia_dev_saayam_rdbms.city RENAME TO cities;
ALTER TABLE virginia_dev_saayam_rdbms.country RENAME TO countries;
ALTER TABLE virginia_dev_saayam_rdbms.identity_type RENAME TO identity_types;
ALTER TABLE virginia_dev_saayam_rdbms.request RENAME TO requests;
ALTER TABLE virginia_dev_saayam_rdbms.request_priority RENAME TO request_priorities;
ALTER TABLE virginia_dev_saayam_rdbms.request_status RENAME TO request_statuses;
ALTER TABLE virginia_dev_saayam_rdbms.request_type RENAME TO request_types;
ALTER TABLE virginia_dev_saayam_rdbms.state RENAME TO states;
ALTER TABLE virginia_dev_saayam_rdbms.user_category RENAME TO user_categories;
ALTER TABLE virginia_dev_saayam_rdbms.user_notification_prefer RENAME TO user_notification_preferences;
ALTER TABLE virginia_dev_saayam_rdbms.user_notification_status RENAME TO user_notification_statuses;
ALTER TABLE virginia_dev_saayam_rdbms.volunteer_rating RENAME TO volunteer_ratings;
```
### 0. [action](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_action.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.action (
    action_id SERIAL PRIMARY KEY,
    action_desc VARCHAR(30) NOT NULL,
    created_date TIMESTAMP,
    created_by VARCHAR(30),
    last_update_by VARCHAR(30),
    last_update_date TIMESTAMP,
    UNIQUE (action_id)
);
```
**Needed Changes:**
1. created_date -> created_at
2. last_update_date -> last_updated_at
3. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS ACTION CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.action (
    action_id SERIAL PRIMARY KEY,
    action_desc VARCHAR(30) NOT NULL,
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    created_by VARCHAR(30),
    last_update_by VARCHAR(30),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    UNIQUE (action_id)
);
--DROP TRIGGER IF EXISTS trg_action_updated_at ON virginia_dev_saayam_rdbms.action;
CREATE TRIGGER trg_action_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.action
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 1. [country](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_country.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.country (
    country_id SERIAL PRIMARY KEY,
    country_name VARCHAR(100) NOT NULL,
    phone_code VARCHAR(5) NOT NULL,
    country_code VARCHAR(6) NOT NULL,
    last_update_date TIMESTAMP,
    is_eu_member BOOLEAN DEFAULT FALSE,
    UNIQUE (country_id)
);
```
**Needed Changes:**
1. last_updated_date -> last_updated_at
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.country(
    country_id SERIAL PRIMARY KEY,
    country_name VARCHAR(100) NOT NULL,
    phone_code VARCHAR(5) NOT NULL,
    country_code VARCHAR(6) NOT NULL,
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    is_eu_member BOOLEAN DEFAULT FALSE,
    UNIQUE (country_id)
);
--DROP TRIGGER IF EXISTS trg_country_updated_at ON virginia_dev_saayam_rdbms.country;
CREATE TRIGGER trg_country_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.country
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 2. [identity_type](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_identity_type.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.identity_type (
    identity_type_id SERIAL PRIMARY KEY,
    identity_value VARCHAR(255) NOT NULL,
    identity_type_dsc VARCHAR(255),
    last_updated_date TIMESTAMP,
    UNIQUE (identity_type_id)
);
```

**Needed Changes:**
1. identity_type_dsc -> identity_type_desc 
2. last_updated_date -> last_updated_at
3. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS identity_type CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.identity_type (
    identity_type_id SERIAL PRIMARY KEY,
    identity_value VARCHAR(255) NOT NULL,
    identity_type_desc VARCHAR(255),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    UNIQUE (identity_type_id)
);
--DROP TRIGGER IF EXISTS trg_identity_type_updated_at ON virginia_dev_saayam_rdbms.identity_type;
CREATE TRIGGER trg_identity_type_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.identity_type
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 3. [request_priority](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_request_priority.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_priority (
    req_priority_id SERIAL PRIMARY KEY,
    req_priority VARCHAR(25) NOT NULL,
    req_priority_desc VARCHAR(125),
    last_updated_date TIMESTAMP,
    UNIQUE (req_priority_id)
);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS request_priority CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_priority (
    req_priority_id SERIAL PRIMARY KEY,
    req_priority VARCHAR(25) NOT NULL,
    req_priority_desc VARCHAR(125),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    UNIQUE (req_priority_id)
);
--DROP TRIGGER IF EXISTS trg_request_priority_updated_at ON virginia_dev_saayam_rdbms.request_priority;
CREATE TRIGGER trg_request_priority_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.request_priority
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 4. [user_status](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_user_status.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_status (
    user_status_id SERIAL PRIMARY KEY,
    user_status VARCHAR(255) NOT NULL,
    user_status_desc VARCHAR(255),
    last_update_date TIMESTAMP,
    UNIQUE (user_status_id)
);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS user_status CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_status (
    user_status_id SERIAL PRIMARY KEY,
    user_status VARCHAR(255) NOT NULL,
    user_status_desc VARCHAR(255),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    UNIQUE (user_status_id)
);
--DROP TRIGGER IF EXISTS trg_user_status_updated_at ON virginia_dev_saayam_rdbms.user_status;
CREATE TRIGGER trg_user_status_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_status
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 5. [user_category](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_user_category.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_category (
user_category_id SERIAL PRIMARY KEY,
user_category VARCHAR(255) NOT NULL,
user_category_desc VARCHAR(255),
user_access_level SMALLINT, -- Permission hierarchy
category_code VARCHAR(50) UNIQUE, -- Short code, made UNIQUE for data integrity
is_deprecated BOOLEAN DEFAULT FALSE, -- Enable/disable flag
permissions JSONB, -- Stores granular permissions in JSON format
last_updated_at TIMESTAMP DEFAULT NOW()
);
```

**Needed Changes:**
1. last_updated_at - add NOW UTC
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS user_category CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_category (
user_category_id SERIAL PRIMARY KEY,
user_category VARCHAR(255) NOT NULL,
user_category_desc VARCHAR(255),
user_access_level SMALLINT, -- Permission hierarchy
category_code VARCHAR(50) UNIQUE, -- Short code, made UNIQUE for data integrity
is_deprecated BOOLEAN DEFAULT FALSE, -- Enable/disable flag
permissions JSONB, -- Stores granular permissions in JSON format
last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC')
);
--DROP TRIGGER IF EXISTS trg_user_category_updated_at ON virginia_dev_saayam_rdbms.user_category;
CREATE TRIGGER trg_user_category_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_category
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 6. [state](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_state.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.state (
    state_id VARCHAR(50) PRIMARY KEY,
    country_id INT NOT NULL,
    state_name VARCHAR(100) NOT NULL,
    state_code VARCHAR(6),
    last_update_date TIMESTAMP,
    FOREIGN KEY (country_id) REFERENCES virginia_dev_saayam_rdbms.country (country_id)
);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS state CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.state (
    state_id VARCHAR(50) PRIMARY KEY,
    country_id INT NOT NULL,
    state_name VARCHAR(100) NOT NULL,
    state_code VARCHAR(6),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (country_id) REFERENCES virginia_dev_saayam_rdbms.country (country_id)
);
--DROP TRIGGER IF EXISTS trg_state_updated_at ON virginia_dev_saayam_rdbms.state;
CREATE TRIGGER trg_state_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.state
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 7. [city](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_city.sql) Keep hold on inserting data in this table
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.city (
    city_id SERIAL PRIMARY KEY,
    state_id INT NOT NULL,
    city_name VARCHAR(30) NOT NULL,
    lattitude DECIMAL(9, 6),
    longitude DECIMAL(9, 6),
    last_update_date TIMESTAMP,
    UNIQUE (city_id),
    FOREIGN KEY (state_id) REFERENCES virginia_dev_saayam_rdbms.state (state_id)
);
```
**Needed Changes:**
1. last_updated_date -> last_updated_at
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS city CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.city(
    city_id SERIAL PRIMARY KEY,
    state_id VARCHAR(50) NOT NULL,
    city_name VARCHAR(30) NOT NULL, 
    lattitude DECIMAL(9, 6),
    longitude DECIMAL(9, 6),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    UNIQUE (city_id),
    FOREIGN KEY (state_id) REFERENCES virginia_dev_saayam_rdbms.state (state_id)
);
-- DROP TRIGGER IF EXISTS trg_city_updated_at ON virginia_dev_saayam_rdbms.city;
CREATE TRIGGER trg_city_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.city
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 8. [supporting_languages](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_supporting_languages.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.supporting_languages (
    language_id       BIGSERIAL PRIMARY KEY,
    language_name     VARCHAR(64)  NOT NULL,
    iso_639_1_code CHAR(2) NOT NULL,                 -- e.g., en, zh, hi
    locale_code       VARCHAR(10)  NOT NULL,                 -- e.g., en_US, zh_CN
    writing_direction VARCHAR(3)   NOT NULL DEFAULT 'LTR',   -- 'LTR' or 'RTL'
    total_speakers_m  NUMERIC(10,1),                         -- millions (optional)
    is_active         BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP NOT NULL DEFAULT NOW(),
    last_updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
    CONSTRAINT uq_lang_unique UNIQUE (iso_639_1_code, locale_code),
    CONSTRAINT ck_direction CHECK (writing_direction IN ('LTR','RTL')),
    CONSTRAINT ck_iso6391 CHECK (iso_639_1_code ~ '^[A-Za-z]{2}$'),
    CONSTRAINT ck_locale CHECK (locale_code ~ '^[a-z]{2}_[A-Z]{2}$')
);

CREATE INDEX IF NOT EXISTS ix_supporting_languages_name
    ON virginia_dev_saayam_rdbms.supporting_languages (language_name);
CREATE TRIGGER trg_supporting_lang_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.supporting_languages
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();
```

**Needed Changes:**
1. iso_639_1_code -> iso_code 
2. created_at & last_updated_at - add NOW UTC
3. didn't specify the schema name in the trigger function before - add it

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS supporting_languages CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.supporting_languages (
    language_id       BIGSERIAL PRIMARY KEY,
    language_name     VARCHAR(64)  NOT NULL,
    iso_code CHAR(2) NOT NULL,                 -- e.g., en, zh, hi
    locale_code       VARCHAR(10)  NOT NULL,                 -- e.g., en_US, zh_CN
    writing_direction VARCHAR(3)   NOT NULL DEFAULT 'LTR',   -- 'LTR' or 'RTL'
    total_speakers_m  NUMERIC(10,1),                         -- millions (optional)
    is_active         BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    CONSTRAINT uq_lang_unique UNIQUE (iso_code, locale_code),
    CONSTRAINT ck_direction CHECK (writing_direction IN ('LTR','RTL')),
    CONSTRAINT ck_iso6391 CHECK (iso_code ~ '^[A-Za-z]{2}$'),
    CONSTRAINT ck_locale CHECK (locale_code ~ '^[a-z]{2}_[A-Z]{2}$')
);

CREATE INDEX IF NOT EXISTS ix_supporting_languages_name
    ON virginia_dev_saayam_rdbms.supporting_languages (language_name);
-- DROP TRIGGER IF EXISTS trg_supporting_lang_updated_at ON virginia_dev_saayam_rdbms.supporting_languages;
CREATE TRIGGER trg_supporting_lang_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.supporting_languages
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 9. [users](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_users.sql)
```sql
-- Table: users (Main table for user details)
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.users (
    user_id VARCHAR(255) PRIMARY KEY,
    state_id VARCHAR(30) NULL,
    country_id INT NULL,
    user_status_id INT NULL,
    user_category_id INT NULL,
    full_name VARCHAR(255) NULL,
    first_name VARCHAR(255) NULL,
    middle_name VARCHAR(255) NULL,
    last_name VARCHAR(255) NULL,
    primary_email_address VARCHAR(255) NULL,
    primary_phone_number VARCHAR(255) NULL,
    addr_ln1 VARCHAR(255) NULL,
    addr_ln2 VARCHAR(255) NULL,
    addr_ln3 VARCHAR(255) NULL,
    city_name VARCHAR(255) NULL,
    zip_code VARCHAR(255) NULL,
    last_location point,
    last_update_date TIMESTAMP,
    time_zone VARCHAR(255) NULL,
    profile_picture_path VARCHAR(255) NULL,
    gender VARCHAR(255) NULL,
    language_1 VARCHAR(255) NULL,
    language_2 VARCHAR(255) NULL,
    language_3 VARCHAR(255) NULL,
    promotion_wizard_stage INT NULL,
    promotion_wizard_last_update_date TIMESTAMP,
    FOREIGN KEY (country_id) REFERENCES virginia_dev_saayam_rdbms.country (country_id) ON DELETE SET NULL,
    FOREIGN KEY (state_id) REFERENCES virginia_dev_saayam_rdbms.state (state_id) ON DELETE SET NULL,
    FOREIGN KEY (user_status_id) REFERENCES virginia_dev_saayam_rdbms.user_status (user_status_id),
    FOREIGN KEY (user_category_id) REFERENCES virginia_dev_saayam_rdbms.user_category (user_category_id) ON DELETE SET NULL
);
-- Example: last_location (37.3382, -121.8863) for San Jose

-- Sequence generator for Users
CREATE SEQUENCE virginia_dev_saayam_rdbms.user_id_seq
START WITH 1
INCREMENT BY 1
NO MINVALUE
NO MAXVALUE
CACHE 1;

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
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.generate_sid();
```

**Needed Changes:**
1. last_updated_date -> last_updated_at
2. add set_updated_at() trigger - already declared in DB
3. promotion_wizard_last_update_date -> promotion_wizard_last_update_at
4. add set_promo_wizard_updated_at() trigger 
5. Comment out user_category_id with its foreign key linkup, as we have another mapping table (user_category_map) that does it - newly added
6. Change the language attributes (3) type from VARCHAR to BIGINT and have a foreign key link to the supporting_languages table
7. CHANGES TO THE SEQ GENERATOR
8. add attribute dob with type date
9. add is_eu for differentiating - comes from the front-end

**Table after changes:**
```sql
CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.set_promo_wizard_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  IF (NEW.promotion_wizard_last_updated_at IS DISTINCT FROM OLD.promotion_wizard_last_updated_at)
  THEN NEW.promotion_wizard_last_updated_at = (NOW() AT TIME ZONE 'UTC');
  END IF;
  RETURN NEW;
END ;
$$ LANGUAGE plpgsql;

CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.users (
    user_id VARCHAR(255) PRIMARY KEY,
    state_id VARCHAR(30) NULL,
    country_id INT NULL,
    user_status_id INT NULL,
    -- user_category_id INT NULL,
    full_name VARCHAR(255) NULL,
    first_name VARCHAR(255) NULL,
    middle_name VARCHAR(255) NULL,
    last_name VARCHAR(255) NULL,
    primary_email_address VARCHAR(255) NULL,
    primary_phone_number VARCHAR(255) NULL,
    addr_ln1 VARCHAR(255) NULL,
    addr_ln2 VARCHAR(255) NULL,
    addr_ln3 VARCHAR(255) NULL,
    city_name VARCHAR(255) NULL,
    zip_code VARCHAR(255) NULL,
    last_location point,
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    time_zone VARCHAR(255) NULL,
    profile_picture_path VARCHAR(255) NULL,
    gender VARCHAR(255) NULL,
    language_1 BIGINT NULL,
    language_2 BIGINT NULL,
    language_3 BIGINT NULL,
    promotion_wizard_stage INT NULL,
    promotion_wizard_last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    external_auth_provider VARCHAR(20) NULL,
    dob date, 
    is_eu BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (country_id) REFERENCES virginia_dev_saayam_rdbms.country (country_id) ON DELETE SET NULL,
    FOREIGN KEY (state_id) REFERENCES virginia_dev_saayam_rdbms.state (state_id) ON DELETE SET NULL,
    FOREIGN KEY (user_status_id) REFERENCES virginia_dev_saayam_rdbms.user_status (user_status_id),
    -- FOREIGN KEY (user_category_id) REFERENCES virginia_dev_saayam_rdbms.user_category (user_category_id) ON DELETE SET NULL,
	FOREIGN KEY (language_1) REFERENCES virginia_dev_saayam_rdbms.supporting_languages(language_id) ON DELETE SET NULL,
	FOREIGN KEY (language_2) REFERENCES virginia_dev_saayam_rdbms.supporting_languages(language_id) ON DELETE SET NULL,
	FOREIGN KEY (language_3) REFERENCES virginia_dev_saayam_rdbms.supporting_languages(language_id) ON DELETE SET NULL
);

CREATE TRIGGER trg_users_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.users
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();

CREATE TRIGGER trg_users_promo_wizard_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.users
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_promo_wizard_updated_at();

-- Sequence generator for Users # Updated as on 07/07/2026
CREATE SEQUENCE virginia_dev_saayam_rdbms.user_id_seq
START WITH 1
INCREMENT BY 1
MINVALUE 1
MAXVALUE 19999999999
NO CYCLE;

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.generate_sid()
RETURNS TRIGGER AS $$
DECLARE
seq_id BIGINT;
padded TEXT;
BEGIN
seq_id := nextval('virginia_dev_saayam_rdbms.user_id_seq');
padded := LPAD(seq_id::TEXT, 15, '0');
NEW.user_id := 'SID-00-' ||
SUBSTRING(padded FROM 1 FOR 3) || '-' ||
SUBSTRING(padded FROM 4 FOR 3) || '-' ||
SUBSTRING(padded FROM 7 FOR 3) || '-' ||
SUBSTRING(padded FROM 10 FOR 3) || '-' ||
SUBSTRING(padded FROM 13 FOR 3);
RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER before_insert_users
BEFORE INSERT ON virginia_dev_saayam_rdbms.users
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.generate_sid();
```

FOR OTHER REGIONS:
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

### 10. [user_additional_details](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_user_additional_details.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_additional_details (
    additional_detail_id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    secondary_email_1 VARCHAR(255) NULL,
    secondary_email_2 VARCHAR(255) NULL,
    secondary_phone_1 VARCHAR(255) NULL,
    secondary_phone_2 VARCHAR(255) NULL,
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id) ON DELETE CASCADE
);
```

**Needed Changes:**
NO CHANGES NEEDED

### 11. [volunteer_details](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_volunteer_details.sql)
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.volunteer_details CASCADE;

CREATE TABLE virginia_dev_saayam_rdbms.volunteer_details (
    user_id VARCHAR(255) PRIMARY KEY,
    terms_and_conditions BOOLEAN,
    terms_accepted_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    govt_id_path1 TEXT,
    govt_id_path2 TEXT,
    path1_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    path2_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    availability_days JSONB,
    availability_times JSONB,
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users(user_id)
);

CREATE TRIGGER trg_volunteer_details_updated_at
    BEFORE UPDATE ON virginia_dev_saayam_rdbms.volunteer_details
    FOR EACH ROW EXECUTE FUNCTION virginia_dev_saayam_rdbms.updated_at_handler();

-- Index for searching specific days (e.g., 'Monday')
CREATE INDEX idx_volunteer_availability_days 
ON virginia_dev_saayam_rdbms.volunteer_details USING GIN (availability_days);

-- Index for searching specific time slots
CREATE INDEX idx_volunteer_availability_times 
ON virginia_dev_saayam_rdbms.volunteer_details USING GIN (availability_times);
```
**Note:**<br>
Before any changes to this table or subsequent tables linked up to it, for the feature "Become a Volunteer", we must update the updated_at_handler() first.
```sql
CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.updated_at_handler()
RETURNS TRIGGER AS $$
BEGIN
    -- check if the last_updated_at was explicitly changed in the UPDATE statement.
    -- if it WASN'T changed by the API, we force it to the current UTC.
    IF (NEW.last_updated_at IS NOT DISTINCT FROM OLD.last_updated_at) THEN
        NEW.last_updated_at = (now() AT TIME ZONE 'UTC');
    END IF;

    -- handle application table 
    IF (TG_TABLE_NAME = 'volunteer_applications') THEN
        -- Update path timestamp if path changed
        IF (NEW.govt_id_path IS DISTINCT FROM OLD.govt_id_path) THEN
            NEW.path_updated_at = (now() AT TIME ZONE 'UTC');
        END IF;

        -- Update terms timestamp if accepted
        IF (NEW.terms_and_conditions IS TRUE AND (OLD.terms_and_conditions IS FALSE OR OLD.terms_and_conditions IS NULL)) THEN
            NEW.terms_accepted_at = (now() AT TIME ZONE 'UTC');
        END IF;

    -- handle details table 
    ELSIF (TG_TABLE_NAME = 'volunteer_details') THEN
        -- update path1 timestamp if changed
        IF (NEW.govt_id_path1 IS DISTINCT FROM OLD.govt_id_path1) THEN
            NEW.path1_updated_at = (now() AT TIME ZONE 'UTC');
        END IF;
        
        -- update path2 timestamp if changed
        IF (NEW.govt_id_path2 IS DISTINCT FROM OLD.govt_id_path2) THEN
            NEW.path2_updated_at = (now() AT TIME ZONE 'UTC');
        END IF;

        -- update terms timestamp if accepted
        IF (NEW.terms_and_conditions IS TRUE AND (OLD.terms_and_conditions IS FALSE OR OLD.terms_and_conditions IS NULL)) THEN
            NEW.terms_accepted_at = (now() AT TIME ZONE 'UTC');
        END IF;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

**Needed Changes:**
NO CHANGES NEEDED

### 12. [request_status](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_request_status.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_status (
    req_status_id SERIAL PRIMARY KEY,
    req_status VARCHAR(25) NOT NULL,
    req_status_desc VARCHAR(125),
    last_updated_date TIMESTAMP
);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_status (
    req_status_id SERIAL PRIMARY KEY,
    req_status VARCHAR(25) NOT NULL,
    req_status_desc VARCHAR(125),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC')
);
-- DROP TRIGGER IF EXISTS trg_request_status_updated_at ON virginia_dev_saayam_rdbms.request_status;
CREATE TRIGGER trg_request_status_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.request_status
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 13. [request_type](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_request_type.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_type (
    req_type_id SERIAL PRIMARY KEY,
    req_type VARCHAR(25),
    req_type_desc VARCHAR(125),
    last_updated_date TIMESTAMP
);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS request_type CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_type (
    req_type_id SERIAL PRIMARY KEY,
    req_type VARCHAR(25),
    req_type_desc VARCHAR(125),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC')
);
-- DROP TRIGGER IF EXISTS trg_request_status_updated_at ON virginia_dev_saayam_rdbms.request_status;
CREATE TRIGGER trg_request_type_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.request_type
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 14. [request_for](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_request_for.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_for (
    req_for_id SERIAL PRIMARY KEY,
    req_for VARCHAR(25) NOT NULL,  
    req_for_desc VARCHAR(125), --15words7charlength
    last_updated_date TIMESTAMP
);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS request_for CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_for (
    req_for_id SERIAL PRIMARY KEY,
    req_for VARCHAR(25) NOT NULL,
    req_for_desc VARCHAR(125), --15words7charlength
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC')
);
-- DROP TRIGGER IF EXISTS trg_request_for_updated_at ON virginia_dev_saayam_rdbms.request_for;
CREATE TRIGGER trg_request_for_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.request_for
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 15. [request_isleadvol](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_request_isleadvol.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_isleadvol (
    req_islead_id SERIAL PRIMARY KEY,
    req_islead VARCHAR(15) NOT NULL,  
    req_islead_desc VARCHAR(100), 
    last_updated_date TIMESTAMP
);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.request_isleadvol CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_isleadvol (
    req_islead_id SERIAL PRIMARY KEY,
    req_islead VARCHAR(15) NOT NULL,  
    req_islead_desc VARCHAR(100), 
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC')
);
-- DROP TRIGGER IF EXISTS trg_request_isleadvol_updated_at ON virginia_dev_saayam_rdbms.request_isleadvol;
CREATE TRIGGER trg_request_isleadvol_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.request_isleadvol
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 16. [help_categories](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_help_categories.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.help_categories (
    cat_id VARCHAR(50) PRIMARY KEY,           -- e.g., '1', '1.1', '1.1.1'
    cat_name VARCHAR(100) NOT NULL,                    -- string_key, e.g., 'DONATE_CLOTHES'
    cat_desc VARCHAR(150) NOT NULL                     -- purpose or goal of the category
);
```

**Needed Changes:**
1. add last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.help_categories (
    cat_id VARCHAR(50) PRIMARY KEY,           -- e.g., '1', '1.1', '1.1.1'
    cat_name VARCHAR(100) NOT NULL,                    -- string_key, e.g., 'DONATE_CLOTHES'
    cat_desc VARCHAR(150) NOT NULL,                     -- purpose or goal of the category
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC')
);
-- DROP TRIGGER IF EXISTS trg_help_categories_updated_at ON virginia_dev_saayam_rdbms.help_categories;
CREATE TRIGGER trg_help_categories_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.help_categories
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 17. [help_category_map](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_help_categories_map.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.help_category_map (
    parent_id VARCHAR(50),
    child_id VARCHAR(50) PRIMARY KEY, --one parent multiple child
    FOREIGN KEY (parent_id) REFERENCES virginia_dev_saayam_rdbms.help_categories(cat_id),
    FOREIGN KEY (child_id) REFERENCES virginia_dev_saayam_rdbms.help_categories(cat_id)
);
```

**Needed Changes:**
1. add last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.help_category_map CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.help_category_map (
    parent_id VARCHAR(50),
    child_id VARCHAR(50) PRIMARY KEY, --one parent multiple child
    FOREIGN KEY (parent_id) REFERENCES virginia_dev_saayam_rdbms.help_categories(cat_id),
    FOREIGN KEY (child_id) REFERENCES virginia_dev_saayam_rdbms.help_categories(cat_id),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC')
);
-- DROP TRIGGER IF EXISTS trg_help_category_map_updated_at ON virginia_dev_saayam_rdbms.help_category_map;
CREATE TRIGGER trg_help_category_map_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.help_category_map
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 18. [req_add_info_metadata](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_req_add_info_metadata.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.req_add_info_metadata(
    field_id VARCHAR(70) PRIMARY KEY,                         --  primary key
    field_name_key VARCHAR(100),
    field_type VARCHAR(20),                                   -- examples: 'string', 'int', 'float', 'list'
    status VARCHAR(10) DEFAULT 'active' CHECK (status IN ('active', 'inactive')),  -- Fixed syntax
    cat_id VARCHAR(50),                                       
    FOREIGN KEY (cat_id) REFERENCES virginia_dev_saayam_rdbms.help_categories(cat_id)
);
```

**Needed Changes:**
1. add last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.req_add_info_metadata CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.req_add_info_metadata(
    field_id VARCHAR(70) PRIMARY KEY,                         --  primary key
    field_name_key VARCHAR(100),
    field_type VARCHAR(20),                                   -- examples: 'string', 'int', 'float', 'list'
    status VARCHAR(10) DEFAULT 'active' CHECK (status IN ('active', 'inactive')),  -- Fixed syntax
    cat_id VARCHAR(50),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),                                       
    FOREIGN KEY (cat_id) REFERENCES virginia_dev_saayam_rdbms.help_categories(cat_id)
);
-- DROP TRIGGER IF EXISTS trg_req_add_info_metadata _updated_at ON virginia_dev_saayam_rdbms.req_add_info_metadata ;
CREATE TRIGGER trg_req_add_info_metadata_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.req_add_info_metadata 
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```
### 19. [list_item_metadata](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_list_item_metadata.sql)
```sql
CREATE TABLE virginia_dev_saayam_rdbms.list_item_metadata (
    item_id VARCHAR(100) PRIMARY KEY,
    field_id VARCHAR(70),
    item_value VARCHAR(100),
    item_type VARCHAR(20),  --examples: 'string', 'int', 'range', 'currency'
    FOREIGN KEY (field_id) REFERENCES virginia_dev_saayam_rdbms.req_add_info_metadata(field_id)
);
```

**Needed Changes:**
1. add last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
CREATE TABLE virginia_dev_saayam_rdbms.list_item_metadata (
    item_id VARCHAR(100) PRIMARY KEY,
    field_id VARCHAR(70),
    item_value VARCHAR(100),
    item_type VARCHAR(20),  --examples: 'string', 'int', 'range', 'currency',
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (field_id) REFERENCES virginia_dev_saayam_rdbms.req_add_info_metadata(field_id)
);
-- DROP TRIGGER IF EXISTS trg_list_item_metadata_updated_at ON virginia_dev_saayam_rdbms.list_item_metadata ;
CREATE TRIGGER trg_list_item_metadata_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.list_item_metadata 
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 20. [request](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_request.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request (
    req_id VARCHAR(255) PRIMARY KEY,
    req_user_id VARCHAR(255) NOT NULL,
	req_for_id INT NOT NULL,
	req_islead_id INT NOT NULL,
    req_cat_id VARCHAR(50) NOT NULL,
    req_type_id INT NOT NULL,
    req_priority_id INT NOT NULL,
    req_status_id INT NOT NULL,
	req_loc VARCHAR(125),
	iscalamity BOOLEAN,
	req_subj VARCHAR(125) NOT NULL,
    req_desc VARCHAR(255) NOT NULL,
	req_doc_link TEXT,
	audio_req_desc VARCHAR(255),
    submission_date TIMESTAMP,
    serviced_date TIMESTAMP, 						--completed or cancelled date
    last_update_date TIMESTAMP,
    to_public boolean DEFAULT false,
    UNIQUE (req_id),
    FOREIGN KEY (req_user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id),
    FOREIGN KEY (req_status_id) REFERENCES virginia_dev_saayam_rdbms.request_status (req_status_id),
    FOREIGN KEY (req_priority_id) REFERENCES virginia_dev_saayam_rdbms.request_priority (req_priority_id),
    FOREIGN KEY (req_type_id) REFERENCES virginia_dev_saayam_rdbms.request_type (req_type_id),
    FOREIGN KEY (req_cat_id) REFERENCES virginia_dev_saayam_rdbms.help_categories (cat_id),
    FOREIGN KEY (req_for_id) REFERENCES virginia_dev_saayam_rdbms.request_for (req_for_id),
	FOREIGN KEY (req_islead_id) REFERENCES virginia_dev_saayam_rdbms.request_isleadvol (req_islead_id)
);

-- Create the sequence for request IDs
CREATE SEQUENCE virginia_dev_saayam_rdbms.request_id_seq
START WITH 1
INCREMENT BY 1
NO MINVALUE
NO MAXVALUE
CACHE 1;

-- Create the function to generate the formatted request ID
CREATE FUNCTION virginia_dev_saayam_rdbms.generate_request_id()
RETURNS TRIGGER AS $$
DECLARE
    seq_id INT;
    new_id TEXT;
BEGIN
    seq_id := nextval('virginia_dev_saayam_rdbms.request_id_seq');
    new_id := 'REQ-' || LPAD(FLOOR(seq_id / 100000000)::TEXT, 2, '0') || '-' || 
              LPAD(FLOOR((seq_id % 100000000) / 100000)::TEXT, 3, '0') || '-' || 
              LPAD(FLOOR((seq_id % 100000) / 1000)::TEXT, 3, '0') || '-' || 
              LPAD((seq_id % 1000)::TEXT, 4, '0');
    NEW.req_id := new_id;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql; 

CREATE TRIGGER before_insert_requests
BEFORE INSERT ON virginia_dev_saayam_rdbms.request
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.generate_request_id();
```

**Needed Changes:**
1. last_updated_date -> last_updated_at 
2. add set_updated_at() trigger - already declared in DB
3. RENAME COLUMN req_user_id TO creator_id, add beneficiary_id and lead_volunteer_id and connect them as foreign keys to users table https://github.com/saayam-for-all/database/issues/224 
4. Sequence generator

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.request CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request (
    req_id VARCHAR(255) PRIMARY KEY,
    creator_id VARCHAR(255) NOT NULL,
	req_for_id INT NOT NULL,
	req_islead_id INT NOT NULL,
    req_cat_id VARCHAR(50) NOT NULL,
    req_type_id INT NOT NULL,
    req_priority_id INT NOT NULL,
    req_status_id INT NOT NULL,
	req_loc VARCHAR(125),
	iscalamity BOOLEAN,
	req_subj VARCHAR(125) NOT NULL,
    req_desc VARCHAR(255) NOT NULL,
	req_doc_link TEXT,
	audio_req_desc VARCHAR(255),
    submission_date TIMESTAMP,
    serviced_date TIMESTAMP, 						
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
	to_public BOOLEAN,
    beneficiary_id VARCHAR(255),
    lead_volunteer_id VARCHAR(255);
    UNIQUE (req_id),
    FOREIGN KEY (creator_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id),
    FOREIGN KEY (beneficiary_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id),
    FOREIGN KEY (lead_volunteer_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id),
    FOREIGN KEY (req_status_id) REFERENCES virginia_dev_saayam_rdbms.request_status (req_status_id),
    FOREIGN KEY (req_priority_id) REFERENCES virginia_dev_saayam_rdbms.request_priority (req_priority_id),
    FOREIGN KEY (req_type_id) REFERENCES virginia_dev_saayam_rdbms.request_type (req_type_id),
    FOREIGN KEY (req_cat_id) REFERENCES virginia_dev_saayam_rdbms.help_categories (cat_id),
    FOREIGN KEY (req_for_id) REFERENCES virginia_dev_saayam_rdbms.request_for (req_for_id),
	FOREIGN KEY (req_islead_id) REFERENCES virginia_dev_saayam_rdbms.request_isleadvol (req_islead_id)
);

-- ============================================================
-- VIRGINIA (Normal) — REQ-, range 1 → 999,999,999,999
-- ============================================================

CREATE SEQUENCE virginia_dev_saayam_rdbms.request_id_seq
START WITH 1
INCREMENT BY 1
MINVALUE 1
MAXVALUE 999999999999
NO CYCLE;

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.generate_req_id()
RETURNS TRIGGER AS $$
DECLARE
seq_id BIGINT;
padded TEXT;
BEGIN
seq_id := nextval('virginia_dev_saayam_rdbms.request_id_seq');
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
BEFORE INSERT ON virginia_dev_saayam_rdbms.requests
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.generate_req_id();

-- DROP TRIGGER IF EXISTS trg_request_updated_at ON virginia_dev_saayam_rdbms.request;
CREATE TRIGGER trg_request_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.request
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

FOR OTHER REGION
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

### 21. sentiment_codes
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.sentiment_codes (
    code INT PRIMARY KEY, -- 0, 1, 2, 3
    code_label VARCHAR(50)     NOT NULL, -- short human-readable name
    description VARCHAR(255)    NOT NULL -- what this code means
);

-- Seed data — the four known sentiment classifications
INSERT INTO virginia_dev_saayam_rdbms.sentiment_codes
    (code, code_label, description)
VALUES
    (0,   'Good Request',        'Request is clean, no harmful or negative content detected.'),
    (1,   'Foul Language',       'Request contains offensive or foul language.'),
    (2,   'Depressive or Suicidal', 'Request contains depressive or suicidal language.'),
    (3,   'Threatening',         'Request contains threatening language or references to weapons.');
```
**Needed Changes:**
1. description -> code_desc

**Table after changes:**
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.sentiment_codes (
    code INT PRIMARY KEY, -- 0, 1, 2, 3
    code_label VARCHAR(50)     NOT NULL, -- short human-readable name
    code_desc VARCHAR(255)    NOT NULL -- what this code means
);

-- Seed data — the four known sentiment classifications
INSERT INTO virginia_dev_saayam_rdbms.sentiment_codes
    (code, code_label, code_desc)
VALUES
    (0,   'Good Request',        'Request is clean, no harmful or negative content detected.'),
    (1,   'Foul Language',       'Request contains offensive or foul language.'),
    (2,   'Depressive or Suicidal', 'Request contains depressive or suicidal language.'),
    (3,   'Threatening',         'Request contains threatening language or references to weapons.');
```

### 22. fraud_requests
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.fraud_requests (
    req_id VARCHAR(255) PRIMARY KEY,
    req_user_id VARCHAR(255) NOT NULL,
    req_for_id INT NOT NULL,
    req_islead_id INT NOT NULL,
    req_cat_id VARCHAR(50) NOT NULL,
    req_type_id INT NOT NULL,
    req_priority_id INT NOT NULL,
    req_status_id INT NOT NULL,
    req_loc VARCHAR(125),
    iscalamity BOOLEAN,
    req_subj VARCHAR(125) NOT NULL,
    req_desc VARCHAR(255) NOT NULL,
    req_doc_link TEXT,
    audio_req_desc VARCHAR(255),
    submission_date TIMESTAMP,
    serviced_date TIMESTAMP,
    last_updated_date TIMESTAMP WITHOUT TIME ZONE,
    to_public BOOLEAN,
    ref_code INT NOT NULL,
    FOREIGN KEY (ref_code) REFERENCES virginia_dev_saayam_rdbms.sentiment_codes(code)
);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.fraud_requests (
    req_id VARCHAR(255) PRIMARY KEY,
    req_user_id VARCHAR(255) NOT NULL,
    req_for_id INT NOT NULL,
    req_islead_id INT NOT NULL,
    req_cat_id VARCHAR(50) NOT NULL,
    req_type_id INT NOT NULL,
    req_priority_id INT NOT NULL,
    req_status_id INT NOT NULL,
    req_loc VARCHAR(125),
    iscalamity BOOLEAN,
    req_subj VARCHAR(125) NOT NULL,
    req_desc VARCHAR(255) NOT NULL,
    req_doc_link TEXT,
    audio_req_desc VARCHAR(255),
    submission_date TIMESTAMP,
    serviced_date TIMESTAMP,
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
	to_public BOOLEAN,
    ref_code INT NOT NULL,
    FOREIGN KEY (ref_code) REFERENCES virginia_dev_saayam_rdbms.sentiment_codes(code)
);

-- DROP TRIGGER IF EXISTS trg_fraud_requests_updated_at ON virginia_dev_saayam_rdbms.fraud_requests;
CREATE TRIGGER trg_fraud_requests_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.fraud_requests
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 23. [volunteers_assigned](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_volunteers_assigned.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.volunteers_assigned (
    volunteers_assigned_id SERIAL PRIMARY KEY,
    request_id VARCHAR(255) NOT NULL,
    volunteer_id VARCHAR(255) NOT NULL,
    volunteer_type VARCHAR(255) NOT NULL,
    last_update_date TIMESTAMP NOT NULL,
    -- FOREIGN KEY (request_id) REFERENCES virginia_dev_saayam_rdbms.request (request_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (volunteer_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id) ON DELETE CASCADE ON UPDATE CASCADE
);
```
**Needed Changes:**
1. volunteers_assigned_id -> vol_assigned_id 
2. request_id -> req_id 
3. add req_id foreign key reference 
4. last_update_date -> last_updated_at 
5. add last_updated_at, set_updated_at() trigger function

**Table after changes:**
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.volunteers_assigned (
    vol_assigned_id SERIAL PRIMARY KEY,
    req_id VARCHAR(255) NOT NULL,
    volunteer_id VARCHAR(255) NOT NULL,
    volunteer_type VARCHAR(255) NOT NULL,
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (req_id) REFERENCES virginia_dev_saayam_rdbms.request (req_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (volunteer_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id) ON DELETE CASCADE ON UPDATE CASCADE
);
-- DROP TRIGGER IF EXISTS trg_volunteers_assigned_updated_at ON virginia_dev_saayam_rdbms.volunteers_assigned;
CREATE TRIGGER trg_volunteers_assigned_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.volunteers_assigned
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```
### 24. HOLD ON [volunteer_organizations](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_volunteer_organizations.sql) 

### 25. [notification_channels](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_notification_channels.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.notification_channels (
    channel_id SERIAL PRIMARY KEY,
    channel_name VARCHAR(255) UNIQUE NOT NULL,
    description TEXT
);
```

### 26. [notification_types](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_notification_types.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.notification_types (
    type_id SERIAL PRIMARY KEY,
    type_name VARCHAR(255) UNIQUE NOT NULL,
    description TEXT
);
```

### 27. [notifications ](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_notifications.sql)
```sql
CREATE TYPE status_type AS ENUM('unread', 'read');
-- Table: notifications
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.notifications (
    notification_id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    type_id INT NOT NULL,
    channel_id INT NOT NULL,
    message TEXT NOT NULL,
    status status_type,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_update_date TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (type_id) REFERENCES virginia_dev_saayam_rdbms.notification_types (type_id),
    FOREIGN KEY (channel_id) REFERENCES virginia_dev_saayam_rdbms.notification_channels (channel_id)
);
-- Indexes
CREATE INDEX IF NOT EXISTS idx_notifications_user_id ON virginia_dev_saayam_rdbms.notifications (user_id);
CREATE INDEX IF NOT EXISTS idx_notifications_status ON virginia_dev_saayam_rdbms.notifications (status);
CREATE INDEX IF NOT EXISTS idx_notifications_type_id ON virginia_dev_saayam_rdbms.notifications (type_id);
CREATE INDEX IF NOT EXISTS idx_notifications_channel_id ON virginia_dev_saayam_rdbms.notifications (channel_id);
```
**Needed Changes:**
1. last_updated_date -> last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
CREATE TYPE virginia_dev_saayam_rdbms.status_type AS ENUM('unread', 'read');
-- Table: notifications   # Updated as on 05/21/2026
-- DROP TABLE IF EXISTS notifications CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.notifications (
    notification_id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    type_id INT NOT NULL,
    channel_id INT NOT NULL,
    message TEXT NOT NULL,
    status virginia_dev_saayam_rdbms.status_type,
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (type_id) REFERENCES virginia_dev_saayam_rdbms.notification_types (type_id),
    FOREIGN KEY (channel_id) REFERENCES virginia_dev_saayam_rdbms.notification_channels (channel_id)
);

CREATE INDEX IF NOT EXISTS idx_notifications_user_id ON virginia_dev_saayam_rdbms.notifications (user_id);
CREATE INDEX IF NOT EXISTS idx_notifications_status ON virginia_dev_saayam_rdbms.notifications (status);
CREATE INDEX IF NOT EXISTS idx_notifications_type_id ON virginia_dev_saayam_rdbms.notifications (type_id);
CREATE INDEX IF NOT EXISTS idx_notifications_channel_id ON virginia_dev_saayam_rdbms.notifications (channel_id);

-- DROP TRIGGER IF EXISTS trg_notifications_updated_at ON virginia_dev_saayam_rdbms.notifications;
CREATE TRIGGER trg_notifications_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.notifications
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 28. [user_notification_preferences](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_user_notification_preferences.sql)
```sql
CREATE TYPE preference_type AS ENUM('email', 'text', 'both');
-- Table: user_notification_preferences
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_notification_preferences (
    user_notification_preferences_id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    channel_id INT NOT NULL,
    preference preference_type,
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id),
    FOREIGN KEY (channel_id) REFERENCES virginia_dev_saayam_rdbms.notification_channels (channel_id)
);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at 
2. add set_updated_at() trigger - already declared in DB
3. user_notification_preferences_id -> user_notif_pref_id 

**Table after changes:**
```sql
CREATE TYPE virginia_dev_saayam_rdbms.preference_type AS ENUM('email', 'text', 'both');
-- Table: user_notification_preferences  # Updated as on 05/21/2026
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.user_notification_preferences CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_notification_preferences (
    user_notif_pref_id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    channel_id INT NOT NULL,
    preference virginia_dev_saayam_rdbms.preference_type,
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id),
    FOREIGN KEY (channel_id) REFERENCES virginia_dev_saayam_rdbms.notification_channels (channel_id)
);

-- DROP TRIGGER IF EXISTS trg_user_notification_preferences_updated_at ON virginia_dev_saayam_rdbms.user_notification_preferences;
CREATE TRIGGER trg_user_notification_preferences_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_notification_preferences
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 29. [sla](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_sla.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.sla (
    sla_id SERIAL PRIMARY KEY,
    sla_hours INT NOT NULL,
    sla_description VARCHAR(255) NOT NULL,
    no_of_cust_impct INT,
    last_updated_date TIMESTAMP,
    UNIQUE (sla_id)
);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.sla (
    sla_id SERIAL PRIMARY KEY,
    sla_hours INT NOT NULL,
    sla_description VARCHAR(255) NOT NULL,
    no_of_cust_impct INT,
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    UNIQUE (sla_id)
);
CREATE TRIGGER trg_sla_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.sla
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 30. user_skills
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.user_skills CASCADE;
CREATE TABLE virginia_dev_saayam_rdbms.user_skills (
    user_id VARCHAR(255),
    cat_id VARCHAR(50) NOT NULL,
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    PRIMARY KEY (user_id, cat_id),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users(user_id),
    FOREIGN KEY (cat_id) REFERENCES virginia_dev_saayam_rdbms.help_categories(cat_id)
);

CREATE TRIGGER trg_user_skills_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_skills
FOR EACH ROW
EXECUTE FUNCTION set_updated_at();

CREATE INDEX idx_user_skills_cat_id  ON virginia_dev_saayam_rdbms.user_skills (cat_id);
```
**Needed Changes:**
1. Add skill_levels enum and its attribute
2. Add set_updated_at() handler trigger

**Table after changes:**
```sql
CREATE TYPE virginia_dev_saayam_rdbms.skill_levels AS ENUM('BEGINNER', 'INTERMEDIATE', 'ADVANCED', 'EXPERT');
-- Table: user_skills # Updated as on 05/21/2026
-- DROP TABLE IF EXISTS user_skills CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_skills (
    user_id VARCHAR(255),
    cat_id VARCHAR(50) NOT NULL,
	skill_level virginia_dev_saayam_rdbms.skill_levels,
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    PRIMARY KEY (user_id, cat_id),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users(user_id),
    FOREIGN KEY (cat_id) REFERENCES virginia_dev_saayam_rdbms.help_categories(cat_id)
);

-- DROP TRIGGER IF EXISTS trg_user_skills_updated_at ON virginia_dev_saayam_rdbms.user_skills;
CREATE TRIGGER trg_user_skills_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_skills
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();

CREATE INDEX idx_user_skills_cat_id  ON virginia_dev_saayam_rdbms.user_skills (cat_id);
```

### 31. [volunteer_rating](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_volunteer_rating.sql)
```sql
-- Create ENUM type for rating values (0 to 5 stars)
CREATE TYPE rating_enum AS ENUM ('0', '1', '2', '3', '4', '5');

-- Table: volunteer_rating
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.volunteer_rating (
    volunteer_rating_id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    request_id VARCHAR(255) NOT NULL,
    rating rating_enum NOT NULL,
    feedback TEXT,
    last_update_date TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (request_id) REFERENCES virginia_dev_saayam_rdbms.request (request_id) ON DELETE CASCADE ON UPDATE CASCADE
);

-- Indexes for volunteer_rating
CREATE INDEX IF NOT EXISTS idx_volunteer_rating_user_id ON virginia_dev_saayam_rdbms.volunteer_rating (user_id);
CREATE INDEX IF NOT EXISTS idx_volunteer_rating_request_id ON virginia_dev_saayam_rdbms.volunteer_rating (request_id);
```

**Needed Changes:**
1. request_id -> req_id
2. last_update_date -> last_update_at
3. add set_updated_at() handler trigger

**Table after changes:**
```sql
CREATE TYPE virginia_dev_saayam_rdbms.rating_enum AS ENUM ('0', '1', '2', '3', '4', '5');
-- Table: volunteer_rating # Updated as on 05/21/2026
-- DROP TABLE IF EXISTS volunteer_rating CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.volunteer_rating (
    volunteer_rating_id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    req_id VARCHAR(255) NOT NULL,
    rating virginia_dev_saayam_rdbms.rating_enum NOT NULL,
    feedback TEXT,
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (req_id) REFERENCES virginia_dev_saayam_rdbms.request (req_id) ON DELETE CASCADE ON UPDATE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_volunteer_rating_user_id ON virginia_dev_saayam_rdbms.volunteer_rating (user_id);
CREATE INDEX IF NOT EXISTS idx_volunteer_rating_req_id ON virginia_dev_saayam_rdbms.volunteer_rating (req_id);

-- DROP TRIGGER IF EXISTS trg_volunteer_rating_updated_at ON virginia_dev_saayam_rdbms.volunteer_rating;
CREATE TRIGGER trg_volunteer_rating_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.volunteer_rating
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 32. [user_availability](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_user_availability.sql)
```sql
-- Table: user_availability
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_availability (
    user_availability_id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    day_of_week VARCHAR(10) CHECK (day_of_week IN ('Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday')),
    start_time TIMESTAMP NOT NULL,
    end_time TIMESTAMP NOT NULL,
    last_update_date TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id) 
);

-- Indexes for user_availability
CREATE INDEX IF NOT EXISTS idx_user_availability_user_id ON virginia_dev_saayam_rdbms.user_availability (user_id);
```

**Needed Changes:**
1. last_updated_date -> last_updated_at 
2. add set_updated_at() trigger - already declared in DB
3. start_time & end_time timeshaps should be WITHOUT TIMEZONE

**Table after changes:**
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_availability (
    user_availability_id SERIAL PRIMARY KEY,
    user_id VARCHAR(255) NOT NULL,
    day_of_week VARCHAR(10) CHECK (day_of_week IN ('Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday')),
    start_time TIMESTAMP WITHOUT TIME ZONE NOT NULL,
    end_time TIMESTAMP WITHOUT TIME ZONE NOT NULL,
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id)
);
CREATE INDEX IF NOT EXISTS idx_user_availability_user_id ON virginia_dev_saayam_rdbms.user_availability (user_id);

-- DROP TRIGGER IF EXISTS trg_user_availability_updated_at ON virginia_dev_saayam_rdbms.user_availability;
CREATE TRIGGER trg_user_availability_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_availability
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 33. emergency_numbers
```sql
--DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.emergency_numbers;

CREATE TABLE virginia_dev_saayam_rdbms.emergency_numbers (

  en_id                      SERIAL PRIMARY KEY,       
  country_id                         INT NULL,              
  state_id                             VARCHAR(50) NULL,             

  en_name                                 VARCHAR(100) NOT NULL UNIQUE,
  is_country                          BOOLEAN NOT NULL,

  police                                 VARCHAR(75) NULL,
  ambulance                         VARCHAR(75) NULL,
  fire                                      VARCHAR(75) NULL,
  non_emergency_police      VARCHAR(75) NULL,
  cyber_police                       VARCHAR(75) NULL,

  medicare_support              VARCHAR(75) NULL,
  gas_leak                             VARCHAR(75) NULL,
  electricity_outage               VARCHAR(75) NULL,
  water_department              VARCHAR(75) NULL,
  
  disaster_recovery                VARCHAR(75) NULL,             
  flood_help                           VARCHAR(75) NULL,
  earthquake_info                  VARCHAR(75) NULL,
  hurricane_info                     VARCHAR(75) NULL,
  emergency_mgmt               VARCHAR(75) NULL,
  environmental_hazards       VARCHAR(75) NULL,

  transportation_assistance    VARCHAR(75) NULL,
  roadside_assistance             VARCHAR(75) NULL,
  highway_patrol                    VARCHAR(75) NULL,

  suicide                                 VARCHAR(75) NULL,                      
  help_women                        VARCHAR(75) NULL,
  child_abuse                          VARCHAR(75) NULL,
  domestic_abuse                   VARCHAR(75) NULL,
  mental_health                      VARCHAR(75) NULL,
  elderly_abuse                       VARCHAR(75) NULL,           
  poison_control                     VARCHAR(75) NULL,      
  animal_control                     VARCHAR(75) NULL,
  wildlife_rescue                     VARCHAR(75) NULL,
  homeless_services               VARCHAR(75) NULL,
  food_assistance                   VARCHAR(75) NULL,
  FOREIGN KEY (country_id) REFERENCES virginia_dev_saayam_rdbms.country (country_id),
  FOREIGN KEY (state_id) REFERENCES virginia_dev_saayam_rdbms.state (state_id)
 );
```

**Needed Changes:**
1. last_updated_date -> last_updated_at 
2. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql 
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.emergency_numbers(    
    en_id SERIAL PRIMARY KEY,       
    country_id INT NULL,              
    state_id VARCHAR(50) NULL,             
    en_name VARCHAR(100) NOT NULL UNIQUE,
    is_country BOOLEAN NOT NULL,
    police VARCHAR(75) NULL,
    ambulance VARCHAR(75) NULL,
    fire VARCHAR(75) NULL,
    non_emergency_police VARCHAR(75) NULL,
    cyber_police VARCHAR(75) NULL,
    medicare_support VARCHAR(75) NULL,
    gas_leak VARCHAR(75) NULL,
    electricity_outage VARCHAR(75) NULL,
    water_department VARCHAR(75) NULL,
    disaster_recovery VARCHAR(75) NULL,             
    flood_help VARCHAR(75) NULL,
    earthquake_info VARCHAR(75) NULL,
    hurricane_info VARCHAR(75) NULL,
    emergency_mgmt VARCHAR(75) NULL,
    environmental_hazards VARCHAR(75) NULL,
    transportation_assistance VARCHAR(75) NULL,
    roadside_assistance VARCHAR(75) NULL,
    highway_patrol VARCHAR(75) NULL,
    suicide VARCHAR(75) NULL,                      
    help_women VARCHAR(75) NULL,
    child_abuse VARCHAR(75) NULL,
    domestic_abuse VARCHAR(75) NULL,
    mental_health VARCHAR(75) NULL,
    elderly_abuse VARCHAR(75) NULL,           
    poison_control VARCHAR(75) NULL,      
    animal_control VARCHAR(75) NULL,
    wildlife_rescue VARCHAR(75) NULL,
    homeless_services VARCHAR(75) NULL,
    food_assistance VARCHAR(75) NULL,
	last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (country_id) REFERENCES virginia_dev_saayam_rdbms.country (country_id),
    FOREIGN KEY (state_id) REFERENCES virginia_dev_saayam_rdbms.state (state_id)
     );

-- DROP TRIGGER IF EXISTS trg_emergency_numbers_updated_at ON virginia_dev_saayam_rdbms.emergency_numbers;
CREATE TRIGGER trg_emergency_numbers_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.emergency_numbers
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 34. [organization](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_organizations.sql)
```sql
-- Create ENUM types
CREATE TYPE org_type_enum AS ENUM ('non_profit', 'for_profit');
CREATE TYPE org_size_enum AS ENUM ('small', 'medium', 'large');

DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.organizations CASCADE;

CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.organizations (
  org_id VARCHAR(255) PRIMARY KEY,
  org_name VARCHAR(125) NOT NULL,
  street VARCHAR(255),
  city_name VARCHAR(100),
  state_id VARCHAR(50),
  zip_code VARCHAR(10),
  mission TEXT,
  web_url VARCHAR(255) CHECK (web_url IS NULL OR web_url LIKE 'http%'),
  phone VARCHAR(20),
  email VARCHAR(255) CHECK (email IS NULL OR email LIKE '%@%'),
  org_type org_type_enum,
  org_size org_size_enum,
  org_rating INTEGER CHECK (org_rating >= 1 AND org_rating <= 5),
  is_collaborator BOOLEAN,
  created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
  last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),  
  FOREIGN KEY (state_id) REFERENCES states(state_id) ON DELETE SET NULL
);

-- Indexes
CREATE INDEX idx_org_name ON virginia_dev_saayam_rdbms.organizations(org_name);
CREATE INDEX idx_org_state_id ON virginia_dev_saayam_rdbms.organizations(state_id);
CREATE INDEX idx_org_city_state ON virginia_dev_saayam_rdbms.organizations(city_name, state_id);

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.generate_org_id()
    RETURNS trigger
    LANGUAGE 'plpgsql'
    COST 100
    VOLATILE NOT LEAKPROOF
AS $BODY$
DECLARE
    seq_id INT;
    new_id VARCHAR(20);
BEGIN
    seq_id := nextval('virginia_dev_saayam_rdbms.org_id_seq');
    new_id := 'ORG-00-' || LPAD(FLOOR(seq_id / 1000000)::TEXT, 3, '0') || '-' || 
              LPAD(FLOOR((seq_id % 1000000) / 1000)::TEXT, 3, '0') || '-' || 
              LPAD((seq_id % 1000)::TEXT, 3, '0');
    NEW.org_id := new_id;
    RETURN NEW;
END;
$BODY$;

CREATE OR REPLACE TRIGGER before_insert_organizations
    BEFORE INSERT
    ON virginia_dev_saayam_rdbms.organizations
    FOR EACH ROW
    EXECUTE FUNCTION virginia_dev_saayam_rdbms.generate_org_id();
```

**Needed Changes:**
1. SEQ GENERATOR
2. add is_contributor BOOLEAN
3. last_updated_date -> last_updated_at 
4. add set_updated_at() trigger - already declared in DB

**Table after changes:**
```sql
CREATE TYPE virginia_dev_saayam_rdbms.org_type_enum AS ENUM ('non_profit', 'for_profit');
CREATE TYPE virginia_dev_saayam_rdbms.org_size_enum AS ENUM ('small', 'medium', 'large');
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.organizations CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.organizations (
  org_id VARCHAR(255) PRIMARY KEY,
  org_name VARCHAR(125) NOT NULL,
  street VARCHAR(255),
  city_name VARCHAR(100),
  state_id VARCHAR(50),
  zip_code VARCHAR(10),
  mission TEXT,
  web_url VARCHAR(255) CHECK (web_url IS NULL OR web_url LIKE 'http%'),
  phone VARCHAR(20),
  email VARCHAR(255) CHECK (email IS NULL OR email LIKE '%@%'),
  org_type virginia_dev_saayam_rdbms.org_type_enum,
  org_size virginia_dev_saayam_rdbms.org_size_enum,
  org_rating INTEGER CHECK (org_rating >= 1 AND org_rating <= 5),
  is_collaborator BOOLEAN,
  is_contributor BOOLEAN,
  created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
  last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),  
  FOREIGN KEY (state_id) REFERENCES virginia_dev_saayam_rdbms.state(state_id) ON DELETE SET NULL
);

-- DROP TRIGGER IF EXISTS trg_organizations_updated_at ON virginia_dev_saayam_rdbms.organizations;
CREATE TRIGGER trg_organizations_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.organizations
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();

-- Indexes
CREATE INDEX idx_org_name ON virginia_dev_saayam_rdbms.organizations(org_name);
CREATE INDEX idx_org_state_id ON virginia_dev_saayam_rdbms.organizations(state_id);
CREATE INDEX idx_org_city_state ON virginia_dev_saayam_rdbms.organizations(city_name, state_id);

-- ============================================================
-- VIRGINIA (Normal) — ORG-, range 1 → 999,999,999,999
-- ============================================================

CREATE SEQUENCE virginia_dev_saayam_rdbms.org_id_seq
START WITH 1
INCREMENT BY 1
MINVALUE 1
MAXVALUE 999999999999
NO CYCLE;

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.generate_org_id()
RETURNS TRIGGER AS $$
DECLARE
seq_id BIGINT;
padded TEXT;
BEGIN
seq_id := nextval('virginia_dev_saayam_rdbms.org_id_seq');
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
BEFORE INSERT ON virginia_dev_saayam_rdbms.organizations
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.generate_org_id();
```

FOR OTHER REGIONS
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

### 35. [req_add_info](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_req_add_info.sql)
```sql
CREATE TABLE req_add_info (
    id               SERIAL         PRIMARY KEY,       
    req_id           VARCHAR(255)   NOT NULL,
    field_id         VARCHAR(70)    NOT NULL,
    item_id          VARCHAR(100)   NULL,               -- FK to list_item_metadata (list-type fields)
    field_value VARCHAR(255)   NULL,               -- for string/int/float type fields
    UNIQUE (req_id, field_id, item_id),                 -- prevents duplicate answers
    FOREIGN KEY (req_id)   REFERENCES request(req_id),
    FOREIGN KEY (field_id) REFERENCES req_add_info_metadata(field_id),
    FOREIGN KEY (item_id)  REFERENCES list_item_metadata(item_id)  
);
```

**Needed Changes:**
1. add last_updated_at, and its trigger

**Table after changes:**
```sq
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.req_add_info CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.req_add_info (
    info_id               SERIAL         PRIMARY KEY,       
    req_id           VARCHAR(255)   NOT NULL,
    field_id         VARCHAR(70)    NOT NULL,
    item_id          VARCHAR(100)   NULL,               -- FK to list_item_metadata (list-type fields)
    field_value VARCHAR(255)   NULL,
	last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),  -- for string/int/float type fields
    UNIQUE (req_id, field_id, item_id),                 -- prevents duplicate answers
    FOREIGN KEY (req_id)   REFERENCES virginia_dev_saayam_rdbms.request(req_id),
    FOREIGN KEY (field_id) REFERENCES virginia_dev_saayam_rdbms.req_add_info_metadata(field_id),
    FOREIGN KEY (item_id)  REFERENCES virginia_dev_saayam_rdbms.list_item_metadata(item_id)  
);
-- DROP TRIGGER IF EXISTS trg_req_add_info_updated_at ON virginia_dev_saayam_rdbms.req_add_info;
CREATE TRIGGER trg_req_add_info_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.req_add_info
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 36. [req_guest_details](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_request_guest_details.sql) 
```sql
-- This table is only populated when req_for is 1/OTHER  in the 'request' table.
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_guest_details (
    -- The primary key is the foreign key to the request table (one-to-one relationship)
    req_id VARCHAR(255) PRIMARY KEY,
    req_fname VARCHAR(100) NOT NULL,
    req_lname VARCHAR(100) NOT NULL,
    req_email VARCHAR(100),
    req_phone VARCHAR(20) NOT NULL,
    req_age INT,
    req_gender VARCHAR(50),
    req_pref_lang VARCHAR(50),
    FOREIGN KEY (req_id) REFERENCES virginia_dev_saayam_rdbms.request (req_id) ON DELETE CASCADE
);
```

**Needed Changes:**
1. Change table name to req_other_details
2. add last_updated_at, and its trigger
3. reference to user_id

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.request_other_details CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.request_other_details (
    -- The primary key is the foreign key to the request table (one-to-one relationship)
    req_id VARCHAR(255) PRIMARY KEY,
    req_fname VARCHAR(100),
    req_lname VARCHAR(100),
    req_email VARCHAR(100),
    req_phone VARCHAR(20),
    req_age INT,
    req_gender VARCHAR(50),
    req_pref_lang VARCHAR(50),
	last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    user_id VARCHAR(255) PRIMARY KEY,
    FOREIGN KEY (req_id) REFERENCES virginia_dev_saayam_rdbms.request (req_id) ON DELETE CASCADE,
FOREIGN KEY (req_id) REFERENCES virginia_dev_saayam_rdbms.request (req_id) ON DELETE CASCADE
);

-- DROP TRIGGER IF EXISTS trg_request_other_details_updated_at ON virginia_dev_saayam_rdbms.request_other_details;
CREATE TRIGGER trg_request_other_details_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.request_other_details
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```
NOTE: THINKING ABOUT THE SCHEMA FOR THE OTHER REQUEST, THERE NEEDS TO BE A [CONFIRMATION](https://github.com/saayam-for-all/database/issues/224)IF THE USER CHECK IS DONE AFTER OR DURING THE REQUEST CREATION TIME. IF IT'S DONE AT THE TIME OF REQ CREATION, THE TABLE ISN'T NEEDED, SINCE EVERYTHING WOULD BE COVERED BY THE REQUEST TABLE AND THE DETAILS WOULD BE ADDED AS A NEW USER. IF THAT'S NOT DONE, THEN WE NEED THIS TABLE.

### 37. [user_locations](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_user_locations.sql)
```sql
-- User locations table
DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.user_locations CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_locations (
    user_id VARCHAR(255) NOT NULL PRIMARY KEY,
    prev_loc geography(Point, 4326),
    curr_loc geography(Point, 4326),
    updated_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT user_locations_user_fk
        FOREIGN KEY (user_id)
        REFERENCES virginia_dev_saayam_rdbms.users (user_id)
        ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_user_locations_curr_gist
    ON virginia_dev_saayam_rdbms.user_locations USING GIST (curr_loc); 
CREATE INDEX IF NOT EXISTS idx_user_locations_prev_gist
    ON virginia_dev_saayam_rdbms.user_locations USING GIST (prev_loc);

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.fn_shift_prev_loc_user() 
RETURNS trigger
LANGUAGE plpgsql 
AS $$
BEGIN
    IF TG_OP = 'UPDATE' AND NEW.curr_loc IS DISTINCT FROM OLD.curr_loc THEN
        NEW.prev_loc := OLD.curr_loc; 
        NEW.updated_at := now();
    END IF;
    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS trg_shift_prev_loc_user ON virginia_dev_saayam_rdbms.user_locations; 
CREATE TRIGGER trg_shift_prev_loc_user
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_locations 
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.fn_shift_prev_loc_user();

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.fn_locations_insert_as_upsert_user() 
RETURNS trigger
LANGUAGE plpgsql 
AS $$ 
DECLARE 
    k BIGINT;
BEGIN
    k := hashtextextended(NEW.user_id, 0);
    PERFORM pg_advisory_xact_lock(k);
    
    UPDATE virginia_dev_saayam_rdbms.user_locations l
       SET curr_loc = NEW.curr_loc 
    WHERE l.user_id = NEW.user_id;
    
    IF FOUND THEN
        RETURN NULL;
    END IF;
    
    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS trg_locations_insert_as_upsert_user ON virginia_dev_saayam_rdbms.user_locations; 
CREATE TRIGGER trg_locations_insert_as_upsert_user
BEFORE INSERT ON virginia_dev_saayam_rdbms.user_locations 
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.fn_locations_insert_as_upsert_user(); 
```

**Needed Changes:**
1. Change updated_at to last_updated_at, that chnages the triggers too

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.user_locations CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_locations (
    user_id VARCHAR(255) NOT NULL PRIMARY KEY,
    prev_loc geography(Point, 4326),
    curr_loc geography(Point, 4326),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    CONSTRAINT user_locations_user_fk
        FOREIGN KEY (user_id)
        REFERENCES virginia_dev_saayam_rdbms.users (user_id)
        ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_user_locations_curr_gist
    ON virginia_dev_saayam_rdbms.user_locations USING GIST (curr_loc); 
CREATE INDEX IF NOT EXISTS idx_user_locations_prev_gist
    ON virginia_dev_saayam_rdbms.user_locations USING GIST (prev_loc);

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.fn_shift_prev_loc_user() 
RETURNS trigger
LANGUAGE plpgsql 
AS $$
BEGIN
    IF TG_OP = 'UPDATE' AND NEW.curr_loc IS DISTINCT FROM OLD.curr_loc THEN
        NEW.prev_loc := OLD.curr_loc; 
        NEW.last_updated_at := now();
    END IF;
    RETURN NEW;
END;
$$;

--DROP TRIGGER IF EXISTS trg_shift_prev_loc_user ON virginia_dev_saayam_rdbms.user_locations; 
CREATE TRIGGER trg_shift_prev_loc_user
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_locations 
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.fn_shift_prev_loc_user();

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.fn_locations_insert_as_upsert_user() 
RETURNS trigger
LANGUAGE plpgsql 
AS $$ 
DECLARE 
    k BIGINT;
BEGIN
    k := hashtextextended(NEW.user_id, 0);
    PERFORM pg_advisory_xact_lock(k);
    
    UPDATE user_locations l
       SET curr_loc = NEW.curr_loc 
    WHERE l.user_id = NEW.user_id;
    
    IF FOUND THEN
        RETURN NULL;
    END IF;
    
    RETURN NEW;
END;
$$;

-- DROP TRIGGER IF EXISTS trg_locations_insert_as_upsert_user ON user_locations; 
CREATE TRIGGER trg_locations_insert_as_upsert_user
BEFORE INSERT ON virginia_dev_saayam_rdbms.user_locations 
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.fn_locations_insert_as_upsert_user(); 
```

### 38. [user_notification_status](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_user_notification_status.sql)
```sql
CREATE TABLE virginia_dev_saayam_rdbms.user_notification_status (
    user_id VARCHAR(255) PRIMARY KEY,
    last_accessed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users(user_id) ON DELETE CASCADE
);
```
**Needed Changes:**
1. Change the default for timestamp

**Table after changes:**
```sql
CREATE TABLE virginia_dev_saayam_rdbms.user_notification_status (
    user_id VARCHAR(255) PRIMARY KEY,
    last_accessed_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users(user_id) ON DELETE CASCADE
);
```

### 39. [user_org_map]
```sql
CREATE TABLE virginia_dev_saayam_rdbms.user_org_map (
    user_id VARCHAR(255) NOT NULL,
    org_id VARCHAR(255) NOT NULL,
    user_role VARCHAR(50),        -- e.g. 'ADMIN', 'STAFF', 'VOLUNTEER'
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT user_org_map_pk PRIMARY KEY (user_id, org_id),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (org_id) REFERENCES virginia_dev_saayam_rdbms.organizations(org_id) ON DELETE CASCADE
);
```

**Needed Changes:**
1. Add the defaults for created_at and last_updated_at
2. last_updated_at trigger

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.user_org_map CASCADE;
CREATE TABLE virginia_dev_saayam_rdbms.user_org_map (
    user_id VARCHAR(255) NOT NULL,
    org_id VARCHAR(255) NOT NULL,
    user_role VARCHAR(50),        -- e.g. 'ADMIN', 'STAFF', 'VOLUNTEER'
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    CONSTRAINT user_org_map_pk PRIMARY KEY (user_id, org_id),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users(user_id) ON DELETE CASCADE,
    FOREIGN KEY (org_id) REFERENCES virginia_dev_saayam_rdbms.organizations(org_id) ON DELETE CASCADE
);
-- DROP TRIGGER IF EXISTS trg_user_org_map_updated_at ON virginia_dev_saayam_rdbms.user_org_map;
CREATE TRIGGER trg_user_org_map_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_org_map
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 40. [user_signoff](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_user_signoff.sql)
```sql
-- Table: user_signoff
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_signoff (
	signoff_id SERIAL PRIMARY KEY,
    reason VARCHAR(250)
);
```
**Needed Changes:**
1. add last_updated_at and its trigger

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.user_signoff CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_signoff (
	signoff_id SERIAL PRIMARY KEY,
    reason VARCHAR(250),
	is_external_auth BOOLEAN,
	last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC')
);
-- DROP TRIGGER IF EXISTS trg_user_signoff_updated_at ON virginia_dev_saayam_rdbms.user_signoff;
CREATE TRIGGER trg_user_signoff_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_signoff
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 41. [volunteer_locations](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_volunteer_locations.sql)
```sql
-- Volunteer locations table
DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.volunteer_locations CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.volunteer_locations (
    user_id VARCHAR(255) NOT NULL PRIMARY KEY, 
    prev_loc geography(Point, 4326),
    curr_loc geography(Point, 4326),
    updated_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT volunteer_locations_user_fk
        FOREIGN KEY (user_id)
        REFERENCES virginia_dev_saayam_rdbms.volunteer_details (user_id)
        ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_volunteer_locations_curr_gist
    ON virginia_dev_saayam_rdbms.volunteer_locations USING GIST (curr_loc); 
CREATE INDEX IF NOT EXISTS idx_volunteer_locations_prev_gist
    ON virginia_dev_saayam_rdbms.volunteer_locations USING GIST (prev_loc);

-- Trigger function to shift old curr_loc -> prev_loc on update
CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.fn_shift_prev_loc_volunteer() 
RETURNS trigger
LANGUAGE plpgsql 
AS $$
BEGIN
    IF TG_OP = 'UPDATE' AND NEW.curr_loc IS DISTINCT FROM OLD.curr_loc THEN
        NEW.prev_loc := OLD.curr_loc; 
        NEW.updated_at := now();
    END IF;
    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS trg_shift_prev_loc_volunteer ON virginia_dev_saayam_rdbms.volunteer_locations; 
CREATE TRIGGER trg_shift_prev_loc_volunteer
BEFORE UPDATE ON virginia_dev_saayam_rdbms.volunteer_locations 
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.fn_shift_prev_loc_volunteer();

-- Trigger function for INSERT upsert behavior
CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.fn_locations_insert_as_upsert_volunteer() 
RETURNS trigger
LANGUAGE plpgsql 
AS $$ 
DECLARE 
    k BIGINT;
BEGIN
    -- Serialize concurrent inserts for the same user
    k := hashtextextended(NEW.user_id, 0);
    PERFORM pg_advisory_xact_lock(k);
    
    -- If row exists, UPDATE only curr_loc (shift handled by BEFORE UPDATE trigger)
    UPDATE virginia_dev_saayam_rdbms.volunteer_locations l
       SET curr_loc = NEW.curr_loc 
    WHERE l.user_id = NEW.user_id;
    
    IF FOUND THEN
        RETURN NULL;  -- suppress the original INSERT
    END IF;
    
    -- No row yet → proceed with INSERT
    RETURN NEW;
END;
$$;

DROP TRIGGER IF EXISTS trg_locations_insert_as_upsert_volunteer ON virginia_dev_saayam_rdbms.volunteer_locations; 
CREATE TRIGGER trg_locations_insert_as_upsert_volunteer
BEFORE INSERT ON virginia_dev_saayam_rdbms.volunteer_locations 
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.fn_locations_insert_as_upsert_volunteer();
```

**Needed Changes:**
1. change updated_at to last_updated_at and change in triggers too

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.volunteer_locations CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.volunteer_locations (
    user_id VARCHAR(255) NOT NULL PRIMARY KEY, 
    prev_loc geography(Point, 4326),
    curr_loc geography(Point, 4326),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    CONSTRAINT volunteer_locations_user_fk
        FOREIGN KEY (user_id)
        REFERENCES virginia_dev_saayam_rdbms.volunteer_details (user_id)
        ON DELETE CASCADE
);

CREATE INDEX IF NOT EXISTS idx_volunteer_locations_curr_gist
    ON virginia_dev_saayam_rdbms.volunteer_locations USING GIST (curr_loc); 
CREATE INDEX IF NOT EXISTS idx_volunteer_locations_prev_gist
    ON virginia_dev_saayam_rdbms.volunteer_locations USING GIST (prev_loc);

-- Trigger function to shift old curr_loc -> prev_loc on update
CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.fn_shift_prev_loc_volunteer() 
RETURNS trigger
LANGUAGE plpgsql 
AS $$
BEGIN
    IF TG_OP = 'UPDATE' AND NEW.curr_loc IS DISTINCT FROM OLD.curr_loc THEN
        NEW.prev_loc := OLD.curr_loc; 
        NEW.last_updated_at := now();
    END IF;
    RETURN NEW;
END;
$$;

-- DROP TRIGGER IF EXISTS trg_shift_prev_loc_volunteer ON virginia_dev_saayam_rdbms.volunteer_locations; 
CREATE TRIGGER trg_shift_prev_loc_volunteer
BEFORE UPDATE ON virginia_dev_saayam_rdbms.volunteer_locations 
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.fn_shift_prev_loc_volunteer();

-- Trigger function for INSERT upsert behavior

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.fn_locations_insert_as_upsert_volunteer() 
RETURNS trigger
LANGUAGE plpgsql 
AS $$ 
DECLARE 
    k BIGINT;
BEGIN
    -- Serialize concurrent inserts for the same user
    k := hashtextextended(NEW.user_id, 0);
    PERFORM pg_advisory_xact_lock(k);
    
    -- If row exists, UPDATE only curr_loc (shift handled by BEFORE UPDATE trigger)
    UPDATE volunteer_locations l
       SET curr_loc = NEW.curr_loc 
    WHERE l.user_id = NEW.user_id;
    
    IF FOUND THEN
        RETURN NULL;  -- suppress the original INSERT
    END IF;
    
    -- No row yet → proceed with INSERT
    RETURN NEW;
END;
$$;

-- DROP TRIGGER IF EXISTS trg_locations_insert_as_upsert_volunteer ON volunteer_locations; 
CREATE TRIGGER trg_locations_insert_as_upsert_volunteer
BEFORE INSERT ON virginia_dev_saayam_rdbms.volunteer_locations 
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.fn_locations_insert_as_upsert_volunteer();
```

### 42. [req_comments](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_req_comments.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.req_comments (
    -- comment_id is the primary key, using a BIGINT and auto-generated identity (like SERIAL)
    comment_id BIGINT PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    req_id VARCHAR(255) NOT NULL,
    commenter_id VARCHAR(255) NOT NULL,
    comment_desc TEXT NOT NULL,
    created_at TIMESTAMP WITHOUT TIME ZONE NOT NULL DEFAULT NOW(),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT NOW(),
    isdeleted BOOLEAN DEFAULT FALSE,
    CONSTRAINT fk_req_comment_request
        FOREIGN KEY (req_id) 
        REFERENCES virginia_dev_saayam_rdbms.request (req_id) 
        ON UPDATE CASCADE 
        ON DELETE CASCADE,    
    CONSTRAINT fk_req_comment_user
        FOREIGN KEY (commenter_id) 
        REFERENCES virginia_dev_saayam_rdbms.users (user_id) 
        ON UPDATE CASCADE 
        ON DELETE CASCADE
);

-- Index for efficient lookup by request ID
CREATE INDEX IF NOT EXISTS idx_req_comment_req_id
    ON virginia_dev_saayam_rdbms.req_comments (req_id);

-- Index for efficient lookup by commenter ID
CREATE INDEX IF NOT EXISTS idx_req_comment_commenter_id
    ON virginia_dev_saayam_rdbms.req_comments (commenter_id);

-- Index for filtering out soft-deleted comments
CREATE INDEX IF NOT EXISTS idx_req_comment_isdeleted
    ON virginia_dev_saayam_rdbms.req_comments (isdeleted);
```
**Needed Changes:**
1. last_updated_at trigger and its default set to UTC

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.req_comments CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.req_comments (
    -- comment_id is the primary key, using a BIGINT and auto-generated identity (like SERIAL)
    comment_id BIGINT PRIMARY KEY GENERATED BY DEFAULT AS IDENTITY,
    req_id VARCHAR(255) NOT NULL,
    commenter_id VARCHAR(255) NOT NULL,
    comment_desc TEXT NOT NULL,
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    isdeleted BOOLEAN DEFAULT FALSE,
    CONSTRAINT fk_req_comment_request
        FOREIGN KEY (req_id) 
        REFERENCES virginia_dev_saayam_rdbms.request (req_id) 
        ON UPDATE CASCADE 
        ON DELETE CASCADE,    
    CONSTRAINT fk_req_comment_user
        FOREIGN KEY (commenter_id) 
        REFERENCES virginia_dev_saayam_rdbms.users (user_id) 
        ON UPDATE CASCADE 
        ON DELETE CASCADE
);

-- Index for efficient lookup by request ID
CREATE INDEX IF NOT EXISTS idx_req_comment_req_id
    ON virginia_dev_saayam_rdbms.req_comments (req_id);

-- Index for efficient lookup by commenter ID
CREATE INDEX IF NOT EXISTS idx_req_comment_commenter_id
    ON virginia_dev_saayam_rdbms.req_comments (commenter_id);

-- Index for filtering out soft-deleted comments
CREATE INDEX IF NOT EXISTS idx_req_comment_isdeleted
    ON virginia_dev_saayam_rdbms.req_comments (isdeleted);

-- DROP TRIGGER IF EXISTS trg_req_comments_updated_at ON virginia_dev_saayam_rdbms.req_comments;
CREATE TRIGGER trg_req_comments_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.req_comments
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 43. [news_snippet](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_news_snippets.sql)
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.news_snippets (
-- Unique ID for each news entry
news_id SERIAL PRIMARY KEY,    
-- The title or short headline of the news snippet
headline VARCHAR(255) NOT NULL,

-- The detailed text explaining the activity (a couple of sentences)
snippet_text TEXT NOT NULL,
-- The secure S3 path to the image file (URL or Key)
image_path TEXT,
-- JSON to store one or more LinkedIn URLs for mentioned people
-- E.g., [{"name": "PersonA", "url": "..."}]
profile_links JSONB DEFAULT '[]'::jsonb,
-- The date the event occurred, used for chronological ordering 
event_date DATE NOT NULL,
-- When the record was created in the DB
created_at TIMESTAMP DEFAULT NOW(),
last_updated_at TIMESTAMP DEFAULT NOW()
);

CREATE TRIGGER trg_news_snippets_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.news_snippets
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

**Needed Changes:**
1. Add last_updated_at default

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.news_snippets CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.news_snippets (
-- Unique ID for each news entry
news_id SERIAL PRIMARY KEY,    
-- The title or short headline of the news snippet
headline VARCHAR(255) NOT NULL,

-- The detailed text explaining the activity (a couple of sentences)
snippet_text TEXT NOT NULL,
-- The secure S3 path to the image file (URL or Key)
image_path TEXT,
-- JSON to store one or more LinkedIn URLs for mentioned people
-- E.g., [{"name": "PersonA", "url": "..."}]
profile_links JSONB DEFAULT '[]'::jsonb,
-- The date the event occurred, used for chronological ordering 
event_date DATE NOT NULL,    
-- When the record was created in the DB
created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC')
);

CREATE TRIGGER trg_news_snippets_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.news_snippets
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 44. [org_skills](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_org_skills.sql)
```sql
DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.org_skills CASCADE;

CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.org_skills (
  org_id VARCHAR(255),
  cat_id VARCHAR(50),
  assigned_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
  PRIMARY KEY (org_id, cat_id),
  FOREIGN KEY (org_id) REFERENCES virginia_dev_saayam_rdbms.organizations(org_id) ON DELETE CASCADE,
  FOREIGN KEY (cat_id) REFERENCES help_categories(cat_id) ON DELETE CASCADE
);

-- Indexes for optimized Lookups/Joins
-- Note: (org_id, cat_id) is already indexed by the Primary Key.
-- We add an index on cat_id specifically for queries looking up all orgs for a specific skill.
CREATE INDEX idx_org_skills_cat_id ON virginia_dev_saayam_rdbms.org_skills(cat_id);
```

**Needed Changes:**
1. Add last_updated_at and its trigger

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS org_skills CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.org_skills (
  org_id VARCHAR(255),
  cat_id VARCHAR(50),
  assigned_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
  last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
  PRIMARY KEY (org_id, cat_id),
  FOREIGN KEY (org_id) REFERENCES virginia_dev_saayam_rdbms.organizations(org_id) ON DELETE CASCADE,
  FOREIGN KEY (cat_id) REFERENCES virginia_dev_saayam_rdbms.help_categories(cat_id) ON DELETE CASCADE
);

-- Indexes for optimized Lookups/Joins
-- Note: (org_id, cat_id) is already indexed by the Primary Key.
-- We add an index on cat_id specifically for queries looking up all orgs for a specific skill.
CREATE INDEX idx_org_skills_cat_id ON virginia_dev_saayam_rdbms.org_skills(cat_id);

CREATE TRIGGER trg_org_skills_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.org_skills
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 45. [volunteer_applications](https://github.com/saayam-for-all/database/blob/main/ddl/Tables/ddl_volunteer_applications.sql)
```sql
-- ENUM for application status
CREATE TYPE virginia_dev_saayam_rdbms.app_status_type AS ENUM ('STARTED', 'IN_REVIEW', 'ACCEPTED', 'REJECTED');

-- Create the volunteer_applications table
CREATE TABLE virginia_dev_saayam_rdbms.volunteer_applications (
    user_id VARCHAR(255) PRIMARY KEY,
    terms_and_conditions BOOLEAN DEFAULT FALSE,
    terms_accepted_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    govt_id_path TEXT,
    path_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    skill_codes JSON,
    availability JSONB,
    current_page INT DEFAULT 1, -- Changed from TEXT to INT for numerical tracking
    application_status virginia_dev_saayam_rdbms.app_status_type DEFAULT 'STARTED',    
    is_completed BOOLEAN DEFAULT FALSE, --extra precaution    
    created_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
    FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users(user_id)
);

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.updated_at_handler()
RETURNS TRIGGER AS $$
BEGIN
    -- check if the last_updated_at was explicitly changed in the UPDATE statement.
    -- if it WASN'T changed by the API, we force it to the current UTC.
    IF (NEW.last_updated_at IS NOT DISTINCT FROM OLD.last_updated_at) THEN
        NEW.last_updated_at = (now() AT TIME ZONE 'UTC');
    END IF;

    -- handle application table 
    IF (TG_TABLE_NAME = 'volunteer_applications') THEN
        -- Update path timestamp if path changed
        IF (NEW.govt_id_path IS DISTINCT FROM OLD.govt_id_path) THEN
            NEW.path_updated_at = (now() AT TIME ZONE 'UTC');
        END IF;

        -- Update terms timestamp if accepted
        IF (NEW.terms_and_conditions IS TRUE AND (OLD.terms_and_conditions IS FALSE OR OLD.terms_and_conditions IS NULL)) THEN
            NEW.terms_accepted_at = (now() AT TIME ZONE 'UTC');
        END IF;

    -- handle details table 
    ELSIF (TG_TABLE_NAME = 'volunteer_details') THEN
        -- update path1 timestamp if changed
        IF (NEW.govt_id_path1 IS DISTINCT FROM OLD.govt_id_path1) THEN
            NEW.path1_updated_at = (now() AT TIME ZONE 'UTC');
        END IF;
        
        -- update path2 timestamp if changed
        IF (NEW.govt_id_path2 IS DISTINCT FROM OLD.govt_id_path2) THEN
            NEW.path2_updated_at = (now() AT TIME ZONE 'UTC');
        END IF;

        -- update terms timestamp if accepted
        IF (NEW.terms_and_conditions IS TRUE AND (OLD.terms_and_conditions IS FALSE OR OLD.terms_and_conditions IS NULL)) THEN
            NEW.terms_accepted_at = (now() AT TIME ZONE 'UTC');
        END IF;
    END IF;

    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE OR REPLACE FUNCTION virginia_dev_saayam_rdbms.handle_volunteer_application()
RETURNS TRIGGER AS $$
BEGIN
    IF (NEW.application_status = 'ACCEPTED' AND OLD.application_status != 'ACCEPTED') THEN
        
        -- Migrate to volunteer_details
        INSERT INTO virginia_dev_saayam_rdbms.volunteer_details (
            user_id, terms_and_conditions, terms_accepted_at, 
            govt_id_path1, path1_updated_at, path2_updated_at, availability_days, availability_times, 
            created_at, last_updated_at
        ) VALUES (
            NEW.user_id, NEW.terms_and_conditions, NEW.terms_accepted_at,
            NEW.govt_id_path, NEW.path_updated_at, NULL, (NEW.availability -> 'days')::JSONB, (NEW.availability -> 'time')::JSONB,
            NEW.last_updated_at, NEW.last_updated_at
        );

        -- Migrate to user_skills (unrolling the JSON array)
        IF (NEW.skill_codes IS NOT NULL) THEN
            INSERT INTO virginia_dev_saayam_rdbms.user_skills (
                user_id, cat_id, created_at, last_updated_at
            )
            SELECT 
                NEW.user_id, 
                skill_id, 
                NEW.last_updated_at, 
                NEW.last_updated_at
            FROM json_array_elements_text(NEW.skill_codes) AS skill_id;
        END IF;

		DELETE FROM virginia_dev_saayam_rdbms.volunteer_applications WHERE user_id = NEW.user_id;
    END IF;
    
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_volunteer_app_updated_at
    BEFORE UPDATE ON virginia_dev_saayam_rdbms.volunteer_applications
    FOR EACH ROW EXECUTE FUNCTION virginia_dev_saayam_rdbms.updated_at_handler();

CREATE TRIGGER trg_handle_volunteer_application
    AFTER UPDATE ON virginia_dev_saayam_rdbms.volunteer_applications
    FOR EACH ROW EXECUTE FUNCTION virginia_dev_saayam_rdbms.handle_volunteer_application();

ALTER TABLE virginia_dev_saayam_rdbms.volunteer_applications ENABLE TRIGGER trg_volunteer_app_updated_at;
```
**Needed Changes:**
NO CHANGES

### 46. [meetings]() 
```postgresql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.meetings
(
    meeting_id integer NOT NULL,
    meeting_date date NOT NULL,
    start_time timestamp without time zone NOT NULL DEFAULT (now() AT TIME ZONE 'UTC'::text),
    end_time timestamp without time zone DEFAULT (now() AT TIME ZONE 'UTC'::text),
    cohost_id character varying(255) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT meetings_pkey PRIMARY KEY (meeting_id),
    CONSTRAINT meetings_cohost_id_fkey FOREIGN KEY (cohost_id)
        REFERENCES virginia_dev_saayam_rdbms.users (user_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT meetings_check CHECK (end_time > start_time)
)
```
**Needed Changes:**
1. Add last_updated_at and its trigger
2. A couple of indexes do well
3. Add join_url, start_url in text datatype (8/22/2026)

**Table after changes:**
```sql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.meetings (
meeting_id VARCHAR(255) NOT NULL,
meeting_date DATE NOT NULL, 
start_time TIME WITHOUT TIME ZONE NOT NULL,
end_time TIME WITHOUT TIME ZONE NOT NULL,
cohost_id VARCHAR(255) NOT NULL,
last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
join_url TEXT,
start_url TEXT,
-- Primary key constraint 
CONSTRAINT meetings_pk 
PRIMARY KEY(meeting_id, cohost_id),

--Unique idenitifer for table 
CONSTRAINT meetings_meeting_id_unique
UNIQUE(meeting_id), 

-- Foreign key constraint
CONSTRAINT meetings_fk
FOREIGN KEY (cohost_id)
REFERENCES virginia_dev_saayam_rdbms.users(user_id),

-- Time check constraint
CONSTRAINT meetings_time_chk 
CHECK (end_time>start_time)
 );

CREATE TRIGGER trg_meetings_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.meetings
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 47. [meeting_participants]() 
```postgresql
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.meeting_participants
(
    meeting_id integer NOT NULL DEFAULT nextval('virginia_dev_saayam_rdbms.meeting_participants_meeting_id_seq'::regclass),
    participant_id character varying(255) COLLATE pg_catalog."default" NOT NULL,
    CONSTRAINT meeting_participants_pkey PRIMARY KEY (meeting_id, participant_id),
    CONSTRAINT meeting_participants_meeting_id_fkey FOREIGN KEY (meeting_id)
        REFERENCES virginia_dev_saayam_rdbms.meetings (meeting_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT meeting_participants_participant_id_fkey FOREIGN KEY (participant_id)
        REFERENCES virginia_dev_saayam_rdbms.users (user_id) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION
)
CREATE INDEX IF NOT EXISTS mp_meeting_id_idx
    ON virginia_dev_saayam_rdbms.meeting_participants USING btree
    (meeting_id ASC NULLS LAST)
    TABLESPACE pg_default;
```

**Needed Changes:**
1. Add last_updated_at and its trigger
2. A couple of indexes do well

**Table after changes:**
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.meeting_participants CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.meeting_participants(
    meeting_id VARCHAR(255) NOT NULL,
    participant_id VARCHAR(255) NOT NULL, 
    last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),

    --Unique identifer for table 
    CONSTRAINT meeting_participant_pk 
    PRIMARY KEY (meeting_id, participant_id),

    -- Foreign key constraint for meeting_id
    CONSTRAINT meeting_participant_meetingid_fk
    FOREIGN KEY (meeting_id) 
    REFERENCES virginia_dev_saayam_rdbms.meetings(meeting_id),

    -- Foreign key constraint for participant_id
    CONSTRAINT meeting_participant_participant_fk
    FOREIGN KEY (participant_id)
    REFERENCES virginia_dev_saayam_rdbms.users(user_id)

);
-- Index to pull participants for a particular meeting
CREATE INDEX IF NOT EXISTS mp_meeting_id_idx
ON virginia_dev_saayam_rdbms.meeting_participants(meeting_id); 

CREATE TRIGGER trg_meeting_participants_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.meeting_participants
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

### 48. [user_category_map]() 
```sql
-- DROP TABLE IF EXISTS virginia_dev_saayam_rdbms.user_category_map CASCADE;
CREATE TABLE IF NOT EXISTS virginia_dev_saayam_rdbms.user_category_map (
user_id VARCHAR(255) NOT NULL, 
user_category_id INT NOT NULL, 
last_updated_at TIMESTAMP WITHOUT TIME ZONE DEFAULT (now() AT TIME ZONE 'UTC'),
PRIMARY KEY (user_id, user_category_id), 
FOREIGN KEY (user_id) REFERENCES virginia_dev_saayam_rdbms.users (user_id) ON DELETE CASCADE, 
FOREIGN KEY (user_category_id) REFERENCES virginia_dev_saayam_rdbms.user_category (user_category_id) ON DELETE CASCADE ); 

CREATE TRIGGER trg_user_category_map_updated_at
BEFORE UPDATE ON virginia_dev_saayam_rdbms.user_category_map
FOR EACH ROW
EXECUTE FUNCTION virginia_dev_saayam_rdbms.set_updated_at();
```

**Needed Changes:**
NO CHANGES