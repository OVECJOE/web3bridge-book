<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 2
## Python Foundations II

Tue & Thu, 7-9 PM

Note:
This is the week the "why" of data structures clicks for most people. Tie every structure back to a concrete use case, not just syntax.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 1

Variables, types, control flow, functions, modules, and your first Git branches. Everyone should have pushed a grade-calculator script with at least 3 commits.

<div class="w3b-callout">If you're behind, catch up before Thursday. This week builds directly on functions and loops.</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Lists, tuples, dictionaries, sets
2. File handling and JSON
3. Error handling: try/except
4. Writing reusable functions, leveled up
5. Saturday: mini-project, a CLI to-do or note app

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Lists</span>

## Ordered, mutable, your default collection

```python
students = ["Ada", "Chinedu", "Amaka"]
students.append("Tunde")
students[0] = "Adaeze"          # mutable, this works
first_two = students[:2]        # slicing

for name in students:
    print(name)
```

Lists are what you reach for most of the time. Mutable means changing it in place doesn't create a new object.

--

<!-- .slide: class="w3b-light" -->
### Common list methods

```python
numbers = [3, 1, 4, 1, 5]

numbers.insert(0, 9)     # [9, 3, 1, 4, 1, 5], insert at a position
numbers.remove(1)         # removes the FIRST 1 found, not all of them
last = numbers.pop()       # removes and returns the last item
numbers.extend([2, 6])     # appends multiple items at once
numbers.sort()              # sorts in place, returns None
numbers.reverse()            # reverses in place, returns None
```

`.sort()` and `.reverse()` both mutate the list and return `None`. `numbers = numbers.sort()` is a genuinely common beginner bug, it sets `numbers` to `None`.

--

<!-- .slide: class="w3b-dark" -->
### Slicing, the general pattern

```python
letters = ["a", "b", "c", "d", "e"]

letters[1:3]      # ['b', 'c']
letters[:2]        # ['a', 'b'], omit start, means "from the beginning"
letters[2:]         # ['c', 'd', 'e'], omit stop, means "to the end"
letters[::2]          # ['a', 'c', 'e'], step of 2
letters[::-1]           # ['e', 'd', 'c', 'b', 'a'], reversed, no mutation
```

`start:stop:step`, all three optional. `[::-1]` is the idiomatic way to reverse a sequence without mutating it, worth memorizing on sight since you'll see it in other people's code constantly.

--

<!-- .slide: class="w3b-light" -->
### List comprehensions

```python
numbers = [1, 2, 3, 4, 5]

squares = [n ** 2 for n in numbers]              # [1, 4, 9, 16, 25]
evens = [n for n in numbers if n % 2 == 0]         # [2, 4]
labels = [f"item-{n}" for n in numbers]             # ['item-1', 'item-2', ...]
```

A list comprehension builds a new list in one line: transform, optionally filter. The same job as a `for` loop with `.append()` calls, more compact once you're used to reading it. Prefer the plain loop if the comprehension needs more than one condition or transformation, readability first.

--

<!-- .slide: class="w3b-dark" -->
### Membership, counting, finding

```python
names = ["Ada", "Chinedu", "Ada", "Tunde"]

"Ada" in names           # True
names.count("Ada")        # 2
names.index("Chinedu")     # 1, the position of the first match
"Zainab" in names            # False, no error
```

`in` for a yes/no check, `.count()` for how many times, `.index()` for where. `.index()` raises `ValueError` if the item isn't found at all, unlike `in`, which never raises.

--

<!-- .slide: class="w3b-light" -->
### The copy gotcha

```python
original = [1, 2, 3]
alias = original            # NOT a copy, both names point to the same list
alias.append(4)
print(original)              # [1, 2, 3, 4], original changed too!

real_copy = original.copy()   # or original[:]
real_copy.append(5)
print(original)                # [1, 2, 3, 4], unaffected this time
```

`alias = original` doesn't copy anything, it makes a second name for the same object, a direct consequence of lists being mutable. This exact bug, mutating what you thought was an independent copy, is one of the most common intermediate-level Python mistakes.

--

<!-- .slide: class="w3b-dark" -->
### Sorting with a key

```python
students = [{"name": "Ada", "score": 88}, {"name": "Tunde", "score": 95}]

students.sort(key=lambda s: s["score"], reverse=True)
# Sorted by score, highest first

names = ["ada", "Chinedu", "amaka"]
names.sort(key=str.lower)   # case-insensitive sort
```

