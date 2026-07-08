# Python OOP — Lecture 3: Regular vs. Class vs. Static Methods
> Builds directly on Lecture 2 (class variables, `self` vs. `ClassName` lookup).

---

## Topic 12: Why Class Methods Exist

**Recap:** a **regular (instance) method** always receives the instance as
its first argument, conventionally named `self`:

```python
def apply_raise(self):
    self.pay = int(self.pay * self.raise_amount)
```

This works great when the method's job is to read/change **instance data**
(`self.pay`) or read a class variable through the instance
(`self.raise_amount`).

**The gap:** what if a method's job is to change a **class variable itself**
— something that should affect every instance, not just one? Or what if a
method's job is to **create a new instance**, given data that doesn't come
in the normal constructor shape?

A regular method is the wrong tool for both of these, because:
- Regular methods are only reachable *through an instance*
  (`emp1.some_method()`) — but sometimes you want to act on the **class**
  itself, with no particular instance in mind yet.
- `self` gives you the instance, not the class. You *can* reach the class
  via `self.__class__`, but that's indirect and easy to misuse.

**The need:** a method that receives the **class** as its first argument
instead of an instance — so it can act on class-level data directly, or
build and return a brand-new instance.

---

## Topic 13: Creating Class Methods with `@classmethod`

### Syntax

```python
class Employee:
    raise_amount = 1.04

    def __init__(self, first, last, pay):
        self.first = first
        self.last = last
        self.pay = pay

    @classmethod
    def set_raise_amount(cls, amount):
        cls.raise_amount = amount
```

- The decorator `@classmethod` converts the method so that Python
  automatically passes the **class** as the first argument, instead of an
  instance.
- The first parameter is conventionally named `cls` — never `class`,
  because `class` is a reserved Python keyword and using it as a variable
  name is a `SyntaxError`.
- Inside the method, `cls` **is** `Employee` — so `cls.raise_amount = amount`
  is exactly equivalent to writing `Employee.raise_amount = amount`.

### Why this matters: modifying a class variable through a class method

```python
Employee.set_raise_amount(1.05)

print(Employee.raise_amount)   # 1.05
print(emp1.raise_amount)       # 1.05 — falls back to class, same as Lecture 2
print(emp2.raise_amount)       # 1.05
```

This changes the value for **every** instance at once — because the method
operates on the class itself, not on any one object. This is the class-level
equivalent of what a regular method does at the instance level.

### Calling a class method through an instance — it still works, but it's unusual

```python
emp1.set_raise_amount(1.06)

print(Employee.raise_amount)   # 1.06 — still changed at the class level
print(emp2.raise_amount)       # 1.06 — unaffected in the "personal override" sense;
                                #        this is a real class-wide change, not shadowing
```

Even though it's called on an instance (`emp1.set_raise_amount(...)`), Python
still passes the **class** (`Employee`) as `cls` — not `emp1` — because the
`@classmethod` decorator overrides the normal "pass the instance" behavior.
This is technically valid but considered poor style: calling a class method
on the class name directly (`Employee.set_raise_amount(...)`) is clearer,
since it makes obvious that the whole class is being affected, not just
`emp1`.

**Key contrast with Lecture 2:**

| | First argument | Typically changes |
|---|---|---|
| Regular method | `self` (instance) | instance data (or class data if explicitly targeted) |
| Class method | `cls` (class) | class-level data, always |

---

## Topic 14: Class Methods as Alternative Constructors

### The practical problem

Employee data sometimes doesn't arrive shaped the way `__init__` expects.
Say an external system (HR software, CSV export, API) hands you employee
records as single hyphen-separated strings:

```python
emp_str_1 = 'John-Doe-90000'
emp_str_2 = 'Steve-Smith-60000'
emp_str_3 = 'Jane-Doe-90000'
```

You don't control this format. To turn one into an `Employee`, you'd need
to manually parse it every time:

```python
first, last, pay = emp_str_1.split('-')
new_emp_1 = Employee(first, last, pay)
```

If this parsing logic is needed in several places (an import script, a
test file, an admin panel), it gets copy-pasted repeatedly — the same
"single source of truth" problem from Lecture 2, just applied to
*construction* logic instead of a value.

**The need:** one method, living on the class itself, that knows how to
turn this string format into a real `Employee` — so the parsing logic
exists in exactly one place, and users never have to parse anything
themselves.

### Why a regular method can't do this

A regular method needs an instance to already exist before it can be
called (`emp1.some_method()`). Here, there is no instance yet — only a
raw string. We need something that **builds and returns** the instance
itself. A class method can do this, because it operates on the class,
which is exactly what's needed to construct a new object.

### Implementation

```python
class Employee:
    raise_amount = 1.04
    num_of_employees = 0

    def __init__(self, first, last, pay):
        self.first = first
        self.last = last
        self.pay = pay
        Employee.num_of_employees += 1

    def full_name(self):
        return '{} {}'.format(self.first, self.last)

    @classmethod
    def set_raise_amount(cls, amount):
        cls.raise_amount = amount

    @classmethod
    def from_string(cls, emp_str):
        first, last, pay = emp_str.split('-')
        return cls(first, last, pay)
```

