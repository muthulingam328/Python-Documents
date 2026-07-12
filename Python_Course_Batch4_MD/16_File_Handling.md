# 16. File Handling

![File Handling](16_file_handling.png)

## Introduction

File handling enables Python programs to read from and write to files such as text, CSV, and JSON.

## Syntax

```python
with open('file.txt', 'r') as file:
    data = file.read()
```

## Sample Code

```python
with open("sample.txt", "w") as file:
    file.write("Hello Python")

with open("sample.txt", "r") as file:
    print(file.read())

```

## Output

```text
Hello Python
```

## Purpose

Store and retrieve persistent data from files.

## Benefits

- Improves code quality and maintainability.
- Encourages reusable programming practices.
- Widely used in real-world Python applications.
- Essential for automation, scripting, and data engineering.

## Real-World Use Cases

- ETL pipelines
- Automation scripts
- API development
- Data processing
- Enterprise applications

## Best Practices

- Write readable code.
- Use meaningful names.
- Handle errors appropriately.
- Follow PEP 8 coding standards.

## Summary

Mastering **File Handling** helps you build scalable and maintainable Python applications.
