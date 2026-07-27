<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 1
## Python Foundations I

Tue & Thu, 7-9 PM

Note:
First real coding session. Expect a mix of levels in the room, some have never written Python, some have. Pace for the former, give the latter stretch exercises.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Setup check

By now everyone should have:

- `python3 --version` returning 3.x
- A GitHub account, and Git installed
- Postman installed

<div class="w3b-callout warn">If any of this is still broken, say so now. Don't lose Week 1 to a setup issue.</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Syntax, variables, and data types
2. Strings, in depth
3. Control flow: conditionals and loops
4. Functions and modules
5. Git basics: repos, commits, branching
6. Saturday: setup verification and pair programming

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Syntax</span>

## Python reads like pseudocode, mostly

```python
# No semicolons, no curly braces.
# Indentation IS the block structure.

name = "Ada"
if name == "Ada":
    print(f"Hello, {name}")
else:
    print("Who?")
```

Get the indentation wrong and Python throws an `IndentationError`. This is the single most common first-week bug. Use 4 spaces, consistently, and don't mix in tabs.

--

<!-- .slide: class="w3b-light" -->
### Comments and why they matter

```python
# A single-line comment. Python ignores everything after the #.

"""
A multi-line string, often used as a comment block
or a docstring at the top of a function or file.
"""

age = 24  # inline comment: use sparingly, only when the line isn't obvious
```

A comment explains *why*, not *what*. `# increment i by 1` above `i += 1` wastes a line. `# skip the first row, it's a header` earns its place.

--

<!-- .slide: class="w3b-light" -->
### Common first-week syntax errors

```python
if age > 18
    print("adult")
# SyntaxError: expected ':'

if age > 18:
print("adult")
# IndentationError: expected an indented block

Name = "Ada"
print(name)
# NameError: name 'name' is not defined, Python is case-sensitive
```

Read the error type first, then the line number. `SyntaxError` means Python couldn't even parse your code. `NameError` means it parsed fine but you referenced something that doesn't exist, often a typo or a capitalization mismatch.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Variables & types</span>

## Everything is an object, but you rarely think about it that way

```python
age = 24                 # int
price = 499.99           # float
name = "Chinedu"         # str
is_active = True         # bool
nothing = None           # NoneType

print(type(age))         # <class 'int'>
```

Python is dynamically typed. A variable can be rebound to any type. Convenient and dangerous in equal measure.

--

<!-- .slide: class="w3b-dark" -->
### Naming variables

```python
student_name = "Ada"      # snake_case: the Python convention for variables
_private_ish = "convention only, not enforced"
MAX_ATTEMPTS = 3          # ALL_CAPS: convention for constants

# Invalid:
# 2fast = "no"            # can't start with a digit
# my-name = "no"           # hyphens aren't allowed, use underscores
```

`snake_case` for variables and functions, `ALL_CAPS` for values meant to never change. Neither is enforced by Python itself, both are enforced by every code reviewer you'll ever have.

--

<!-- .slide: class="w3b-light" -->
### Mutability, a preview

```python
name = "Ada"
name = name + " Lovelace"   # this creates a NEW string, doesn't edit in place

numbers = [1, 2, 3]
numbers.append(4)            # this DOES edit the list in place, no reassignment
```

Strings, ints, floats, and booleans are immutable, any "change" actually creates a new value. Lists and dictionaries, which you'll meet next week, are mutable, they can change in place. This distinction causes real bugs later. Filing it away now costs nothing.

--

<!-- .slide: class="w3b-dark" -->
### None, specifically

```python
result = None

if result is None:      # use `is`, not `==`, for None comparisons
    print("nothing yet")

def find_user(user_id):
    if user_id == 0:
        return None      # explicit "found nothing", not an error
    return {"id": user_id}
```

`None` means "no value," deliberately, not zero, not an empty string. `is None` rather than `== None` is the convention, and occasionally the only version that works correctly with certain objects.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Type casting</span>

## Converting between types

