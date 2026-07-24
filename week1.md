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
2. Control flow: conditionals and loops
3. Functions and modules
4. Git basics: repos, commits, branching
5. Saturday: setup verification and pair programming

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

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Strings</span>

## f-strings are how you'll format output all cohort

```python
name = "Amaka"
score = 87.5

# Old ways still valid, but skip them:
# "Hi " + name + "!"
# "Hi %s!" % name

print(f"Hi {name}, you scored {score:.1f}%")
# Hi Amaka, you scored 87.5%
```

`{value:.1f}` is a format spec. One decimal place. You'll use this constantly once we hit API responses.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Control flow</span>

## if / elif / else

```python
score = 68

if score >= 70:
    grade = "A"
elif score >= 60:
    grade = "B"
elif score >= 50:
    grade = "C"
else:
    grade = "F"

print(grade)   # B
```

Python has no switch statement, until 3.10's `match`, which we won't rely on. A chained `elif` is the idiom here.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Loops</span>

## for and while

```python
# for: when you know what you're iterating over
for i in range(5):
    print(i)              # 0 1 2 3 4

# while: when you're waiting for a condition
attempts = 0
while attempts < 3:
    attempts += 1
    print(f"Attempt {attempts}")
```

`break` exits a loop immediately. `continue` skips to the next iteration. Both matter once you're validating user input in a loop.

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
- Cast `input()` before comparing or doing math with it.
- f-strings for anything you print or log.
- An `elif` chain beats a nested `if`.
- Commit messages are documentation. Write them for a stranger.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Starting the long build

Alongside the cohort's own assignments, you're free to build something bigger across all 16 weeks. We'll call the example project **LeadScout**: a tool that finds public email addresses on the web and checks whether they're actually deliverable. Rename it whatever you like.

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
    if "." not in domain:
        return False
    return True

print(looks_like_email("ada@example.com"))   # True
print(looks_like_email("not-an-email"))       # False
```

This is deliberately crude. Week 3 replaces it with something more precise. For now, `if`/`elif`, string methods, and a function are all you need, and all you have.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Next week</span>

## Week 2: Python Foundations II

Lists, tuples, dictionaries, sets. File handling and JSON. Error handling. Reusable functions. Saturday: CLI to-do app mini-project.

<div class="w3b-callout win">Bring your grade calculator. We'll extend it.</div>
