# 22. API Programming

![API Programming](22_api_programming.png)

## Introduction

API programming enables Python applications to communicate with external
services over HTTP using REST APIs.

## Syntax

```python
import requests

response = requests.get(url)
```

## Sample Code

```python
import requests

response = requests.get("https://api.github.com")

print(response.status_code)
print(response.headers["Content-Type"])

```

## Output

```text
200
application/json
```

## Purpose

Integrate Python applications with external systems and web services.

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

Understanding **API Programming** helps you build scalable and reliable Python solutions.
