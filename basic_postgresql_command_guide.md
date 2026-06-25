# Basic PostgreSQL Command Guide

This guide explains common PostgreSQL commands for creating databases, creating users, assigning permissions, connecting to databases, and performing basic administration. It includes examples for Linux, Windows PowerShell, SQL Shell, and pgAdmin.

---

## 1. PostgreSQL Command Modes

PostgreSQL is commonly managed in two places:

### Linux shell

Commands run from the operating system terminal.

Example:

```bash
sudo -u postgres psql
```

### PostgreSQL prompt

Commands run inside the PostgreSQL interactive shell, usually shown as:

```text
postgres=#
```

Example:

```sql
CREATE DATABASE appdb;
```

---

## 2. Log In to PostgreSQL

### Log in as the PostgreSQL admin user

On many Linux systems, PostgreSQL creates a system user named `postgres`.

```bash
sudo -u postgres psql
```

You should now be inside the PostgreSQL prompt.

### Exit the PostgreSQL prompt

```sql
\q
```

---

## 3. Check PostgreSQL Version

Inside `psql`:

```sql
SELECT version();
```

From the Linux shell:

```bash
psql --version
```

---

## 4. List Existing Databases

Inside `psql`:

```sql
\l
```

Or:

```sql
\list
```

---

## 5. Create a New Database

Example:

```sql
CREATE DATABASE appdb;
```

Recommended naming style:

```sql
CREATE DATABASE myapp_production;
CREATE DATABASE myapp_testing;
CREATE DATABASE inventory_db;
```

Database names should usually be lowercase, use underscores instead of spaces, and avoid special characters.

---

## 6. Create a New User

In PostgreSQL, users are technically called roles. A role can be used as a login user if it has the `LOGIN` permission.

### Create a user with a password

```sql
CREATE USER appuser WITH PASSWORD 'ChangeThisStrongPassword';
```

Equivalent role-based syntax:

```sql
CREATE ROLE appuser WITH LOGIN PASSWORD 'ChangeThisStrongPassword';
```

---

## 7. Create a Database and User Together

A common setup is to create a database, create a user, and give that user ownership or permissions.

### Option A: Create database, create user, grant privileges

```sql
CREATE DATABASE appdb;

CREATE USER appuser WITH PASSWORD 'ChangeThisStrongPassword';

GRANT ALL PRIVILEGES ON DATABASE appdb TO appuser;
```

### Option B: Create user first, then create database owned by that user

```sql
CREATE USER appuser WITH PASSWORD 'ChangeThisStrongPassword';

CREATE DATABASE appdb OWNER appuser;
```

This is often cleaner because the application user owns the database from the beginning.

---

## 8. Connect to a Specific Database

From inside `psql`:

```sql
\c appdb
```

From the Linux shell:

```bash
psql -U appuser -d appdb
```

If connecting to a local server using TCP:

```bash
psql -h localhost -U appuser -d appdb
```

If connecting to a remote PostgreSQL server:

```bash
psql -h 192.168.1.50 -U appuser -d appdb
```

---

## 9. Grant Database Permissions

Grant all privileges on a database:

```sql
GRANT ALL PRIVILEGES ON DATABASE appdb TO appuser;
```

Allow a user to connect to a database:

```sql
GRANT CONNECT ON DATABASE appdb TO appuser;
```

Allow a user to create objects inside a database:

```sql
GRANT CREATE ON DATABASE appdb TO appuser;
```

---

## 10. Grant Schema Permissions

PostgreSQL databases contain schemas. The default schema is usually `public`.

After connecting to the database:

```sql
\c appdb
```

Grant schema usage:

```sql
GRANT USAGE ON SCHEMA public TO appuser;
```

Allow the user to create objects in the schema:

```sql
GRANT CREATE ON SCHEMA public TO appuser;
```

Grant all privileges on the public schema:

```sql
GRANT ALL ON SCHEMA public TO appuser;
```

---

## 11. Grant Table Permissions

After connecting to the target database:

```sql
\c appdb
```

Grant permissions on all existing tables:

```sql
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO appuser;
```

Grant permissions on all existing sequences:

