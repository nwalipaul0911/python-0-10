# Week 3: Control Flow and Iteration

This week goes deeper into loops. You will use `for` and `while` loops, `range`, nested loops, accumulators, and loop control statements.

After this lesson, complete the [Week 3 problem set](./problem_set.ipynb).

## Learning goals

- Choose between `for` and `while` loops.
- Use `range` with one, two, or three arguments.
- Use accumulators to build totals and counts.
- Use nested loops for combinations and grids.
- Use `break` and `continue` with clear conditions.
- Process repeated input safely.

## 1. For loops and range

A `for` loop repeats for each item in a sequence:

```python
for letter in "Python":
    print(letter)
```

Use `range()` when you want to repeat a known number of times:

```python
for number in range(5):
    print(number)  # 0 through 4

for number in range(2, 7):
    print(number)  # 2 through 6

for number in range(10, 0, -2):
    print(number)  # 10, 8, 6, 4, 2
```

The final value in a range is excluded.

## 2. While loops

A `while` loop repeats while a condition remains true:

```python
attempt = 1
while attempt <= 3:
    print("Attempt", attempt)
    attempt += 1
```

Avoid an infinite loop. The condition must eventually become false.

Choose `for` when the number of items or repetitions is known. Choose `while` when repetition depends on a condition or future input.

## 3. Accumulators

An accumulator keeps a running result:

```python
total = 0
for number in range(1, 6):
    total += number
print(total)  # 15
```

Common accumulator patterns include counts, sums, minimum values, maximum values, and collected lists.

## 4. Break and continue

`break` stops the loop entirely:

```python
for number in range(10):
    if number == 4:
        break
    print(number)
```

`continue` skips the rest of the current iteration:

```python
for number in range(6):
    if number % 2 == 0:
        continue
    print(number)
```

Keep loop control conditions simple and clear.

## 5. Nested loops

A nested loop runs one loop for every iteration of an outer loop:

```python
for row in range(3):
    for column in range(4):
        print(row, column)
```

This pattern is useful for grids, tables, combinations, and repeated patterns.

## 6. Finding a minimum or maximum

Start from a known first value or from `None`, then compare each item:

```python
values = [8, 3, 12, 5]
minimum = values[0]
for value in values:
    if value < minimum:
        minimum = value
print(minimum)
```

In more general code, handle the empty-list case before choosing a first value.

## 7. Repeated input

A loop can continue until the user gives a valid or requested value:

```python
answer = ""
while answer.lower() != "quit":
    answer = input("Type a word or 'quit': ")
    if answer != "quit":
        print(answer)
```

For practice notebooks, test loops with a loop variable instead of interactive input unless a prompt is required.

## Problem-solving routine

1. Decide whether the loop needs known values or a condition.
2. Initialize accumulators before the loop.
3. Identify the condition that changes or ends the loop.
4. Update loop variables on every relevant iteration.
5. Test with zero repetitions and a single repetition.

## Ready for the problem set?

Open the [Week 3 problem set](./problem_set.ipynb) and write each solution in a starter cell.