```python
user_input = "24"          # input() always returns str
age = int(user_input)      # 24
price_text = str(499.99)   # "499.99"
flag = bool(0)             # False. 0, "", None, [] are all falsy
```

<div class="w3b-callout">Forgetting to cast `input()` is the number one reason `if age > 18` silently misbehaves for beginners. You're comparing a string to an int.</div>

--

<!-- .slide: class="w3b-light" -->
### When casting fails

```python
int("24")        # 24, fine
int("twenty")     # ValueError: invalid literal for int() with base 10

try:
    age = int(input("Age: "))
except ValueError:
    print("That wasn't a number.")
```

A bad cast raises `ValueError`, not silent failure. Week 2 covers `try/except` properly, but recognize this specific error now, you'll see it constantly while this cohort is still validating raw user input by hand.

--

<!-- .slide: class="w3b-dark" -->
### Truthy and falsy, precisely

```python
falsy_values = [0, 0.0, "", None, False, [], {}, ()]
# Everything else is truthy, including "0" (a non-empty string) and [0]

if "":
    print("won't print")
if "0":
    print("will print, non-empty string is truthy")
```

Every value in Python is usable in an `if`, not just booleans. This is why `if some_list:` is the idiom for "is this list non-empty," instead of the more verbose `if len(some_list) > 0:`.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Strings</span>

## f-strings are how you'll format output all cohort

```python
name = "Amaka"
score = 87.5

print(f"Hi {name}, you scored {score:.1f}%")
# Hi Amaka, you scored 87.5%
```

`{value:.1f}` is a format spec. One decimal place. You'll use this constantly once we hit API responses.

--

<!-- .slide: class="w3b-dark" -->
### String methods you'll use constantly

```python
text = "  Backend With Python  "

text.strip()          # "Backend With Python", trims whitespace
text.lower()           # "  backend with python  "
text.upper()           # "  BACKEND WITH PYTHON  "
text.replace("With", "with")   # "  Backend with Python  "
```

Every method here returns a *new* string, matching the immutability from earlier in this deck. `text.lower()` doesn't change `text`, you'd need `text = text.lower()` for that to stick.

--

<!-- .slide: class="w3b-light" -->
### Splitting and joining

```python
"a,b,c".split(",")            # ['a', 'b', 'c']
"Ada Lovelace".split()        # ['Ada', 'Lovelace'], splits on whitespace by default

"-".join(["a", "b", "c"])     # "a-b-c"
```

`.split()` breaks a string into a list. `.join()` does the reverse, gluing a list back into a string with your chosen separator. These two show up together constantly, parsing input apart, then reassembling it differently.

--

<!-- .slide: class="w3b-dark" -->
### Slicing

```python
name = "Chinedu"

name[0]        # 'C', first character
name[-1]       # 'u', last character
name[0:3]      # 'Chi', characters 0 up to (not including) 3
name[3:]       # 'nedu', from index 3 to the end
```

`start:stop`, and `stop` is never included. This exact slicing syntax works on lists too, next week.

--

<!-- .slide: class="w3b-light" -->
### f-strings, beyond one decimal

```python
price = 1234.5
name = "ada"

f"{price:,.2f}"     # "1,234.50", thousands separator, 2 decimals
f"{name.title()}"    # "Ada", you can call methods directly inside {}
f"{price:>10.2f}"    # right-aligned in a 10-character field
```

Format specs go far beyond `.1f`. You won't memorize all of them today, knowing they exist, and that `f"{expression}"` can hold any valid Python expression, not just a variable name, is the actual takeaway.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Control flow</span>

## if / elif / else

```python
score = 68

if score >= 70:
    grade = "A"
elif score >= 60:
    grade = "B"
else:
    grade = "F"

print(grade)   # B
```

Python has no switch statement, until 3.10's `match`, which we won't rely on. A chained `elif` is the idiom here.

--

<!-- .slide: class="w3b-dark" -->
### Comparison and boolean operators

```python
age = 20
has_id = True

age >= 18 and has_id        # True, both must be true
age >= 18 or has_id          # True, at least one must be true
not has_id                    # False

18 <= age <= 65               # True, Python allows chained comparisons
```

