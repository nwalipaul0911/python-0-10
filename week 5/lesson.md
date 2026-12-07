# Week 5: Problem-Solving Patterns

This week applies collections and loops to common problem-solving patterns: searching, counting, grouping, finding extremes, sorting, and comparing approaches.

After this lesson, complete the [Week 5 problem set](./problem_set.ipynb).

## Learning goals

- Implement linear search.
- Count and group values.
- Find minimum and maximum values.
- Sort lists with `sorted` and the `key` argument.
- Find repeated values.
- Explain a clear approach before optimizing.

## 1. Linear search

A linear search checks items from beginning to end:

```python
def find_index(values, target):
    for index, value in enumerate(values):
        if value == target:
            return index
    return -1
```

The function returns immediately when it finds a match. `-1` is a conventional not-found value for this exercise.

## 2. Counting and grouping

A dictionary can collect items by key:

```python
counts = {}
for item in ["cat", "dog", "cat"]:
    counts[item] = counts.get(item, 0) + 1
print(counts)
```

Grouping uses the same pattern but stores lists:

```python
groups = {}
for grade in ["A", "B", "A"]:
    groups.setdefault(grade, []).append(grade)
```

## 3. Minimum and maximum

Start with a known list item or track the first candidate:

```python
scores = [72, 91, 84]
print(min(scores))
print(max(scores))
```

For custom cases, compare values in a loop or use `key` with the built-in functions.

## 4. Sorting

`sorted()` returns a new sorted list:

```python
values = [3, 1, 4]
print(sorted(values))
print(sorted(values, reverse=True))
```

Use `key` to sort by a selected value:

```python
students = [("Mina", 91), ("Ari", 84)]
print(sorted(students, key=lambda item: item[1], reverse=True))
```

A lambda is a small unnamed function used for a short sorting rule.

## 5. Finding repeated values

Repeated values can be found with a set of seen items:

```python
seen = set()
repeated = set()
for value in [2, 3, 2, 4]:
    if value in seen:
        repeated.add(value)
    seen.add(value)
print(repeated)
```

## 6. Cumulative totals

A cumulative result stores the running total at each position:

```python
distances = [5, 2, 7]
totals = []
running = 0
for distance in distances:
    running += distance
    totals.append(running)
print(totals)  # [5, 7, 14]
```

This is also called a running or prefix sum.

## 7. Clear approach before optimization

For beginner problems:

1. Describe a correct approach in words.
2. Use a straightforward loop or dictionary.
3. Test small cases.
4. Measure or reason about extra passes only if needed.

Simple and correct code is often better than a difficult optimization.

## Ready for the problem set?

Open the [Week 5 problem set](./problem_set.ipynb).