```sql
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO appuser;
```

Grant permissions on all existing functions:

```sql
GRANT ALL PRIVILEGES ON ALL FUNCTIONS IN SCHEMA public TO appuser;
```

---

## 12. Set Default Permissions for Future Tables

Granting privileges on existing tables does not automatically apply to future tables.

To apply permissions to future tables:

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT ALL PRIVILEGES ON TABLES TO appuser;
```

For future sequences:

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT ALL PRIVILEGES ON SEQUENCES TO appuser;
```

For future functions:

```sql
ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT ALL PRIVILEGES ON FUNCTIONS TO appuser;
```

---

## 13. Change a User Password

```sql
ALTER USER appuser WITH PASSWORD 'NewStrongPassword';
```

---

## 14. Rename a Database

You cannot rename a database while connected to it.

Connect to a different database first, such as `postgres`:

```sql
\c postgres
```

Then rename the database:

```sql
ALTER DATABASE old_db_name RENAME TO new_db_name;
```

---

## 15. Rename a User

```sql
ALTER USER old_username RENAME TO new_username;
```

---

## 16. Delete a Database

Warning: this permanently removes the database and its data.

```sql
DROP DATABASE appdb;
```

If users are connected to the database, PostgreSQL may block the drop operation.

You can disconnect active users with:

```sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'appdb';
```

Then drop the database:

```sql
DROP DATABASE appdb;
```

---

## 17. Delete a User

Before deleting a user, remove their privileges and ownership of objects.

```sql
DROP USER appuser;
```

If the user owns objects, you may need to reassign ownership first:

```sql
REASSIGN OWNED BY appuser TO postgres;
DROP OWNED BY appuser;
DROP USER appuser;
```

---

## 18. List Users and Roles

Inside `psql`:

```sql
\du
```

Or:

```sql
\dg
```

---

## 19. List Tables

Connect to the database first:

```sql
\c appdb
```

Then list tables:

```sql
\dt
```

List tables from all schemas:

```sql
\dt *.*
```

---

## 20. Describe a Table

```sql
\d table_name
```

Example:

```sql
\d customers
```

For more detail:

```sql
\d+ customers
```

---

## 21. Create a Basic Table

```sql
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## 22. Insert Data

```sql
INSERT INTO customers (name, email)
VALUES ('John Smith', 'john@example.com');
```

---

## 23. Query Data

```sql
SELECT * FROM customers;
```

Select specific columns:

```sql
SELECT name, email FROM customers;
```

Filter results:

```sql
SELECT * FROM customers
WHERE email = 'john@example.com';
```

---

## 24. Update Data

```sql
UPDATE customers
SET email = 'newemail@example.com'
WHERE id = 1;
```

Always use a `WHERE` clause unless you intentionally want to update every row.

---

## 25. Delete Data

```sql
DELETE FROM customers
WHERE id = 1;
```

Always use a `WHERE` clause unless you intentionally want to delete every row.

---

## 26. Backup a Database

From the Linux shell:

```bash
pg_dump -U appuser -d appdb > appdb_backup.sql
```

With host specified:

```bash
pg_dump -h localhost -U appuser -d appdb > appdb_backup.sql
```

Compressed custom-format backup:

```bash
pg_dump -U appuser -d appdb -F c -f appdb_backup.dump
```

---

## 27. Restore a Database

Restore from a plain SQL backup:

```bash
psql -U appuser -d appdb < appdb_backup.sql
```

Restore from a custom-format backup:

```bash
pg_restore -U appuser -d appdb appdb_backup.dump
```

---

## 28. Common Full Setup Example

This example creates a production database and application user.

```bash
sudo -u postgres psql
```

Inside PostgreSQL:

```sql
CREATE USER myapp_user WITH PASSWORD 'UseAStrongPasswordHere';

CREATE DATABASE myapp_production OWNER myapp_user;

\c myapp_production

GRANT ALL ON SCHEMA public TO myapp_user;

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT ALL PRIVILEGES ON TABLES TO myapp_user;

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT ALL PRIVILEGES ON SEQUENCES TO myapp_user;

