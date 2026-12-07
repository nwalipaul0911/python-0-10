# Week 9: Structured Data and APIs

This week introduces JSON, CSV data shapes, HTTP requests with the standard library, and handling unavailable or unexpected responses.

After this lesson, complete the [Week 9 problem set](./problem_set.ipynb).

## Learning goals

- Read and write JSON.
- Understand JSON objects and arrays.
- Work with nested structured data.
- Read and summarize CSV records.
- Make a basic HTTP request.
- Handle network and response errors.
- Extract selected fields for display.

## 1. JSON values

JSON uses objects, arrays, strings, numbers, booleans, and `null`:

```json
{
  "name": "Mina",
  "active": true,
  "scores": [8, 10, 9]
}
```

Python maps JSON objects to dictionaries and JSON arrays to lists.

## 2. Reading JSON files

```python
import json

with open("settings.json", "r", encoding="utf-8") as file:
    settings = json.load(file)

print(settings["name"])
```

`json.load()` reads JSON from a file object. `json.loads()` reads JSON from a string.

## 3. Writing JSON files

```python
settings = {"name": "Mina", "active": True, "scores": [8, 10]}

with open("settings.json", "w", encoding="utf-8") as file:
    json.dump(settings, file, indent=2)
```

## 4. JSON strings

```python
text = '{"name": "Ari", "level": 2}'
data = json.loads(text)
print(data["level"])
```

Invalid JSON raises `json.JSONDecodeError`.

## 5. CSV records

CSV rows are often converted to dictionaries:

```python
import csv

with open("students.csv", "r", encoding="utf-8", newline="") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row["name"], row["score"])
```

Column names and values can be missing or unexpected, so validate them before use.

## 6. HTTP requests

Python's standard library can make a basic request:

```python
from urllib.request import urlopen
from urllib.error import URLError

try:
    with urlopen("https://example.com", timeout=5) as response:
        text = response.read().decode("utf-8")
except URLError:
    print("The request could not be completed.")
```

Network access should be optional or skipped when unavailable in a classroom environment.

For JSON APIs, use `urlopen` and `json.load(response)`:

```python
with urlopen("https://example.com/api", timeout=5) as response:
    data = json.load(response)
```

## 7. Status and shape checks

Check response status when the library exposes it:

```python
if response.status != 200:
    print("Unexpected response")
```

Then verify that required keys and types exist before accessing nested values:

```python
if isinstance(data, dict) and "name" in data:
    print(data["name"])
else:
    print("Unexpected data shape")
```

## 8. Safe API practice

- Use public, approved endpoints.
- Read an API's documentation and terms.
- Do not include credentials in student example code.
- Keep requests infrequent and set a timeout.
- Cache or save sample data for offline practice.

## Ready for the problem set?

Open the [Week 9 problem set](./problem_set.ipynb).