`key=` takes a function, applied to each item to decide sort order, without changing the items themselves. This is how you'll sort a list of dictionaries, exactly the shape LeadScout's crawl results come back in.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Tuples</span>

## Ordered, immutable. Use for things that shouldn't change

```python
coordinates = (6.5244, 3.3792)   # Lagos, lat/long
coordinates[0] = 7.0             # TypeError: immutable

lat, lng = coordinates            # unpacking
```

Tuples signal intent: this data is fixed. A function that returns multiple values almost always returns a tuple under the hood.

--

<!-- .slide: class="w3b-dark" -->
### Where tuples actually get used

```python
def min_max(numbers):
    return min(numbers), max(numbers)   # returns a tuple, seen in Week 1

point = (10, 20)                          # a fixed pair, won't accidentally change
colors = {"red": (255, 0, 0), "green": (0, 255, 0)}   # tuples as dict values
```

Multiple return values, fixed records like coordinates, and dictionary values that shouldn't be mutated by accident. Anywhere "this is a fixed, small bundle of related values" describes the data.

--

<!-- .slide: class="w3b-light" -->
### The single-element tuple trap

```python
not_a_tuple = (1)        # this is just the int 1, parentheses alone don't make a tuple
actual_tuple = (1,)       # the trailing comma is what makes it a tuple

print(type(not_a_tuple))   # <class 'int'>
print(type(actual_tuple))   # <class 'tuple'>
```

A single value in parentheses is just that value, with extra parentheses. The comma, not the parentheses, is what actually creates a tuple. This catches everyone at least once.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Dictionaries</span>

## Key-value pairs, the shape of every API response

```python
user = {
    "name": "Chinedu",
    "email": "chinedu@example.com",
    "is_active": True,
}

print(user["name"])   # Chinedu
```

A dictionary maps keys to values. Keys are almost always strings in the code you'll write this cohort, values can be anything, a number, a string, a list, even another dictionary.

--

<!-- .slide: class="w3b-light" -->
### Accessing keys safely

```python
print(user["name"])          # Chinedu
print(user["phone"])         # KeyError: 'phone' does not exist

print(user.get("phone"))     # None, no crash
print(user.get("phone", "not provided"))   # "not provided"
```

`[]` raises `KeyError` on a missing key. `.get()` returns `None`, or a default you choose, instead. Reach for `.get()` any time a key might not exist. This one habit prevents a large share of runtime crashes later, especially once you're pulling fields out of API responses that don't always include everything.

--

<!-- .slide: class="w3b-light" -->
### Adding, updating, and removing

```python
user["age"] = 24                       # add a new key
user["age"] = 25                       # update an existing one, same syntax

user.update({"age": 26, "city": "Lagos"})   # update several at once

del user["city"]                       # remove a key, raises KeyError if missing
removed = user.pop("age", None)        # remove and return it, no crash if missing
```

`del` and `.pop()` both remove a key. The difference: `.pop()` gives you the value back, and accepts a default so it never crashes on a missing key. `del` is the blunter tool.

--

<!-- .slide: class="w3b-light" -->
### Iterating over a dictionary

```python
for key in user:                # iterates keys by default
    print(key)

for key, value in user.items(): # the pattern you'll use constantly
    print(f"{key}: {value}")

for value in user.values():     # values only, no keys
    print(value)
```

`.items()` is the one to remember. Looping over a dict without it, then indexing back in with `user[key]` to get the value, works, but it's doing the lookup twice for no reason.

--

<!-- .slide: class="w3b-light" -->
### Dict comprehensions

```python
prices = {"eggs": 1200, "bread": 900, "rice": 4500}

# A new dict, built from an existing one, in one line
discounted = {item: price * 0.9 for item, price in prices.items()}

# Filtering while building
affordable = {item: price for item, price in prices.items() if price < 2000}
```

The same comprehension idea from list comprehensions, applied to dictionaries. Readable once you've seen the pattern a few times, genuinely confusing the first time. Both are fine reactions.

--

<!-- .slide: class="w3b-light" -->
### Nested dictionaries

```python
student = {
    "name": "Ada",
    "contact": {
        "email": "ada@example.com",
        "phone": None,
    },
    "courses": ["Python", "Django"],
}

print(student["contact"]["email"])   # ada@example.com
print(student.get("contact", {}).get("phone"))   # None, safely
```

This is what real API responses look like, dictionaries containing dictionaries and lists. Chaining `.get()` calls with an empty-dict default avoids a crash if `"contact"` itself is missing, not just if `"phone"` is.

