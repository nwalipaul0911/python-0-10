# Week 6: Files, Exceptions, and Debugging

This week introduces reading and writing text files, handling common exceptions, and debugging with tracebacks.

After this lesson, complete the [Week 6 problem set](./problem_set.ipynb).

## Learning goals

- Read and write text files.
- Use `with` to close files automatically.
- Use `pathlib.Path` for file paths.
- Recognize common exceptions.
- Handle expected invalid input.
- Inspect a traceback and debug systematically.
- Process a small CSV file with the standard library.

## 1. Paths and text files

`pathlib.Path` represents a file location:

```python
from pathlib import Path

notes_path = Path("notes.txt")
```

Write text with `write_text()`:

```python
notes_path.write_text("First line
Second line
", encoding="utf-8")
```

Read text with `read_text()`:

```python
text = notes_path.read_text(encoding="utf-8")
print(text)
```

## 2. Using with

For file objects, `with` closes the file automatically:

```python
with open("notes.txt", "r", encoding="utf-8") as file:
    for line in file:
        print(line.strip())
```

This style is useful for larger files and explicit control over reading or writing.

## 3. Common exceptions

An exception is an error raised while code runs. Common beginner exceptions include:

- `FileNotFoundError`: a file or directory was not found.
- `ValueError`: a value cannot be converted or does not satisfy a rule.
- `TypeError`: an operation received an inappropriate type.
- `IndexError`: a sequence index is outside its range.

## 4. Handling expected errors

Use `try` and `except` for situations a program can reasonably recover from:

```python
try:
    age = int(input("Age: "))
except ValueError:
    print("Please enter a whole number.")
else:
    print("Age:", age)
```

Catch specific exceptions rather than every possible error. Do not hide unexpected bugs with a broad `except` block.

## 5. Missing files

```python
from pathlib import Path

path = Path("missing.txt")
try:
    text = path.read_text(encoding="utf-8")
except FileNotFoundError:
    print("The file could not be found.")
```

## 6. Reading CSV

CSV means comma-separated values. The `csv` module handles CSV parsing:

```python
import csv

with open("scores.csv", "r", encoding="utf-8", newline="") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row["name"], row["score"])
```

## 7. Debugging

When an error occurs:

1. Read the final exception name and message.
2. Read the traceback from the bottom upward.
3. Check the shown line and nearby values.
4. Use print statements or a debugger to observe an important value.
5. Change one likely cause and rerun.

A traceback is a clue, not a judgment. It shows the call path that led to the error.

## Ready for the problem set?

Open the [Week 6 problem set](./problem_set.ipynb).