`and`, `or`, `not`, written as words, not `&&`, `||`, `!` like many other languages. The chained comparison on the last line is genuinely a Python-specific convenience, not every language allows it.

--

<!-- .slide: class="w3b-light" -->
### Nested conditions, and when to avoid them

```python
# Works, but gets hard to read fast
if age >= 18:
    if has_id:
        print("allowed in")
    else:
        print("need ID")
else:
    print("too young")

# Often clearer as one combined condition
if age >= 18 and has_id:
    print("allowed in")
elif age >= 18:
    print("need ID")
else:
    print("too young")
```

Nesting more than two levels deep is usually a sign the logic can be flattened. Not a hard rule, a habit worth building early.

--

<!-- .slide: class="w3b-dark" -->
### The ternary expression

```python
age = 20
status = "adult" if age >= 18 else "minor"

# Equivalent to:
if age >= 18:
    status = "adult"
else:
    status = "minor"
```

One-line conditional assignment. Genuinely useful for simple cases, genuinely unreadable if you nest more than one. Use it for the simple case, reach for full `if/else` the moment it stops being simple.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Loops</span>

## for and while

```python
for i in range(5):
    print(i)              # 0 1 2 3 4

attempts = 0
while attempts < 3:
    attempts += 1
    print(f"Attempt {attempts}")
```

`for` when you know what you're iterating over. `while` when you're waiting for a condition.

--

<!-- .slide: class="w3b-light" -->
### range(), all three forms

```python
range(5)          # 0, 1, 2, 3, 4, stop only
range(2, 5)        # 2, 3, 4, start and stop
range(0, 10, 2)     # 0, 2, 4, 6, 8, start, stop, step

for i in range(10, 0, -1):   # counting down
    print(i)
```

`range()` never includes its stop value, same rule as string and list slicing. Consistency, not coincidence.

--

<!-- .slide: class="w3b-dark" -->
### Looping over more than numbers

```python
names = ["Ada", "Chinedu", "Amaka"]

for name in names:
    print(name)

for index, name in enumerate(names):
    print(f"{index}: {name}")
```

`for` works over anything iterable, not just `range()`. `enumerate()` gives you the index alongside the value, without you manually tracking a counter variable.

--

<!-- .slide: class="w3b-light" -->
### break and continue

```python
for number in range(10):
    if number == 5:
        break          # exits the loop immediately
    print(number)       # prints 0 1 2 3 4

for number in range(10):
    if number % 2 == 0:
        continue        # skips to the next iteration
    print(number)        # prints 1 3 5 7 9
```

`break` stops the loop entirely. `continue` skips just this iteration and keeps going. Mixing the two up is an easy first-week mistake, if your loop stops too early, check for a misplaced `break`.

--

<!-- .slide: class="w3b-dark" -->
### Nested loops

```python
for row in range(3):
    for col in range(3):
        print(f"({row}, {col})", end=" ")
    print()   # newline after each row
```

`break` inside a nested loop only exits the *inner* loop, not both. This surprises people the first time they need to exit two levels at once, usually solved with a flag variable, not a language trick.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Functions</span>

## def, parameters, return

```python
def calculate_total(price, quantity, discount=0):
    subtotal = price * quantity
    return subtotal - (subtotal * discount)

total = calculate_total(2500, 3)                  # no discount
total_discounted = calculate_total(2500, 3, 0.1)  # 10% off
```

`discount=0` is a default argument. Callers can omit it. Order matters here: defaults must come after required parameters.

--

<!-- .slide: class="w3b-light" -->
### Positional vs. keyword arguments

```python
def describe(name, age, city):
    return f"{name}, {age}, from {city}"

describe("Ada", 24, "Lagos")                      # positional, order matters
describe(name="Ada", city="Lagos", age=24)         # keyword, order doesn't
describe("Ada", city="Lagos", age=24)               # mixed, positional first
```

