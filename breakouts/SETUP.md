# PostgreSQL Installation & Setup Guide

Complete step-by-step guide to install PostgreSQL, create a database, and start making SQL queries.

---

## 📦 Step 1: Install PostgreSQL

### Option A: Using Homebrew (Recommended for macOS)

```bash
brew install postgresql@16
```

Wait for the installation to complete. This will install PostgreSQL 16.

### Option B: Download Official Installer

Visit https://www.postgresql.org/download/ and download the installer for your OS.

---

## 🔧 Step 2: Add PostgreSQL to PATH

After installing with Homebrew, add PostgreSQL commands to your PATH:

```bash
echo 'export PATH="/opt/homebrew/opt/postgresql@16/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Verify `psql` is now available:

```bash
which psql
```

You should see: `/opt/homebrew/opt/postgresql@16/bin/psql`

**Note:** If you're using bash instead of zsh, replace `~/.zshrc` with `~/.bash_profile`

---

## 🚀 Step 3: Start PostgreSQL

### Start PostgreSQL as a background service:

```bash
brew services start postgresql@16
```

You should see: `Successfully started postgresql@16`

### Verify PostgreSQL is running:

```bash
ps aux | grep postgres | grep -v grep
```

You should see several `postgres` processes running.

### Check if PostgreSQL is listening on port 5432:

```bash
lsof -i :5432
```

You should see `postgres` listening on localhost:5432.

---

## 🔧 Step 4: Initial Setup

### Connect to PostgreSQL for the first time:

```bash
psql postgres
```

You should see a prompt like: `postgres=#`

This means you're connected to the default `postgres` database!

---

## 🗄️ Step 5: Create Your Database

While connected to `psql`, create a new database:

```sql
CREATE DATABASE students_db;
```

You should see: `CREATE DATABASE`

### List all databases to verify:

```sql
\l
```

You should see `students_db` in the list!

### Connect to your new database:

```sql
\c students_db
```

You should see: `You are now connected to database "students_db"`

---

## 📊 Step 6: Create Your First Table

Now let's create the `students` table for our API:

```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    grade VARCHAR(10),
    age INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

You should see: `CREATE TABLE`

### Verify the table was created:

```sql
\dt
```

You should see the `students` table listed.

### View the table structure:

```sql
\d students
```

This shows all columns, types, and constraints!

---

## ✏️ Step 7: Insert Some Test Data

Let's add some students manually:

```sql
INSERT INTO students (name, email, grade, age)
VALUES ('Alice Johnson', 'alice@example.com', 'A', 20);
```

```sql
INSERT INTO students (name, email, grade, age)
VALUES ('Bob Smith', 'bob@example.com', 'B+', 22);
```

```sql
INSERT INTO students (name, email, grade, age)
VALUES ('Carol Davis', 'carol@example.com', 'A-', 21);
```

Each should return: `INSERT 0 1`

---

## 🔍 Step 8: Query Your Data

### Select all students:

```sql
SELECT * FROM students;
```

You should see all three students with their IDs and timestamps!

### Select specific columns:

```sql
SELECT name, email, grade FROM students;
```

### Filter with WHERE clause:

```sql
SELECT * FROM students WHERE grade = 'A';
```

### Order results:

```sql
SELECT * FROM students ORDER BY name;
```

### Count students:

```sql
SELECT COUNT(*) FROM students;
```

---

## 🔄 Step 9: Update Data

### Update a student's grade:

```sql
UPDATE students SET grade = 'A+' WHERE email = 'alice@example.com';
```

Should return: `UPDATE 1`

### Verify the update:

```sql
SELECT * FROM students WHERE email = 'alice@example.com';
```

---

## 🗑️ Step 10: Delete Data

### Delete a specific student:

```sql
DELETE FROM students WHERE email = 'bob@example.com';
```

Should return: `DELETE 1`

### Verify the deletion:

```sql
SELECT * FROM students;
```

Bob should be gone!

---

## 📝 Essential psql Commands

| Command            | Description                         |
| ------------------ | ----------------------------------- |
| `\l`               | List all databases                  |
| `\c database_name` | Connect to a database               |
| `\dt`              | List all tables in current database |
| `\d table_name`    | Describe table structure            |
| `\du`              | List all users/roles                |
| `\q`               | Quit psql                           |
| `\?`               | Show all psql commands              |
| `\h SQL_COMMAND`   | Get help on SQL command             |

---

## 🛑 Step 11: Stop PostgreSQL (when needed)

### Stop the PostgreSQL service:

```bash
brew services stop postgresql@16
```

### Start it again:

```bash
brew services start postgresql@16
```

### Restart PostgreSQL:

```bash
brew services restart postgresql@16
```
