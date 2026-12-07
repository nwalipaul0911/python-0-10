# Week 8: Object-Oriented Programming

This week introduces classes and objects for representing related state and behavior.

After this lesson, complete the [Week 8 problem set](./problem_set.ipynb).

## Learning goals

- Distinguish a class, an object, and an instance attribute.
- Define `__init__` and instance methods.
- Use `self` to access an object's state.
- Add methods that enforce invariants.
- Decide when a class is more useful than functions or dictionaries.
- Test object behavior.

## 1. Classes and objects

A class defines a kind of object. An object is an instance created from a class:

```python
class Pet:
    def __init__(self, name):
        self.name = name

pet = Pet("Milo")
print(pet.name)
```

The `Pet` class is the definition. `pet` is one instance.

## 2. Instance attributes

Instance attributes belong to a particular object:

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height
```

## 3. Instance methods

A method is a function attached to an object:

```python
class Rectangle:
    def __init__(self, width, height):
        self.width = width
        self.height = height

    def area(self):
        return self.width * self.height

    def describe(self):
        return f"{self.width} x {self.height}"
```

`self` refers to the object receiving the method call:

```python
shape = Rectangle(4, 3)
print(shape.area())
```

## 4. Updating state

Methods can change instance attributes:

```python
class Counter:
    def __init__(self):
        self.value = 0

    def increment(self):
        self.value += 1

counter = Counter()
counter.increment()
print(counter.value)
```

## 5. Invariants

An invariant is a rule that object methods should preserve:

```python
class BankAccount:
    def __init__(self, owner, balance=0):
        self.owner = owner
        self.balance = balance

    def deposit(self, amount):
        if amount > 0:
            self.balance += amount

    def withdraw(self, amount):
        if 0 < amount <= self.balance:
            self.balance -= amount
```

Public methods should reject invalid operations or clearly report them.

## 6. When to use a class

Use a class when:

- Several pieces of data belong to the same concept.
- The concept has meaningful operations.
- Methods need to keep state consistent.

A few independent functions and values may not need a class. A dictionary may be enough for one simple record.

## 7. Testing objects

Create an object and test its methods directly:

```python
account = BankAccount("Ari", 100)
account.deposit(25)
account.withdraw(10)
assert account.balance == 115
```

Test normal behavior and invalid operations.

## Ready for the problem set?

Open the [Week 8 problem set](./problem_set.ipynb).