\q
```

Test the login:

```bash
psql -h localhost -U myapp_user -d myapp_production
```

---

## 29. Useful `psql` Shortcuts

| Command | Description |
|---|---|
| `\l` | List databases |
| `\c database_name` | Connect to a database |
| `\dt` | List tables |
| `\d table_name` | Describe a table |
| `\du` | List users and roles |
| `\dn` | List schemas |
| `\df` | List functions |
| `\q` | Quit psql |
| `\?` | Show psql command help |
| `\h` | Show SQL command help |

---

## 30. Good Practices

Use separate users for separate applications.

Do not use the `postgres` admin account as an application login.

Use strong passwords.

Give users only the permissions they need.

Use database ownership when one application should fully control one database.

Back up databases before making major changes.

Be careful with `DROP`, `DELETE`, and `UPDATE` commands.

Use lowercase database names, usernames, table names, and column names unless you have a specific reason not to.

---

## 31. Troubleshooting

### Password authentication failed

Check that the username and password are correct:

```bash
psql -h localhost -U appuser -d appdb
```

You may also need to check PostgreSQL authentication settings in `pg_hba.conf`.

### Database does not exist

List databases:

```sql
\l
```

Then confirm the database name.

### Permission denied for schema public

Connect to the database as an admin and run:

```sql
GRANT USAGE ON SCHEMA public TO appuser;
GRANT CREATE ON SCHEMA public TO appuser;
```

### Permission denied for table

Connect to the database as an admin and run:

```sql
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO appuser;
```

### User cannot create tables

Connect to the database as an admin and run:

```sql
GRANT CREATE ON SCHEMA public TO appuser;
```

---

## 32. Safer Application User Example

For many applications, the app user should only have access to one database.

```sql
CREATE USER appuser WITH PASSWORD 'StrongPasswordHere';

CREATE DATABASE appdb OWNER appuser;
```

Then connect as that user:

```bash
psql -h localhost -U appuser -d appdb
```

This keeps the application isolated from other PostgreSQL databases.

---

# Windows PostgreSQL Instructions

This section covers the common PostgreSQL workflow on Windows.

---

## 1. Installing PostgreSQL on Windows

The easiest method is to use the official PostgreSQL Windows installer.

During installation, you will usually be asked to configure:

| Setting | Description |
|---|---|
| Installation Directory | Where PostgreSQL will be installed |
| Data Directory | Where database files will be stored |
| Password | Password for the default `postgres` admin user |
| Port | Default is usually `5432` |
| Locale | Usually leave as default |

Remember the password you set for the `postgres` user. You will need it to log in.

---

## 2. PostgreSQL Tools on Windows

A standard Windows PostgreSQL install usually includes:

| Tool | Purpose |
|---|---|
| pgAdmin | Graphical administration tool |
| SQL Shell / psql | Command-line PostgreSQL shell |
| Stack Builder | Optional tool for add-ons |
| PostgreSQL service | Background database server |

---

## 3. Open PostgreSQL from the Start Menu

After installation, open:

```text
Start Menu > PostgreSQL > SQL Shell (psql)
```

You will usually be prompted for:

```text
Server [localhost]:
Database [postgres]:
Port [5432]:
Username [postgres]:
Password:
```

For a basic local login, press Enter for the default values until it asks for the password.

Example:

```text
Server [localhost]: 
Database [postgres]: 
Port [5432]: 
Username [postgres]: 
Password for user postgres:
```

After login, you should see something like:

```text
postgres=#
```

---

## 4. Add PostgreSQL to the Windows PATH

If `psql` does not work from Command Prompt or PowerShell, PostgreSQL may not be in your Windows PATH.

The default binary folder is usually similar to:

```text
C:\Program Files\PostgreSQL\16\bin
```

Your version number may be different.

### Add PostgreSQL to PATH

1. Open the Start Menu.
2. Search for `Environment Variables`.
3. Open `Edit the system environment variables`.
4. Click `Environment Variables`.
5. Under `System variables`, select `Path`.
6. Click `Edit`.
7. Click `New`.
8. Add the PostgreSQL `bin` folder.

Example:

```text
C:\Program Files\PostgreSQL\16\bin
```

9. Click OK on all windows.
10. Close and reopen Command Prompt or PowerShell.

Test it:

```powershell
psql --version
```

---

## 5. Connect Using PowerShell or Command Prompt

Once PostgreSQL is in your PATH, you can connect from PowerShell or Command Prompt.

```powershell
psql -U postgres -d postgres
```

Using localhost:

```powershell
psql -h localhost -U postgres -d postgres
```

Using a different database and user:

```powershell
psql -h localhost -U appuser -d appdb
```

You will be prompted for the user's password.

---

## 6. Create a New Database and User on Windows

Open SQL Shell or run `psql` from PowerShell:

```powershell
psql -h localhost -U postgres -d postgres
```

Then run:

```sql
CREATE USER appuser WITH PASSWORD 'StrongPasswordHere';

