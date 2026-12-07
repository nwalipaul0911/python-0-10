# Week 4: Functions and Decomposition

This week teaches you to split a program into small, named functions. Good decomposition makes code easier to read, test, and reuse.

After this lesson, complete the [Week 4 problem set](./problem_set.ipynb).

## Learning goals

- Define functions with parameters and return values.
- Separate printing from calculation.
- Use default arguments.
- Understand local variables and basic scope.
- Write docstrings.
- Test reusable functions with `assert`.
- Combine helpers into a small program.

## 1. Parameters and return values

A parameter names an input inside a function:

```python
def add(left, right):
    return left + right

result = add(4, 7)
print(result)
```

A function can return one value or multiple values in a tuple:

```python
def divide_parts(total, count):
    quotient = total // count
    remainder = total % count
    return quotient, remainder
```

Prefer `return` for reusable results. Use `print()` for output the user should see.

## 2. Default arguments

A default argument makes a parameter optional:

```python
def greet(name, punctuation="!"):
    return f"Hello, {name}{punctuation}"

print(greet("Mina"))
print(greet("Mina", "."))
```

Parameters with defaults usually come after parameters without defaults.

## 3. Scope

Variables assigned inside a function are local unless they are declared otherwise:

```python
def double(number):
    answer = number * 2
    return answer

# answer is not available here.
```

Local variables prevent one helper's working state from unexpectedly changing another helper's state.

## 4. Docstrings

A docstring describes what a function does:

```python
def square(number):
    """Return number multiplied by itself."""
    return number * number
```

Describe inputs and the result if that helps readers understand the function.

## 5. Decomposition

A large task is easier to solve by identifying small operations:

```python
def celsius_to_fahrenheit(celsius):
    return celsius * 9 / 5 + 32

def format_temperature(celsius):
    fahrenheit = celsius_to_fahrenheit(celsius)
    return f"{celsius:.1f} C = {fahrenheit:.1f} F"
```

Each function should have a clear responsibility.

## 6. Input validation

A helper can make invalid input behavior explicit:

```python
def positive_integer(value):
    return isinstance(value, int) and value >= 0
```

For command-line input, validation often happens before a calculation helper is called.

## 7. Testing with assert

`assert` checks that an expected result is true:

```python
def clamp(value, minimum, maximum):
    if value < minimum:
        return minimum
    if value > maximum:
        return maximum
    return value

assert clamp(3, 5, 10) == 5
assert clamp(12, 5, 10) == 10
assert clamp(7, 5, 10) == 7
```

An `AssertionError` means the result differed from the stated expectation.

## Problem-solving routine

1. List the operations the program needs.
2. Give one responsibility to each function.
3. Decide which functions return values and which print messages.
4. Test helpers with normal and edge-case values.
5. Connect the helpers into a small main flow.

## Ready for the problem set?

Open the [Week 4 problem set](./problem_set.ipynb).
