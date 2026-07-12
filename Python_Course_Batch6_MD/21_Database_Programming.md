# 21. Database Programming

![Database Programming](21_database_programming.png)

## Introduction

Database programming allows Python applications to store, retrieve, update,
and delete data using relational databases such as SQLite, MySQL,
PostgreSQL, Oracle, and SQL Server.

## Syntax

```python
import sqlite3

conn = sqlite3.connect("example.db")
cursor = conn.cursor()
```

## Sample Code

```python
import sqlite3

conn = sqlite3.connect(":memory:")
cursor = conn.cursor()

cursor.execute("CREATE TABLE employee(id INTEGER, name TEXT)")
cursor.execute("INSERT INTO employee VALUES(101,'Alice')")

cursor.execute("SELECT * FROM employee")

for row in cursor.fetchall():
    print(row)

conn.close()

```

## Output

```text
(101, 'Alice')
```

## Purpose

Persist and manage structured data in database systems.

## Benefits

- Improves automation capabilities.
- Supports enterprise application development.
- Enables system integration.
- Widely used in production environments.

## Real-World Use Cases

- ETL pipelines
- REST API integration
- Enterprise applications
- Network automation
- Monitoring systems

## Best Practices

- Handle exceptions properly.
- Close resources after use.
- Validate external input.
- Write modular, reusable code.

## Summary

Understanding **Database Programming** helps you build scalable and reliable Python solutions.