--

<!-- .slide: class="w3b-light" -->
### One step further: `defaultdict`

```python
from collections import defaultdict

# Without defaultdict: you check for the key every time
counts = {}
for word in ["a", "b", "a", "c", "b", "a"]:
    counts[word] = counts.get(word, 0) + 1

# With defaultdict: the check disappears
counts = defaultdict(int)
for word in ["a", "b", "a", "c", "b", "a"]:
    counts[word] += 1
```

`defaultdict(int)` means any new key starts at `0` automatically, no `.get()` needed. Not something you must use, but worth recognizing when you see it in someone else's code.

--

<!-- .slide: class="w3b-light" -->
### The mutation trap

```python
def add_default_role(user, roles=[]):   # danger: mutable default argument
    roles.append("member")
    user["roles"] = roles
    return roles
```

That `roles=[]` default is created **once**, when the function is defined, not fresh on every call. Every call that doesn't pass its own `roles` shares the same list, growing forever. The fix: default to `None`, then create a fresh list inside the function.

```python
def add_default_role(user, roles=None):
    roles = roles if roles is not None else []
    roles.append("member")
    return roles
```

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Sets</span>

## Unordered, unique. For membership checks and dedup

```python
tags = {"python", "backend", "django", "python"}
print(tags)                    # {"python", "backend", "django"}, the dup is dropped

a = {1, 2, 3}
b = {2, 3, 4}
print(a & b)                   # {2, 3}: intersection
print(a | b)                   # {1, 2, 3, 4}: union
```

Checking `"x" in a_set` is dramatically faster than `"x" in a_list` for large collections. Worth knowing even before you reach for sets daily.

--

<!-- .slide: class="w3b-dark" -->
### The full set of set operations

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

a & b        # {3, 4}, intersection: in both
a | b         # {1, 2, 3, 4, 5, 6}, union: in either
a - b          # {1, 2}, difference: in a, not in b
a ^ b           # {1, 2, 5, 6}, symmetric difference: in exactly one
```

Four operations, four symbols. `-` is the one people forget exists, genuinely useful for "everything in this list that isn't in that one" without a manual loop.

--

<!-- .slide: class="w3b-light" -->
### Adding and removing from a set

```python
tags = {"python", "django"}

tags.add("backend")         # add one item
tags.update(["api", "rest"])  # add several at once

tags.remove("django")        # raises KeyError if not present
tags.discard("django")        # does nothing if not present, no error
```

`.remove()` versus `.discard()` mirrors `del` versus `.pop()` on dictionaries: one is strict about the item existing, the other isn't. Reach for `.discard()` when "it might already be gone" is a normal outcome, not a bug.

--

<!-- .slide: class="w3b-dark" -->
### Set comprehensions and frozenset

```python
words = ["Python", "python", "PYTHON", "Django"]
unique_lower = {w.lower() for w in words}   # {"python", "django"}

locked = frozenset({1, 2, 3})   # immutable set, can be a dict key
```

Set comprehensions work exactly like list comprehensions, `{}` instead of `[]`. `frozenset` is a set that can't be modified after creation, rare in day-to-day code, but the only kind of set that's allowed as a dictionary key, since dict keys must be hashable and regular sets aren't.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Choosing the right one</span>

## Quick reference

| Structure | Ordered | Mutable | Duplicates | Use when |
|---|---|---|---|---|
| `list` | Yes | Yes | Yes | Default choice, sequences |
| `tuple` | Yes | No | Yes | Fixed data, function returns |
| `dict` | Yes* | Yes | Keys: no | Key-value data, API shapes |
| `set` | No | Yes | No | Membership checks, dedup |

<small>*dicts preserve insertion order since Python 3.7. Don't rely on it for logic, but it's true.</small>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · File handling</span>

## Reading and writing text files

```python
with open("notes.txt", "w") as f:
    f.write("Backend Week 2\n")
    f.write("File handling and JSON\n")

with open("notes.txt", "r") as f:
    for line in f:
        print(line.strip())
```

`with` closes the file automatically, even if an error happens mid-write. Never rely on manually calling `.close()`.

--

<!-- .slide: class="w3b-dark" -->
### Reading, three different ways

```python
with open("notes.txt", "r") as f:
    whole_thing = f.read()          # one big string, entire file

with open("notes.txt", "r") as f:
    one_line = f.readline()          # just the first line

with open("notes.txt", "r") as f:
    all_lines = f.readlines()         # a list of strings, one per line
