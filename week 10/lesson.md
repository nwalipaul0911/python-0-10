# Week 10: Capstone and Review

This final week combines the skills from Weeks 0–9 into a small, complete program.

After this lesson, complete the [Week 10 capstone](./problem_set.ipynb).

## Learning goals

- Plan a program from a written requirement.
- Break requirements into functions or modules.
- Choose suitable data structures.
- Test normal and edge cases.
- Document how to run the project.
- Explain and demonstrate the result.

## 1. Start with requirements

Write the requirement in plain language. Divide it into inputs, outputs, and rules:

```text
A study tracker should store a subject and a number of minutes.
It should add entries, list entries, and calculate the total minutes.
```

## 2. Model the data

Choose a collection based on how the data will be used:

- List for an ordered set of records.
- Dictionary for a named record or fast key lookup.
- Set for unique values.
- Class for related state and behavior, if justified.

## 3. Plan functions

Give each function a clear responsibility:

```python
def add_minutes(entries, subject, minutes):
    """Add a study entry to the list."""
    entries.append({"subject": subject, "minutes": minutes})

def total_minutes(entries):
    return sum(entry["minutes"] for entry in entries)
```

## 4. Start small

Build and test one feature before adding another:

1. Represent a sample entry.
2. Calculate a result.
3. Add a small menu or command flow.
4. Add validation.
5. Add file persistence only if it helps the project.

## 5. Test normal and edge cases

Use `assert` or small test functions:

```python
assert total_minutes([]) == 0
assert total_minutes([{"subject": "Math", "minutes": 30}]) == 30
```

Useful edge cases include empty input, one item, repeated values, invalid values, and missing files.

## 6. Document usage

A short README or usage section should contain:

- What the program does.
- How to run it.
- Example input and output.
- Any required package or file.

## 7. Capstone approaches

Choose one project or propose an equivalent one:

- **Quiz game:** questions, answers, score, and replay.
- **Reading tracker:** book titles, pages, subjects, and totals.
- **Study planner:** subjects, sessions, durations, and summaries.
- **Inventory tool:** item names, quantities, add/remove operations, and low-stock reports.

## Presentation checklist

- The program runs from clear instructions.
- The code is organized into readable functions or modules.
- Normal and edge cases are tested.
- Example input and output are documented.
- The project demonstrates at least two meaningful course skills.

## Ready for the capstone?

Open the [Week 10 capstone](./problem_set.ipynb), choose a project, and plan before writing code.
