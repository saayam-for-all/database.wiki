## Roles and Their Privileges
Below are the logical roles that can be created in PostgreSQL to define levels of access:
### 1. admin_role
**Permissions:**<br>
a. Superuser - Can manage all DB operations, users, schemas, etc.<br>
b. Full schema access - All tables, views, and functions. <br>
**Snippet:**<br>
`CREATE ROLE admin_role;`<br>
`GRANT rds_superuser TO admin_role;`<br>
### 2.	developer_role
**Permissions:**<br>
a. Connect to DB<br>	
b. Read data<br>
c. Write/Update/Delete data<br>
d. Create temp tables, functions (Optional)<br>
e. Cannot manage roles/schemas	<br>
**Snippet:**<br>
`CREATE ROLE developer_role;`<br>
`GRANT CONNECT ON DATABASE your_db TO developer_role;`<br>
`GRANT USAGE ON SCHEMA public TO developer_role;`<br>
`GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO developer_role;`<br>
`//For new tables`<br>
`ALTER DEFAULT PRIVILEGES IN SCHEMA public`<br>
`GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO developer_role;`<br>
### 3.	readonly_role
**Permissions:**<br>
a. Connect to DB	<br>
b. Read data	<br>
c. No write/delete privileges	<br>
d. Safe for reporting & dashboards <br>	
**Snippet:**<br>
`CREATE ROLE readonly_role;` <br>
`GRANT CONNECT ON DATABASE your_db TO readonly_role;`<br>
`GRANT USAGE ON SCHEMA public TO readonly_role;`<br>
`GRANT SELECT ON ALL TABLES IN SCHEMA public TO readonly_role;`<br>
`ALTER DEFAULT PRIVILEGES IN SCHEMA public`<br>
`GRANT SELECT ON TABLES TO readonly_role;`<br>
<br>
In AWS RDS PostgreSQL, user access can be managed in two ways:<br>
* IAM-Based Authentication<br>
AWS IAM users authenticate via temporary tokens and are mapped to database users. This is secure, auditable, and integrates well with AWS-wide access policies.<br>
* PostgreSQL-Native Users<br>
Users are created directly in the database using CREATE USER. It's simpler and faster to set up, but it involves static credentials, making it less secure for large teams.

## IAM Authentication
### _How to Set It Up?_
### 1. Create an IAM user (e.g., first_last)
Will be used to log in to the PostgreSQL database using secure, short-term tokens<br>
### 2. Give them:
To let this IAM user connect to the RDS database securely, you must<br>
a. Attach managed policies - <br>
> AmazonRDSFullAccess<br>
> AmazonRDSDataFullAccess (if using Data API)<br>

b. Add custom inline policy – <br>
which allows the users to connect to specific DB user inside PostgreSQL.<br>