```

`.read()` for small files you'll process as one block. `for line in f` (from the previous slide) or `.readlines()` for line-by-line work. `.readlines()` loads the whole file into memory as a list, fine for a notes file, a real problem for a multi-gigabyte log.

--

<!-- .slide: class="w3b-light" -->
### Append mode, and file paths

```python
with open("notes.txt", "a") as f:      # 'a' appends, doesn't overwrite
    f.write("One more line\n")

import os
os.path.exists("notes.txt")              # True or False, check before reading
os.path.join("data", "leads.json")        # "data/leads.json", builds a correct path
```

`"w"` overwrites the whole file every time. `"a"` adds to the end. Mixing these up silently destroys data, worth double-checking the mode every time you open a file for writing. `os.path.join` builds paths correctly across operating systems, string-concatenating paths by hand breaks on Windows.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · JSON</span>

## The format every API you'll build speaks

```python
import json

user = {"name": "Amaka", "active": True, "score": 87.5}

with open("user.json", "w") as f:
    json.dump(user, f, indent=2)

with open("user.json", "r") as f:
    loaded = json.load(f)
    print(loaded["name"])       # Amaka
```

`json.dump` and `json.load` work with files. `json.dumps` and `json.loads` work with strings. You'll use the string versions constantly once we hit HTTP in Week 3.

--

<!-- .slide: class="w3b-dark" -->
### How Python types map to JSON

| Python | JSON |
|---|---|
| `dict` | object |
| `list`, `tuple` | array |
| `str` | string |
| `int`, `float` | number |
| `True` / `False` | `true` / `false` |
| `None` | `null` |

A tuple becomes a JSON array too, and comes back as a `list` when loaded, JSON has no concept of tuples. This asymmetry, tuple in, list out, surprises people the first time they round-trip data through JSON.

--

<!-- .slide: class="w3b-light" -->
### When JSON is malformed

```python
import json

broken = '{"name": "Amaka", "active": true,}'   # trailing comma, invalid JSON

try:
    data = json.loads(broken)
except json.JSONDecodeError as e:
    print(f"Bad JSON: {e}")
```

`json.JSONDecodeError` is what you catch, not a generic exception. This matters the moment you're parsing JSON that came from somewhere you don't fully control, a file a user uploaded, or a response from a flaky external API.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Error handling</span>

## try / except: expecting things to go wrong

```python
try:
    age = int(input("Enter your age: "))
    result = 100 / age
except ValueError:
    print("That wasn't a number.")
except ZeroDivisionError:
    print("Age can't be zero.")
else:
    print(f"100 / age = {result}")
finally:
    print("Done processing.")
```

`else` runs only if no exception occurred. `finally` runs regardless, good for cleanup like closing connections.

--

<!-- .slide: class="w3b-dark" -->
### Catching more than one exception at once

```python
try:
    value = int(some_input) / divisor
except (ValueError, ZeroDivisionError) as e:
    print(f"Couldn't process that: {e}")
```

A tuple of exception types in one `except` line, when the handling logic is identical either way. Use this instead of two separate `except` blocks that just print the same thing, less repetition, same behavior.

--

<!-- .slide: class="w3b-light" -->
### Catching broadly (carefully)

## Don't do this by default

```python
# Avoid:
try:
    risky_operation()
except Exception:
    pass   # silently swallows EVERY error, you'll debug this for hours later
```

Catch the specific exception you expect. A bare `except:`, or `except Exception: pass`, hides real bugs instead of handling them. This becomes a real problem once you're debugging a deployed API in Week 10.

--

<!-- .slide: class="w3b-dark" -->
### Raising your own exceptions

```python
def withdraw(balance, amount):
    if amount > balance:
        raise ValueError("Insufficient funds")
    return balance - amount

try:
    withdraw(100, 500)
except ValueError as e:
    print(e)   # Insufficient funds
```

`raise` lets your own code signal "this specific thing went wrong," the same mechanism Python itself uses for `ValueError` and `KeyError`. Raising a specific, well-named exception is more useful to whoever calls your function than returning `None` or `False` and hoping they check.

--

<!-- .slide: class="w3b-light" -->
### Custom exception classes

```python
class InsufficientFundsError(Exception):
    pass

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFundsError(f"Tried to withdraw {amount}, only {balance} available")
    return balance - amount

try:
    withdraw(100, 500)
except InsufficientFundsError as e:
    print(e)
