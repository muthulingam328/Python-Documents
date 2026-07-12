# 17. Object Oriented Programming

![Object Oriented Programming](17_object_oriented_programming.png)

## Introduction

Object-Oriented Programming (OOP) organizes code into classes and objects. It improves code reusability, scalability, and maintainability through encapsulation, inheritance, polymorphism, and abstraction.

## Syntax

```python
class ClassName:
    def __init__(self, value):
        self.value = value
```

## Sample Code

```python
class Employee:
    def __init__(self, name, emp_id):
        self.name = name
        self.emp_id = emp_id

    def display(self):
        print(f"ID: {self.emp_id}, Name: {self.name}")

emp = Employee("Alice", 101)
emp.display()

```

## Output

```text
ID: 101, Name: Alice
```

## Purpose

Model real-world entities and build reusable applications.

## Benefits

- Encourages clean and maintainable code.
- Reduces development time.
- Improves productivity.
- Used extensively in enterprise Python projects.

## Real-World Use Cases

- Enterprise applications
- Data engineering
- Automation
- Reporting
- Backend services

## Best Practices

- Keep code modular.
- Reuse existing libraries.
- Follow PEP 8.
- Write clear documentation.

## Summary

Understanding **Object Oriented Programming** helps you write professional Python applications.
