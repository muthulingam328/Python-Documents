# 12. Dictionaries

![Dictionaries](12_dictionaries.png)

## Introduction

A dictionary stores data as key-value pairs for fast lookup.

## Syntax

```python
my_dict = {
    "key": "value"
}

my_dict["key"]
```

## Sample Code

```python
employee = {
    "id":101,
    "name":"Alice"
}

print(employee["name"])
employee["city"]="Bangalore"
print(employee)

```

## Output

```text
Alice
{'id': 101, 'name': 'Alice', 'city': 'Bangalore'}
```

## Purpose

Store structured data using keys.

## Benefits

- Easy to organize data.
- Improves code readability.
- Widely used in Python applications.
- Supports automation and data processing.

## Real-World Use Cases

- Data Engineering
- Automation
- API development
- Configuration management
- Test data storage

## Best Practices

- Choose the right collection type.
- Use descriptive variable names.
- Avoid unnecessary duplication.
- Keep data structures simple.

## Summary

Understanding **Dictionaries** helps you write efficient and maintainable Python programs.