Keyword arguments make a call self-documenting, especially once a function takes more than two or three parameters. `describe("Ada", "Lagos", 24)` silently swaps `age` and `city` if you get the order wrong. Keywords make that mistake impossible.

--

<!-- .slide: class="w3b-dark" -->
### Return values, more than one

```python
def min_max(numbers):
    return min(numbers), max(numbers)

low, high = min_max([4, 8, 1, 9, 3])
print(low, high)   # 1 9
```

Python functions return exactly one value, always, but that value can be a tuple. `return a, b` and unpacking it with `low, high = ...` is the idiom for "returning multiple things," not a special language feature for multiple returns.

--

<!-- .slide: class="w3b-light" -->
### Scope: local vs. global

```python
counter = 0

def increment():
    counter = counter + 1   # UnboundLocalError, not what you'd expect
    return counter
```

Assigning to a variable inside a function makes Python treat it as local to that function, even if a same-named variable exists outside. Reading an outer variable works fine, assigning to it doesn't, without an explicit `global` keyword you'll rarely need this cohort. The practical rule: pass values in as parameters, return values out. Avoid relying on outer variables inside a function.

--

<!-- .slide: class="w3b-dark" -->
### Docstrings

```python
def calculate_total(price, quantity, discount=0):
    """
    Calculate a total price after an optional discount.

    discount is a fraction, e.g. 0.1 for 10% off.
    """
    subtotal = price * quantity
    return subtotal - (subtotal * discount)

print(calculate_total.__doc__)
```

A docstring, a string literal right under `def`, documents what a function does. Tools, IDEs, and `help()` all read it. Not mandatory for a throwaway script, expected for anything you'd want a teammate, or future you, to understand without reading the whole function body.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Modules</span>

## Splitting code across files

```python
# utils.py
def slugify(text):
    return text.lower().replace(" ", "-")
```

```python
# main.py
from utils import slugify

print(slugify("Backend With Python"))
# backend-with-python
```

Every `.py` file is a module. Django projects are organized almost entirely this way. This habit starts now, not Week 4.

--

<!-- .slide: class="w3b-dark" -->
### Import styles

```python
import math
math.sqrt(16)              # 4.0, access through the module name

from math import sqrt
sqrt(16)                    # 4.0, imported directly, no prefix

from math import sqrt as square_root   # renamed on import
square_root(16)
```

`import math` keeps your namespace clean, every function stays prefixed. `from math import sqrt` is shorter but can collide with your own function names if you're not careful. Both are correct, pick based on how often you use the module.

--

<!-- .slide: class="w3b-light" -->
### `__name__ == "__main__"`

```python
# utils.py
def slugify(text):
    return text.lower().replace(" ", "-")

if __name__ == "__main__":
    print(slugify("Test This"))   # only runs when utils.py is run directly
```

Run `utils.py` directly, this block executes. Import it from `main.py` instead, this block is skipped, `__name__` becomes `"utils"`, not `"__main__"`. This is how a file can double as both an importable module and a runnable script.

--

<!-- .slide: class="w3b-dark" -->
### A quick tour of the standard library

```python
import random
random.randint(1, 10)        # a random integer, inclusive

import datetime
datetime.date.today()         # today's date

import os
os.path.exists("leads.json")  # True or False
```

Python ships with a large standard library, no `pip install` needed. `random`, `datetime`, and `os` show up constantly across this cohort. Knowing they exist, and reaching for the docs instead of writing your own date-math, is a real skill.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">04 · Git basics</span>

## Starting a repo

```bash
git init
git add .
git commit -m "Initial commit: project skeleton"
```

Commit message discipline starts today. "fixed stuff" tells a mentor, or future you, nothing. "Fix off-by-one error in grade calculation" does.

--

<!-- .slide: class="w3b-light" -->
### Checking status before you commit

```bash
git status     # what's changed, staged vs. unstaged
git diff        # exactly what changed, line by line, unstaged
git log         # commit history, most recent first
git log --oneline   # the same, compressed to one line each
```

