# Week 7: Modules and Project Organization

This week introduces reusable modules, standard-library imports, project structure, and a simple command-line application.

After this lesson, complete the [Week 7 problem set](./problem_set.ipynb).

## Learning goals

- Import modules and selected names.
- Use selected standard-library modules.
- Create a reusable `.py` module.
- Organize a small multi-file project.
- Understand virtual environments and package installation at a high level.
- Document how to run a project.

## 1. Importing modules

A module is a Python file or a library containing reusable code:

```python
import math
print(math.sqrt(16))
```

Import selected names when they make code clearer:

```python
from random import randint
print(randint(1, 6))
```

Avoid `from module import *`; it makes names harder to trace.

## 2. Standard library

Python's standard library includes modules for common tasks, such as:

- `random` for random values.
- `datetime` for dates and time.
- `pathlib` for file paths.
- `json` for JSON data.
- `csv` for CSV data.
- `statistics` for common calculations.

## 3. Creating a module

Suppose `text_tools.py` contains:

```python
def initial(name):
    """Return the uppercase first character, ignoring surrounding whitespace."""
    return name.strip()[0].upper()
```

Another file can import it:

```python
from text_tools import initial

print(initial("  mina"))
```

The module and importing script should usually be in the same project directory.

## 4. Entry points

A reusable module can be imported without automatically running a program:

```python
if __name__ == "__main__":
    print("This runs when the file is executed directly")
```

This pattern separates reusable definitions from direct program execution.

## 5. Project organization

A small project might look like:

```text
my_project/
    README.md
    main.py
    quiz_data.py
    quiz_logic.py
```

Use clear names and give each file a single main responsibility.

## 6. Virtual environments

A virtual environment is an isolated Python environment for a project. A typical workflow includes:

```text
python -m venv .venv
source .venv/bin/activate
python -m pip install package-name
```

Activation commands differ by operating system. The exact package setup belongs in project instructions.

## 7. Command-line quiz idea

Separate the questions from the quiz flow:

```python
questions = [("Capital of France", "Paris")]

for prompt, answer in questions:
    response = input(prompt + "? ").strip()
    if response.lower() == answer.lower():
        print("Correct")
    else:
        print("Incorrect")
```

A better organized project places these parts in separate modules and uses clear functions.

## Ready for the problem set?

Open the [Week 7 problem set](./problem_set.ipynb).
