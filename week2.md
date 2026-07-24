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

print(user["name"])        # Chinedu
user["age"] = 24            # add a new key
print(user.get("phone"))    # None. No KeyError
```

Reach for `.get()` over `[]` when a key might not exist. This one habit prevents a huge share of runtime crashes later.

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

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Catching broadly (carefully)</span>

## Don't do this by default

```python
# Avoid:
try:
    risky_operation()
except Exception:
    pass   # silently swallows EVERY error, you'll debug this for hours later
```

Catch the specific exception you expect. A bare `except:`, or `except Exception: pass`, hides real bugs instead of handling them. This becomes a real problem once you're debugging a deployed API in Week 10.

---

<!-- .slide: class="w3b-dark" -->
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

- `list`, `tuple`, `dict`, and `set` each signal something different. Choose deliberately.
- `.get()` on dicts avoids a `KeyError` crash.
- `with open(...)` handles closing files for you.
- `json.dump` and `json.load` are how Python talks to the outside world.
- Catch specific exceptions. Never a silent bare `except`.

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
```

A `set` while working with the data, a sorted `list` to serialize it (JSON has no set type), and `try/except` for the first run, when the file doesn't exist yet.


---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Next week</span>

## Week 3: OOP & HTTP Basics

Classes, inheritance, polymorphism. Magic methods. Intro to HTTP, requests, and responses. Postman for API testing. Saturday: consume a public API in Python.

<div class="w3b-callout">Bring your to-do app. Week 3 turns it into something that talks to the internet.</div>