Line by line:
- `first, last, pay = emp_str.split('-')` splits `'John-Doe-90000'` into
  three separate pieces.
- `return cls(first, last, pay)` is the key line. `cls` is `Employee` when
  called on the class, so `cls(first, last, pay)` behaves exactly like
  `Employee(first, last, pay)` — it calls `__init__` and produces a new
  instance.
- That new instance is `return`ed, so the caller receives a ready-to-use
  `Employee` object.

### Usage

```python
new_emp_1 = Employee.from_string(emp_str_1)

print(new_emp_1.first)   # John
print(new_emp_1.pay)     # 90000
```

`Employee.from_string(...)` reads like a constructor call, even though
`Employee(...)` is the "real" constructor — this is exactly why the
pattern is called an **alternative constructor**: a second entry point
into object creation, tailored to a specific input shape.

### Why `cls` instead of hardcoding `Employee`

Writing `Employee(first, last, pay)` directly inside `from_string` would
work today — but breaks the moment a subclass is introduced:

```python
class Developer(Employee):
    pass
```

If `from_string` hardcodes `Employee(...)`, then calling
`Developer.from_string(some_str)` would still return a plain `Employee`,
never a `Developer` — the subclass would never actually benefit from its
own constructor. Using `cls(...)` instead means Python automatically uses
**whichever class the method was called on**, so
`Developer.from_string(...)` correctly returns a `Developer`. This is the
same "don't hardcode what should be dynamic" principle from Lecture 2's
`self.raise_amount` vs. hardcoded `1.04` — just applied one level up, at
the class level instead of the instance level.

### Real-world precedent

Python's own standard library uses this pattern. `datetime.fromtimestamp(...)`
is a class method exactly like `from_string`: it takes a raw input (a
timestamp number) and returns a fully constructed `datetime` object. Same
shape, same motivation — the class publishes multiple ways to build one
of itself.

**Key takeaway:** class methods used as alternative constructors let users
create objects from awkward or external data formats *without ever
touching the parsing logic themselves*.

---

## Topic 15: Static Methods

### The practical problem

Some methods are logically related to a class but never touch `self`
(instance data) or `cls` (class data) at all. Example: checking whether a
given date is a workday. This has nothing to do with any specific
employee's `pay` or `first` name — it's a pure utility check — but it
*belongs* conceptually with `Employee` (e.g., relevant for payroll
scheduling).

Writing it as a regular method forces an unused `self` parameter:

```python
def is_workday(self, day):   # self is never used inside the body
    if day.weekday() == 5 or day.weekday() == 6:
        return False
    return True
```

This is a code smell: the signature (`self, day`) misleads readers into
assuming the method depends on instance data, when it doesn't.

### The fix — `@staticmethod`

```python
class Employee:
    # ... rest of the class ...

    @staticmethod
    def is_workday(day):
        if day.weekday() == 5 or day.weekday() == 6:
            return False
        return True
```

- `@staticmethod` means the method receives **no automatic first
  argument** — no `self`, no `cls`. It behaves like a plain, standalone
  function that just happens to be grouped inside the class body because
  it's logically connected to it.
- It cannot access or modify instance attributes or class variables
  directly (it has no `self` or `cls` to do so with).

### Usage

```python
import datetime

my_date = datetime.date(2026, 7, 7)    # a Tuesday
print(Employee.is_workday(my_date))    # True

my_date2 = datetime.date(2026, 7, 4)   # a Saturday
print(Employee.is_workday(my_date2))   # False
```

Called directly on the class, with no instance created at all — none was
ever needed.

### The decision rule

For any method defined inside a class, ask:

| Does it use `self.something`? | Does it use `cls` / build an instance? | Correct choice |
|---|---|---|
| Yes | — | regular instance method |
| No | Yes (reads/sets class variables, or returns `cls(...)`) | `@classmethod` |
| No | No | `@staticmethod` |

This table is the real substance behind Topics 12–15: the decorator you
choose is a signal to any reader (including future-you) about **what data
the method actually depends on**, without needing to read the method body
to find out.

---

## Key Takeaways from Lecture 3

- **Regular methods** take `self` and operate on instance data — the
  default choice when a method reads or writes `self.x`.
- **Class methods** (`@classmethod`) take `cls` and operate on the class
  itself — used to modify class variables uniformly, or to serve as
  **alternative constructors** that build and return a new instance from
  data in a non-standard shape.
- Inside a class method, always call `cls(...)` rather than hardcoding
  the class name, so subclasses correctly get their own type back instead
  of the base class.
- **Static methods** (`@staticmethod`) take neither `self` nor `cls` —
  used for utility logic that is logically grouped with the class but
  never touches instance or class data.
- A class method *can* be called through an instance, and a call still
  passes the class (not the instance) as `cls` — but calling it via the
  class name directly is clearer and preferred style.
- Real-world precedent: `datetime.fromtimestamp()` is a class-method
  alternative constructor, following the exact same pattern as a custom
  `from_string()`.
