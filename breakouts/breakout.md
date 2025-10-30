# Breakout Exercise: Task Management API

## 🎯 Goal

Build a simple FastAPI application that manages tasks in a PostgreSQL database. You'll implement POST, GET, and DELETE operations.

---

## 📋 Database Setup

First, create a new database and table for this exercise.

### 1. Create the Database

```sql
CREATE DATABASE tasks_db;
```

### 2. Connect to the Database

```sql
\c tasks_db
```

### 3. Create the Tasks Table

```sql
CREATE TABLE tasks (
    id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    description TEXT,
    status VARCHAR(20) DEFAULT 'pending',
    priority INTEGER DEFAULT 1,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 4. Add Some Test Data

```sql
INSERT INTO tasks (title, description, status, priority)
VALUES
    ('Learn PostgreSQL', 'Complete the database tutorial', 'pending', 2),
    ('Build API', 'Create a FastAPI application', 'in_progress', 1),
    ('Write tests', 'Add unit tests for endpoints', 'pending', 3);
```

---

## 🛠️ Your Task

Create a FastAPI application with the following structure:

```
breakouts/
  ├── task_api.py          (your main FastAPI application)
  ├── task_models.py       (Pydantic models)
  └── task_database.py     (database connection)
```

---

## 📝 Requirements

### Pydantic Models

Create two models in `task_models.py`:

1. **TaskCreate** - For creating new tasks

   - Required: `title` (string)
   - Optional: `description` (string), `status` (string), `priority` (integer)

2. **TaskResponse** - For returning task data
   - Should match the database table structure
   - Includes: `id`, `title`, `description`, `status`, `priority`, `created_at`

### Database Connection

In `task_database.py`, create a function that:

- Connects to the `tasks_db` database
- Returns a connection with RealDictCursor
- Handles connection errors

### API Endpoints

Implement these endpoints in `task_api.py`:

#### 1. Root Endpoint

- **GET /**
- Returns API information and available endpoints

#### 2. Create Task

- **POST /tasks**
- Accepts a TaskCreate model
- Inserts into database
- Returns the created task with status code 201

#### 3. Get All Tasks

- **GET /tasks**
- Returns a list of all tasks
- Orders by id

#### 4. Get Task by ID

- **GET /tasks/{task_id}**
- Returns a single task
- Returns 404 if not found

#### 5. Delete Task

- **DELETE /tasks/{task_id}**
- Removes a task from database
- Returns 204 on success
- Returns 404 if not found

---

## 💡 Hints

- Use `psycopg2` with `RealDictCursor` for database operations
- Remember to commit transactions after INSERT and DELETE
- Always close database connections in a `finally` block
- Use try/except to handle database errors
- SQL queries should use `%s` placeholders to prevent SQL injection
- The `RETURNING *` clause in SQL gives you back the inserted/deleted row

---

## 🧪 Testing Your API

Start your API:

```bash
uvicorn task_api:app --reload
```

### Test Commands

Create a task:

```bash
curl -X POST http://127.0.0.1:8000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"New Task","description":"Do something","priority":2}'
```

Get all tasks:

```bash
curl http://127.0.0.1:8000/tasks
```

Get one task:

```bash
curl http://127.0.0.1:8000/tasks/1
```

Delete a task:

```bash
curl -X DELETE http://127.0.0.1:8000/tasks/4
```

---

## ✅ Validation

Your API should:

- [ ] Connect to the tasks_db database
- [ ] Return proper HTTP status codes (200, 201, 204, 404, 500)
- [ ] Handle database errors gracefully
- [ ] Close database connections properly
- [ ] Return data in the correct format (matching Pydantic models)
- [ ] Validate required fields (title is required)
- [ ] Support optional fields (description, status, priority)

---

## 🚀 Bonus Challenges

If you finish early, try adding:

1. **Filter by status**

   - GET /tasks?status=pending
   - Return only tasks with matching status

2. **Update endpoint**

   - PUT /tasks/{task_id}
   - Allow updating title, description, status, or priority

3. **Error handling**
   - Return helpful error messages
   - Handle edge cases (invalid priority values, empty title, etc.)

---

## 📚 Resources

- Refer to the example in `/example/` for guidance
- Use the interactive docs at http://127.0.0.1:8000/docs
- PostgreSQL documentation: https://www.postgresql.org/docs/
- FastAPI documentation: https://fastapi.tiangolo.com/

---

## 🎓 Learning Objectives

By completing this exercise, you will:

- Understand how to structure a FastAPI application
- Practice writing SQL queries with Python
- Learn proper database connection management
- Implement CRUD operations
- Handle HTTP status codes appropriately
- Work with Pydantic for data validation

Good luck! 🚀