CREATE DATABASE appdb OWNER appuser;
```

Exit:

```sql
\q
```

Test the new user:

```powershell
psql -h localhost -U appuser -d appdb
```

---

## 7. Using pgAdmin on Windows

pgAdmin is the graphical PostgreSQL management tool.

Open:

```text
Start Menu > PostgreSQL > pgAdmin
```

Common tasks in pgAdmin:

| Task | Where |
|---|---|
| View servers | Left sidebar |
| Create database | Right-click Databases |
| Create user/role | Login/Group Roles |
| Run SQL commands | Query Tool |
| Backup database | Right-click database > Backup |
| Restore database | Right-click database > Restore |

---

## 8. Create a Database in pgAdmin

1. Open pgAdmin.
2. Expand your PostgreSQL server.
3. Right-click `Databases`.
4. Select `Create > Database`.
5. Enter the database name.

Example:

```text
appdb
```

6. Set the owner if needed.

Example owner:

```text
appuser
```

7. Click Save.

---

## 9. Create a User in pgAdmin

1. Open pgAdmin.
2. Expand your PostgreSQL server.
3. Right-click `Login/Group Roles`.
4. Select `Create > Login/Group Role`.
5. On the `General` tab, enter the username.

Example:

```text
appuser
```

6. On the `Definition` tab, enter the password.
7. On the `Privileges` tab, make sure `Can login?` is enabled.
8. Click Save.

---

## 10. Run SQL Commands in pgAdmin

1. Open pgAdmin.
2. Select the database.
3. Click `Query Tool`.
4. Enter SQL commands.

Example:

```sql
CREATE TABLE customers (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Run the query using the execute button.

---

## 11. Start, Stop, or Restart PostgreSQL on Windows

PostgreSQL runs as a Windows service.

### Using Services

1. Open the Start Menu.
2. Search for `Services`.
3. Find a service named similar to:

```text
postgresql-x64-16
```

4. Right-click it.
5. Choose `Start`, `Stop`, or `Restart`.

The version number may be different.

### Using PowerShell as Administrator

List PostgreSQL services:

```powershell
Get-Service *postgres*
```

Restart PostgreSQL:

```powershell
Restart-Service postgresql-x64-16
```

Stop PostgreSQL:

```powershell
Stop-Service postgresql-x64-16
```

Start PostgreSQL:

```powershell
Start-Service postgresql-x64-16
```

Replace `postgresql-x64-16` with your actual service name.

---

## 12. Find the PostgreSQL Configuration Files on Windows

The data directory is usually similar to:

```text
C:\Program Files\PostgreSQL\16\data
```

Important files:

| File | Purpose |
|---|---|
| `postgresql.conf` | Main server configuration |
| `pg_hba.conf` | Authentication rules |
| `pg_ident.conf` | User mapping rules |

Common reasons to edit these files:

| File | Common Change |
|---|---|
| `postgresql.conf` | Enable remote connections |
| `pg_hba.conf` | Allow specific users, IPs, or networks |

Restart PostgreSQL after editing configuration files.

---

## 13. Enable Remote Connections on Windows

Only do this when you understand the security impact.

Edit `postgresql.conf` and find:

```text
#listen_addresses = 'localhost'
```

Change it to:

```text
listen_addresses = '*'
```

Then edit `pg_hba.conf` and add a rule for your network.

Example for a private LAN:

```text
host    all     all     192.168.1.0/24     scram-sha-256
```

Restart PostgreSQL after saving changes.

Then connect from another machine:

```powershell
psql -h 192.168.1.50 -U appuser -d appdb
```

---

## 14. Windows Backup Commands

Back up a database from PowerShell or Command Prompt:

```powershell
pg_dump -h localhost -U appuser -d appdb -f C:\Backups\appdb_backup.sql
```

Custom-format backup:

```powershell
pg_dump -h localhost -U appuser -d appdb -F c -f C:\Backups\appdb_backup.dump
```

If the backup folder does not exist, create it first:

```powershell
New-Item -ItemType Directory -Path C:\Backups
```

---

## 15. Windows Restore Commands

Restore from a plain SQL backup:

```powershell
psql -h localhost -U appuser -d appdb -f C:\Backups\appdb_backup.sql
```

Restore from a custom-format backup:

```powershell
pg_restore -h localhost -U appuser -d appdb C:\Backups\appdb_backup.dump
```

For a clean restore, you may create a new empty database first:

```powershell
psql -h localhost -U postgres -d postgres
```

Then:

```sql
CREATE DATABASE appdb_restore OWNER appuser;
\q
```

Restore into the new database:

```powershell
pg_restore -h localhost -U appuser -d appdb_restore C:\Backups\appdb_backup.dump
```

---

## 16. Windows Example: Full New App Setup

Open PowerShell:

```powershell
psql -h localhost -U postgres -d postgres
```

Run:

```sql
CREATE USER myapp_user WITH PASSWORD 'UseAStrongPasswordHere';

CREATE DATABASE myapp_production OWNER myapp_user;

\c myapp_production

GRANT ALL ON SCHEMA public TO myapp_user;

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT ALL PRIVILEGES ON TABLES TO myapp_user;

ALTER DEFAULT PRIVILEGES IN SCHEMA public
GRANT ALL PRIVILEGES ON SEQUENCES TO myapp_user;

\q
```

Test the application user:

```powershell
psql -h localhost -U myapp_user -d myapp_production
```

---

## 17. Windows Troubleshooting

### `psql` is not recognized

PostgreSQL is probably not in your PATH.

Use the full path:

```powershell
& "C:\Program Files\PostgreSQL\16\bin\psql.exe" -U postgres -d postgres
```

Or add the PostgreSQL `bin` folder to PATH.

### Cannot connect to server

Make sure the PostgreSQL service is running:

```powershell
Get-Service *postgres*
```

Start it if needed:

```powershell
Start-Service postgresql-x64-16
```

### Password authentication failed

Confirm the username and password.

For the default admin account, the username is usually:

```text
postgres
```

### Port already in use

PostgreSQL commonly uses port `5432`.

Check what is using the port:

```powershell
netstat -ano | findstr :5432
```

### pgAdmin opens but server is not connected

Right-click the server in pgAdmin and choose `Connect Server`.

Enter the password for the `postgres` user.

---

## 18. Windows Quick Reference

### Open SQL Shell

```text
Start Menu > PostgreSQL > SQL Shell (psql)
```

### Connect from PowerShell

```powershell
psql -h localhost -U postgres -d postgres
```

### Create user and database

```sql
CREATE USER appuser WITH PASSWORD 'StrongPasswordHere';
CREATE DATABASE appdb OWNER appuser;
```

### Test login

```powershell
psql -h localhost -U appuser -d appdb
```

### Restart PostgreSQL

```powershell
Restart-Service postgresql-x64-16
```

### Back up database

```powershell
pg_dump -h localhost -U appuser -d appdb -f C:\Backups\appdb_backup.sql
```

### Restore database

```powershell
psql -h localhost -U appuser -d appdb -f C:\Backups\appdb_backup.sql
```

---

## 33. Quick Reference: New Database and New User

```bash
sudo -u postgres psql
```

```sql
CREATE USER appuser WITH PASSWORD 'StrongPasswordHere';
CREATE DATABASE appdb OWNER appuser;
\q
```

```bash
psql -h localhost -U appuser -d appdb
```