```

A custom exception is a class inheriting from `Exception`, often with no extra code needed. This lets calling code catch *specifically* your error, not just any `ValueError` from anywhere in the codebase. You'll define exceptions exactly like this for LeadScout in later weeks.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">04 · Reusable functions, leveled up</span>

## \*args, \*\*kwargs, and multiple returns

```python
def summarize(*scores, **meta):
    average = sum(scores) / len(scores)
    return average, max(scores), meta.get("label", "Unnamed")

avg, top, label = summarize(70, 85, 90, label="Midterm")
print(avg, top, label)   # 81.66... 90 Midterm
```

`*args` collects extra positional arguments into a tuple. `**kwargs` collects extra keyword arguments into a dict. You'll see this exact pattern inside Django views later.

--

<!-- .slide: class="w3b-dark" -->
### Unpacking when calling a function

```python
def summarize(*scores, **meta):
    ...

scores = [70, 85, 90]
info = {"label": "Midterm"}

summarize(*scores, **info)   # unpacks the list and dict into arguments
```

The reverse direction from the previous slide: `*` and `**` unpack an existing list or dict into individual arguments at call time. Useful the moment your data is already collected somewhere and you need to hand it to a function expecting separate arguments.

--

<!-- .slide: class="w3b-light" -->
### Combining regular params with \*args and \*\*kwargs

```python
def create_lead(address, *tags, source="unknown", **extra):
    print(address, tags, source, extra)

create_lead("ada@example.com", "vip", "verified", source="crawl", notes="found twice")
# ada@example.com ('vip', 'verified') crawl {'notes': 'found twice'}
```

Order is fixed: regular parameters, then `*args`, then keyword-only parameters like `source`, then `**kwargs`. Python enforces this ordering, mixing it up is a `SyntaxError`, not just a style complaint.

--

<!-- .slide: class="w3b-dark" -->
### Lambda functions

```python
square = lambda x: x ** 2
square(5)   # 25

students.sort(key=lambda s: s["score"])   # from the sorting slide earlier
```

A `lambda` is a small, anonymous, one-expression function. Rarely assigned to a variable like `square` above, that's just a normal `def` with extra steps. Its real use is inline, as a throwaway function passed to something like `.sort(key=...)`, exactly as seen earlier this deck.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Build: CLI to-do or note app

Pick one. Requirements either way:

1. Add, list, and delete items (a list or dict of dicts)
2. Persist data to a JSON file between runs
3. Wrap file reads and writes in try/except for a missing or corrupt file
4. At least one function using `*args` or `**kwargs`
5. Committed to Git with a clear history

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Acceptance criteria</span>

## What "done" looks like

<div class="w3b-callout win">Running the app twice, closing it and reopening, should show data from the first run still there.</div>

<div class="w3b-callout warn">Deleting the JSON file, or corrupting it, shouldn't crash the whole app with an unhandled traceback.</div>

Mentors will specifically try to break your app on Saturday. Build for that.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- `list`, `tuple`, `dict`, and `set` each signal something different. Choose deliberately, and watch for the `alias = original` copy trap on mutable ones.
- `.get()` on dicts, `.discard()` on sets: reach for the version that doesn't crash when "missing" is a normal outcome.
- `with open(...)` handles closing files for you. Check the mode, `"w"` overwrites, `"a"` appends.
- `json.dump`/`json.load` are how Python talks to the outside world. Tuples become arrays, and come back as lists.
- Catch specific exceptions, never a silent bare `except`. Raise your own when calling code needs to know something specific went wrong.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 2 piece: storing what you find

A crawler finds the same email more than once. A `set` dedupes for free, JSON persists between runs.

```python
import json

def save_leads(emails, path="leads.json"):
    unique = sorted(set(emails))
    with open(path, "w") as f:
        json.dump(unique, f, indent=2)
```

--

<!-- .slide: class="w3b-violet" -->
### Loading it back

```python
def load_leads(path="leads.json"):
    try:
        with open(path, "r") as f:
            return set(json.load(f))
    except FileNotFoundError:
        return set()
    except json.JSONDecodeError:
        return set()   # corrupt file, start clean rather than crash
```

A `set` while working with the data, a sorted `list` to serialize it (JSON has no set type), and two specific exceptions caught: the first run, when the file doesn't exist, and a corrupted file from an earlier crash.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Next week</span>

## Week 3: OOP & HTTP Basics

Classes, inheritance, polymorphism. Magic methods. Intro to HTTP, requests, and responses. Postman for API testing. Saturday: consume a public API in Python.

<div class="w3b-callout">Bring your to-do app. Week 3 turns it into something that talks to the internet.</div>
