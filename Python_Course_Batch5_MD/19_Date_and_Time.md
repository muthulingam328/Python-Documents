# 19. Date and Time

![Date and Time](19_date_and_time.png)

## Introduction

The datetime module provides classes for working with dates, times, timestamps, and time intervals.

## Syntax

```python
from datetime import datetime

current = datetime.now()
```

## Sample Code

```python
from datetime import datetime

current = datetime.now()

print(current.strftime("%Y-%m-%d"))

```

## Output

```text
2026-07-12
```

## Purpose

Handle dates, schedules, timestamps, and time calculations.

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

Understanding **Date and Time** helps you write professional Python applications.