> {<br>
>   "Effect": "Allow",<br>
>   "Action": "rds-db:connect",<br>
>   "Resource": "arn:aws:rds-db:<region>:<account-id>:dbuser:<dbi-resource-id>/<db-username>"<br>
> <br>

where,<br>
region - us-east-1 or your RDS region<br>
account-id - your AWS account number<br>
dbi-resource-id - unique RDS instance ID (from RDS console)<br>
db-username - the PostgreSQL username you will create (e.g., first_last)<br>
### 3. Enable IAM Authentication on RDS
1. Go to RDS Console → Databases<br>
2. Click on your DB instance<br>
3. Under Connectivity & Security, find: Check "IAM DB authentication" and set it to Enabled<br>
4. Click Modify → Apply Immediately or during next maintenance<br>
5. This tells RDS: “Allow users to log in using AWS IAM tokens.”<br>
### 4. In PostgreSQL: <br>
The IAM user must be mapped to a PostgreSQL user with the same name.<br>
`CREATE USER first_last WITH LOGIN;`<br>
`GRANT developer_role TO ajith_dev;`<br>
### 5. They log in using AWS CLI token (secure) valid for 15 minutes only.
### _For Developers on how to access the database_
### 1. Need to have AWS CLI tool installed<br>
Windows: https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html<br>
Mac: brew install awscli<br>
### 2. Configure AWS CLI with IAM Credentials<br>
Open terminal & run:<br>
`aws configure`<br>
You will be prompted to enter: <br>
`AWS Access Key ID: <Paste here>`<br>
`AWS Secret Access Key: <Paste here>`<br>
`Default region name: us-east-1 (or your region)`<br>
`Default output format: json`<br>
<br>
**Where do I get Access Key ID & Secret Key?**<br>
a.	If you only have an AWS console username/password:<br>
b.	Log into AWS Console with the link provided (e.g., https://123456789012.signin.aws.amazon.com/console)<br>
c.	Click your username (top right) > Security credentials<br>
d.	Scroll to Access Keys > Click Create access key<br>
e.	Save the Access Key ID and Secret Key securely<br>
f.	If this section is missing, ask your AWS admin to generate it for you.<br>
### 3. Generate IAM Authentication Token
`aws rds generate-db-auth-token \`<br>
  `--hostname your-db-endpoint.rds.amazonaws.com \`<br>
  `--port 5432 \`<br>
  `--region your-region \`<br>
  `--username your_db_username`<br>
This gives a temporary password (token). 
### 4. Use This Token to Log In
**Option 1: Log in Using psql (Command Line)**<br>
In your terminal, run this full command:<br>
`psql "host=your-db-endpoint \`<br>
      `port=5432 \`<br>
      `dbname=your_db_name \`<br>
      `user=ajith_dev \`<br>
      `password=THE_TOKEN_YOU_JUST_GENERATED \`<br>
      `sslmode=require"`<br>
where,<br>
your-db-endpoint - Your RDS endpoint (e.g., your-db.abcdefg.us-east-1.rds.amazonaws.com)<br>
your_db_name - Your PostgreSQL database name<br>
THE_TOKEN_YOU_JUST_GENERATED - Paste the full token from the previous step<br>
SSL is required - PostgreSQL won’t accept IAM login without it.<br>
<br>
**Option 2: Use DBeaver, pgAdmin, or Other DB Client**<br>
In DBeaver:<br>
Click New Database Connection → Select PostgreSQL<br>
Fill out:<br>
&nbsp;&nbsp;&nbsp;&nbsp;Host: your-db-endpoint<br>
&nbsp;&nbsp;&nbsp;&nbsp;Port: 5432<br>
&nbsp;&nbsp;&nbsp;&nbsp;Database: your database name<br>
&nbsp;&nbsp;&nbsp;&nbsp;Username: ajith_dev<br>
&nbsp;&nbsp;&nbsp;&nbsp;Password: paste the token<br>
Go to SSL tab → Enable SSL mode: require<br>
Click Test Connection <br>
<br>
In pgAdmin:<br>
Right-click Servers → Click Create → Server<br>
Under the General tab:<br>
&nbsp;&nbsp;&nbsp;&nbsp;Name your connection (e.g., RDS IAM PostgreSQL)<br>
&nbsp;&nbsp;&nbsp;&nbsp;Go to the Connection tab<br>
Now fill in the actual database connection details:<br>
&nbsp;&nbsp;&nbsp;&nbsp;Host name/address - your-db-endpoint.rds.amazonaws.com<br>
&nbsp;&nbsp;&nbsp;&nbsp;Port - 5432<br>
&nbsp;&nbsp;&nbsp;&nbsp;Maintenance database - your_db_name<br>
&nbsp;&nbsp;&nbsp;&nbsp;Username - IAM user (e.g., first_last)<br>
&nbsp;&nbsp;&nbsp;&nbsp;Password - Paste the token you generated<br>
&nbsp;&nbsp;&nbsp;&nbsp;Save Password - DO NOT save — token expires in 15 mins<br>
Use SSL - Required (see below)<br>
SSL Configuration<br>
&nbsp;&nbsp;&nbsp;&nbsp;Click the SSL tab:<br>
&nbsp;&nbsp;&nbsp;&nbsp;SSL Mode: require (or verify-ca/verify-full if you're using a certificate)<br>
&nbsp;&nbsp;&nbsp;&nbsp;SSL is mandatory for IAM authentication to work.<br>
&nbsp;&nbsp;&nbsp;&nbsp;Click Save and Connect<br>

**Download the RDS Root SSL Certificate (if needed for: verify-full, etc)**
You can get it directly from Amazon:<br>
https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html<br>
Scroll to the section called "Using SSL/TLS to Encrypt a Connection to a DB Instance"<br>
Direct Download Links (Choose based on region/RDS type):<br>
Global/Broadly used (recommended): rds-combined-ca-bundle.pem<br>
Save the file to a location you can access easily (e.g., ~/certs/rds-combined-ca-bundle.pem on Linux/Mac or C:\\certs\\rds-ca.pem on Windows)<br>

## PostgreSQL-Native Users
This method involves creating users directly inside the PostgreSQL database and assigning them roles (like readonly, developer, admin) — without involving AWS IAM at all.<br>
1. Log in to PostgreSQL (via pgAdmin, psql, DBeaver): Use a superuser like postgres or rdsadmin.<br>
2. Create the Database User<br>
`CREATE USER first_last WITH LOGIN PASSWORD 'StrongPassword123!';`<br>
This password is stored in the DB.<br>
3. Assign Role to the User<br>
`GRANT readonly_role TO ananya_ro;`<br>
4. How the User Logs In:<br>
Using psql CLI:<br>

> psql -U first_last -h your-db-host.rds.amazonaws.com -d your_database_name<br>

Using GUI tools like pgAdmin, DBeaver, or DataGrip:<br>

> Host: your RDS endpoint<br>
> Port: 5432<br>
> Username: first_last<br>
> Password: 'StrongPassword123!'<br>
> SSL: require or prefer<br>

# Review & Final Method Implementation
Right now, <br>
The IAM authentication is tested on the Ireland Region only.
And, database roles are created for the Virginia region, for developers from different teams to work on.