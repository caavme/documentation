# Basic PostgreSQL Command Guide

This guide explains common PostgreSQL commands for creating databases, creating users, assigning permissions, connecting to databases, and performing basic administration.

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