`git status` before every `git add`, out of habit. It's the difference between committing exactly what you meant to and accidentally committing a stray debug print statement or a `.env` file.

--

<!-- .slide: class="w3b-dark" -->
### `.gitignore`

```
# .gitignore
.venv/
__pycache__/
*.pyc
.env
```

Files matching these patterns are never tracked, never accidentally committed. Create this file *before* your first commit, not after you've already leaked a secret into Git history, which, worth knowing now, doesn't fully go away just because you delete the file in a later commit.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">04 · Branching</span>

## Why branches, not one long history

```bash
git branch feature/grade-calculator
git checkout feature/grade-calculator
# ...make changes, commit...
git checkout main
git merge feature/grade-calculator
```

Branching lets you experiment without breaking a working `main`. From Week 6 onward you'll open pull requests for every feature. This is the muscle memory for that.

--

<!-- .slide: class="w3b-dark" -->
### The shorthand, and pushing to GitHub

```bash
git checkout -b feature/grade-calculator   # create and switch, one command

git remote add origin https://github.com/you/repo.git
git push -u origin feature/grade-calculator
```

`checkout -b` is the one-line version of the branch-then-checkout pair from the previous slide. `git push -u` the first time sets the upstream branch, every push after that just needs `git push`.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">This week's challenge</span>

## Build it before Saturday

A CLI script that:

1. Asks the user for three test scores (input, cast to int)
2. Calculates the average
3. Prints a letter grade using if/elif/else
4. Uses at least one function and one loop
5. Is committed to Git with at least 3 meaningful commits

<div class="w3b-callout">This isn't graded formally. It's a warm-up for Saturday's pairing exercise.</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Saturday</span>

## Setup verification & pair programming

- Mentors confirm everyone's Python and Git setup is solid. Fix stragglers first.
- Pair up (mentor-assigned) and work through the grade-calculator challenge together.
- One person drives, one navigates. Swap halfway through.
- Push the paired solution to each partner's GitHub.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Indentation is syntax, not style. Get it right.
- Cast `input()` before comparing or doing math with it, and expect `ValueError` if the cast fails.
- Strings and numbers are immutable. Lists, coming next week, are not.
- An `elif` chain beats a nested `if`. Keyword arguments beat positional ones once a function grows.
- Commit messages are documentation. Write them for a stranger, and write `.gitignore` before your first commit, not after.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Starting the long build

Alongside the cohort's own assignments, you're free to build something bigger across the whole cohort. We'll call the example project **LeadScout**: a tool that finds public email addresses on the web and checks whether they're actually deliverable. Rename it whatever you like.

This isn't a replacement for Saturday's work. It's an extra thread using the same skills, one week behind the curve on purpose, so you're applying what you already know instead of guessing ahead.

--

<!-- .slide: class="w3b-violet" -->
### Week 1 piece: syntax validation

With nothing but this week's tools, write a function that checks whether a string is *shaped* like a valid email. Not whether it exists, just whether the format is plausible.

```python
def looks_like_email(text):
    if text.count("@") != 1:
        return False
    local, domain = text.split("@")
    if not local or not domain:
        return False
    return "." in domain

print(looks_like_email("ada@example.com"))   # True
print(looks_like_email("not-an-email"))       # False
```

--

<!-- .slide: class="w3b-violet" -->
### Why it's built this way, on purpose

`text.count("@") != 1` rejects both zero `@` symbols and more than one, a cheap check before doing anything else. `text.split("@")` is safe specifically because we already confirmed there's exactly one `@`, unpacking into `local, domain` would raise `ValueError` on a string with two or more.

This is deliberately crude. Week 3 replaces it with something more precise, using the one bit of regex this cohort needs. For now, `if`/`elif`, string methods, and a function are all you need, and all you have.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Next week</span>

## Week 2: Python Foundations II

Lists, tuples, dictionaries, sets. File handling and JSON. Error handling. Reusable functions. Saturday: CLI to-do app mini-project.

<div class="w3b-callout win">Bring your grade calculator. We'll extend it.</div>
