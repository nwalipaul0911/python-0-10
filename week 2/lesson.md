# Week 2: Strings and Text

This week focuses on working with text. Python strings are sequences of characters, so they support indexing, slicing, and iteration just like many other ordered sequences.

After this lesson, complete the [Week 2 problem set](./problem_set.ipynb).

## Learning goals

- Create strings and access characters by index.
- Slice strings to select a portion of text.
- Combine, repeat, and compare strings.
- Use common string methods such as `lower`, `strip`, `split`, `join`, and `replace`.
- Format values with f-strings.
- Write small text-validation and text-analysis tasks.

## 1. Strings are sequences

A string is a sequence of characters. Use `len()` to count characters:

```python
word = "Python"
print(len(word))  # 6
```

Indexes start at `0`. Negative indexes count from the end:

```python
print(word[0])   # P
print(word[2])   # t
print(word[-1])  # The last item in the iterable. "n"
print(word[-2])  # Second to the last item in the iterable. "o"
```

Strings cannot be changed in place:

```python
word = "Python"
# word[0] = "J"  # This would raise a TypeError.

# Solution
word = "J" + word[1:]
print(word)  # Jython
```

Loop over each character in a string:

```python
for character in "cat":
    print(character)
```

## 2. Slicing strings

A slice has the form `text[start:stop]`. The start is included and the stop is excluded:

```python
language = "Python"
print(language[0:3])  # Pyt
print(language[2:])   # thon
print(language[:4])    # Pyth
print(language[-3:])   # hon
```

The third slice component is a step:

```python
text = "abcdef"
print(text[::2])   # ace
print(text[::-1])  # fedcba
```

Reversing a string with `text[::-1]` is useful in palindrome checks.

## 3. Combining and comparing text

Use `+` to join strings and `*` to repeat them:

```python
first_name = "Ada"
last_name = "Lovelace"
full_name = first_name + " " + last_name
print(full_name)
print("-" * 10)
```

Use `==` to compare exact text:

```python
print("Python" == "python")  # False
```

Use `in` to test whether one string occurs in another:

```python
print("py" in "Python".lower())  # True
```

## 4. Useful string methods

Methods are actions called on a string with a dot.

### `lower()` and `upper()`

```python
print("Python".lower())  # python
print("Python".upper())  # PYTHON
```

### `strip()`

`strip()` removes leading and trailing whitespace:

```python
name = "  Ada Lovelace  "
print(name.strip())  # Ada Lovelace
```

Use `strip()` before validation or saving text entered by a person.

### `split()`

`split()` divides a string into a list:

```python
sentence = "Learn Python step by step"
words = sentence.split()
print(words)
print(len(words))  # 5
```

Pass a separator to split on a specific character:

```python
csv_line = "Ari,12,math"
fields = csv_line.split(",")
print(fields)  # ["Ari", "12", "math"]
```

### `join()`

`join()` combines a collection of text pieces:

```python
words = ["Learn", "Python", "step", "by", "step"]
sentence = " ".join(words)
print(sentence)
```

The separator comes before `.join()` and can be any string:

```python
print("-".join(["2026", "12", "07"]))  # 2026-12-07
```

### `replace()`

`replace()` creates a new string with occurrences replaced:

```python
phone = "555.0101"
print(phone.replace(".", "-"))  # 555-0101
```

## 5. F-strings

An f-string inserts variable values into text:

```python
name = "Mina"
points = 42
message = f"{name} earned {points} points"
print(message)
```

Inside braces, Python expressions are allowed:

```python
price = 12
quantity = 3
print(f"Total: ${price * quantity:.2f}")
```

Use `.2f` to format a float with two digits after the decimal point.

## 6. Simple text validation

Validation checks whether text meets a rule:

```python
text = input("Enter a code: ").strip()

if text == "":
    print("Code cannot be empty")
elif not text.isdigit():
    print("Code must contain only digits")
else:
    print("Valid code")
```

Useful built-in checks include:

| Method | Purpose |
|---|---|
| `text.isdigit()` | All characters are digits |
| `text.isalpha()` | All characters are letters |
| `text.isalnum()` | All characters are letters or digits |
| `text.isspace()` | All characters are whitespace |

These checks do not remove whitespace themselves, so combine them with `strip()` when appropriate.

## 7. A normalization example

This example removes extra whitespace, lowercases a name, and removes a space from a normalized form:

```python
name = "  Ada Lovelace  "
normalized = name.strip().lower()
compact = normalized.replace(" ", "")

print(normalized)  # ada lovelace
print(compact)     # adalovelace
```

String methods return new strings. They do not change the original string.

## 8. Word and character analysis

Split text into words to count them:

```python
sentence = "  Python makes text fun  "
clean_sentence = sentence.strip()
words = clean_sentence.split()
print(len(words))  # 4
```

Count a character by iterating or using `count()`:

```python
text = "banana"
print(text.count("a"))  # 3
```

Be clear about whether punctuation and whitespace count. A small example can show the rule:

```python
text = "Hi, Maya!"
print(len(text))  # 9 including punctuation and space
```

## 9. Palindrome idea

A **palindrome** reads the same forward and backward. A complete solution should decide normalization rules first:

```python
text = " RaceCar "
normalized = text.strip().lower()
print(normalized == normalized[::-1])  # True
```

If punctuation or spaces should be ignored, remove or replace them before comparing.

## Problem-solving routine

Before writing a text task:

1. Decide whether whitespace should be removed.
2. Decide whether case should be ignored.
3. Decide whether punctuation should count or be removed.
4. Try the operation on a tiny example.
5. Check a second example with an edge case.
6. Print intermediate values if the final result is unexpected.

## Ready for the problem set?

Open the [Week 2 problem set](./problem_set.ipynb). The notebook is intentionally a set of student exercises: complete the starter code and run the example calls to check your work.
