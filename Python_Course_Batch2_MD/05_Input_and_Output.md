# 05. Input and Output

![Input and Output](05_input_and_output.png)

## Introduction

Python provides the built-in **input()** function to receive data from the user
and the **print()** function to display information on the console.

## Syntax

```python
input(prompt)
print(object1, object2, sep=' ', end='\n')
```

## Sample Code

```python
name = input("Enter your name: ")
age = int(input("Enter your age: "))

print("Name:", name)
print("Age :", age)

```

## Output

```text
Enter your name: Alice
Enter your age: 25
Name: Alice
Age : 25
```

## Purpose

Accept user input and display results.

## Benefits

- Easy to understand and maintain.
- Used in almost every Python application.
- Supports automation and data processing.
- Improves code readability and productivity.

## Real-World Use Cases

- Automation scripts
- ETL and Data Engineering
- API development
- Test automation
- Network automation

## Best Practices

- Validate user input where applicable.
- Write readable, properly indented code.
- Use meaningful variable names.
- Keep logic simple and modular.

## Summary

Mastering **Input and Output** provides a strong foundation for writing reliable Python programs.
