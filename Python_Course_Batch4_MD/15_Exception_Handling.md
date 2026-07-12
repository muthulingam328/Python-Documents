# 15. Exception Handling

![Exception Handling](15_exception_handling.png)

## Introduction

Exception handling prevents programs from crashing by handling runtime errors gracefully.

## Syntax

```python
try:
    # risky code
except ExceptionType:
    # handle error
finally:
    # cleanup
```

## Sample Code

```python
try:
    num = 10 / 0
except ZeroDivisionError:
    print("Cannot divide by zero")
finally:
    print("Program completed")

```

## Output

```text
Cannot divide by zero
Program completed
```

## Purpose

Handle runtime errors safely and improve application reliability.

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

Mastering **Exception Handling** helps you build scalable and maintainable Python applications.
