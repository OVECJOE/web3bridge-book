<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 3
## Object-Oriented Programming & HTTP Basics

Tue & Thu, 7-9 PM

Note:
Pivotal week. OOP is the mental model for Django itself, and HTTP is the mental model for everything you'll build from here on. Don't rush either half.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 2

Lists, dicts, sets, file handling, JSON, and try/except. Your to-do or note app should persist data across runs and handle a missing file gracefully.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Classes, inheritance, polymorphism
2. Magic methods (`__str__`, `__init__`, and friends)
3. Introduction to HTTP: requests and responses
4. Postman for API testing
5. Saturday: pair programming, consume a public API

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Classes</span>

## Why bother, when functions and dicts got you this far

```python
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email

    def greet(self):
        return f"Hi, I'm {self.name}"

ada = User("Ada", "ada@example.com")
print(ada.greet())          # Hi, I'm Ada
```

A class bundles data (`name`, `email`) with behavior (`greet`) that acts on that data. Django's `models.Model` is a class you'll subclass constantly from Week 4. This is the foundation for that.

--

<!-- .slide: class="w3b-light" -->
### Class methods: alternate constructors

```python
class User:
    def __init__(self, name):
        self.name = name

    @classmethod
    def from_full_name(cls, full_name):
        first, last = full_name.split(" ", 1)
        return cls(first)

ada = User.from_full_name("Ada Lovelace")   # an alternate constructor
```

`@classmethod` receives the class itself (`cls`), useful for alternate ways to build an instance without changing `__init__` itself.

--

<!-- .slide: class="w3b-light" -->
### Static methods

```python
class User:
    @staticmethod
    def is_valid_name(name):
        return len(name) > 0

User.is_valid_name("Ada")   # True, called on the class, no instance needed
```

`@staticmethod` receives neither `self` nor `cls`, it's a regular function that happens to live inside the class for organization, grouped with the class conceptually even though it doesn't touch any instance data.

--

<!-- .slide: class="w3b-dark" -->
### Properties: attributes that compute themselves

```python
class User:
    def __init__(self, first_name, last_name):
        self.first_name = first_name
        self.last_name = last_name

    @property
    def full_name(self):
        return f"{self.first_name} {self.last_name}"

ada = User("Ada", "Lovelace")
print(ada.full_name)   # "Ada Lovelace", called WITHOUT parentheses
```

`@property` makes a method behave like a plain attribute, no parentheses at the call site. Useful for a value that's always derived from other attributes, `full_name` never needs to be stored and kept in sync by hand, it's computed fresh every access.

--

<!-- .slide: class="w3b-light" -->
### Composition: the other way to reuse code

```python
class Engine:
    def start(self):
        return "Engine running"

class Car:
    def __init__(self):
        self.engine = Engine()   # Car HAS an Engine, not IS an Engine

    def start(self):
        return self.engine.start()
```

Inheritance models "is-a" (`AdminUser` *is a* `User`). Composition models "has-a" (`Car` *has an* `Engine`). Both are legitimate. When you're unsure which one fits, composition is usually the safer default, it's more flexible and harder to misuse.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Instance vs. class attributes</span>

## A subtle bug source

```python
class User:
    role = "student"          # class attribute, shared by ALL instances

    def __init__(self, name):
        self.name = name       # instance attribute, unique per object

ada = User("Ada")
tunde = User("Tunde")
User.role = "alumni"           # changes it for BOTH ada and tunde
```

Mutable class attributes, like a list, are a classic trap. Every instance shares the same list unless you set it in `__init__`.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Inheritance</span>

## Sharing behavior between related classes

```python
class User:
    def __init__(self, name):
        self.name = name
    def permissions(self):
        return ["read"]

class AdminUser(User):
    def permissions(self):
        return ["read", "write", "delete"]

print(AdminUser("Amaka").permissions())
```

`AdminUser` overrides `permissions()`. Same method name, different behavior per type. That's polymorphism.

--

<!-- .slide: class="w3b-light" -->
### Checking types at runtime

```python
amaka = AdminUser("Amaka")

isinstance(amaka, AdminUser)   # True
isinstance(amaka, User)         # True, AdminUser IS a User too
type(amaka) is User               # False, exact type check, not "is-a"
issubclass(AdminUser, User)         # True, checked on the class itself
```

`isinstance()` respects inheritance, `AdminUser` counts as a `User`. `type(x) is SomeClass` doesn't, it's an exact match only. Prefer `isinstance()` almost always, it's what "does this object behave like a User" actually means.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · super()</span>

## Extending, not just replacing

```python
class AdminUser(User):
    def __init__(self, name, department):
        super().__init__(name)       # reuse the parent's setup
        self.department = department

    def permissions(self):
        base = super().permissions()
        return base + ["write", "delete"]
```

`super()` calls the parent class's version of a method. You extend behavior instead of duplicating it. Django's class-based views lean on this heavily.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Magic methods</span>

## Why `print(ada)` shows `<User object at 0x7f...>`

```python
class User:
    def __init__(self, name, email):
        self.name = name
        self.email = email
    def __str__(self):
        return f"User({self.name})"
    def __repr__(self):
        return f"User(name={self.name!r}, email={self.email!r})"

ada = User("Ada", "ada@example.com")
print(ada)          # User(Ada), uses __str__
```

`__init__` runs on creation. `__str__` is the human-readable version. `__repr__` is the developer or debug version, what you see in a shell or a log.

--

<!-- .slide: class="w3b-light" -->
### Comparison magic methods

```python
class User:
    def __init__(self, email):
        self.email = email

    def __eq__(self, other):
        return self.email == other.email

ada1 = User("ada@example.com")
ada2 = User("ada@example.com")
print(ada1 == ada2)     # True. Without __eq__, this would be False
```

Without `__eq__`, Python compares by memory identity, not by data. Two "equal" users would compare as different objects.

--

<!-- .slide: class="w3b-dark" -->
### Sorting your own objects with `__lt__`

```python
class Student:
    def __init__(self, name, score):
        self.name = name
        self.score = score

    def __lt__(self, other):
        return self.score < other.score

    def __repr__(self):
        return f"{self.name}({self.score})"

students = [Student("Ada", 90), Student("Tunde", 75)]
print(sorted(students))   # [Tunde(75), Ada(90)], no key= needed
```

`__lt__` (less-than) teaches Python how to order your objects directly. Define it once, and `sorted()`, `min()`, `max()`, and the comparison operators `<` and `>` all work on your objects without a separate `key=` function every time.

--

<!-- .slide: class="w3b-light" -->
### `__len__` and container-like objects

```python
class Playlist:
    def __init__(self, songs):
        self.songs = songs

    def __len__(self):
        return len(self.songs)

playlist = Playlist(["a", "b", "c"])
print(len(playlist))   # 3, len() calls __len__ automatically
```

`len(playlist)` works because Python calls `playlist.__len__()` behind the scenes. This is the general pattern behind every magic method: `x + y` calls `__add__`, `x == y` calls `__eq__`, `print(x)` calls `__str__`. Python's built-in functions and operators are just polite wrappers around methods you can define yourself.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · What is HTTP</span>

## The protocol underneath every API you'll build

Every web request is a conversation. The client sends a request (method, URL, headers, optional body). The server sends back a response (status code, headers, body).

```
GET /api/users/7 HTTP/1.1
Host: example.com
```

```
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 7, "name": "Ada"}
```

--

<!-- .slide: class="w3b-dark" -->
### Headers, briefly

```
Content-Type: application/json      # what format the body is in
Authorization: Bearer eyJhbGci...    # who's making this request
Accept: application/json              # what format the client wants back
User-Agent: PostmanRuntime/7.32.0      # what software made the request
```

Headers are metadata about the request or response, separate from the actual data in the body. You'll set `Content-Type` and `Authorization` by hand constantly starting Week 8. For now, recognize them when you see them in Postman.

--

<!-- .slide: class="w3b-light" -->
### Idempotency, a word worth knowing

`GET`, `PUT`, and `DELETE` are supposed to be idempotent: calling them 5 times has the same effect as calling them once. `POST` is not, 5 identical `POST` requests typically create 5 separate things. This isn't enforced by Python or your framework, it's a convention, and it's exactly why `PUT` fits "update this record" while `POST` fits "create a new one."

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Methods & status codes</span>

## The vocabulary you'll use every day from here

<div class="w3b-grid-2">
<div>

| Method | Purpose |
|---|---|
| `GET` | Fetch data |
| `POST` | Create new |
| `PUT`/`PATCH` | Update data |
| `DELETE` | Remove data |

</div>
<div>

| Status | Meaning |
|---|---|
| `200`/`201` | OK / Created |
| `400` | Bad request |
| `401`/`403` | Unauthenticated/forbidden |
| `404` | Not found |
| `500` | Server's fault |

</div>
</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · The requests library</span>

## Calling an API from Python

```python
import requests

response = requests.get("https://api.github.com/users/torvalds")
print(response.status_code)      # 200
data = response.json()           # parses the JSON body into a dict
print(data["name"])              # Linus Torvalds
```

`response.json()` does what `json.loads()` did manually in Week 2. The `requests` library handles the parsing for you.

--

<!-- .slide: class="w3b-dark" -->
### Query parameters and headers

```python
response = requests.get(
    "https://api.github.com/search/users",
    params={"q": "ada", "per_page": 5},
    headers={"Accept": "application/vnd.github+json"},
)
# equivalent to:
# https://api.github.com/search/users?q=ada&per_page=5
```

`params=` builds the query string for you, correctly encoded, instead of you concatenating `?q=ada&per_page=5` by hand and getting a special character wrong eventually. `headers=` sets any header the API expects, most commonly `Authorization` once auth enters the picture in Week 8.

--

<!-- .slide: class="w3b-light" -->
### Sending data with POST

```python
response = requests.post(
    "https://api.example.com/leads",
    json={"address": "ada@example.com", "source": "crawl"},
    timeout=5,
)
```

`json=` does two things at once: serializes your dict to a JSON string, and sets `Content-Type: application/json` automatically. `timeout=` isn't optional in anything you deploy, without it, a hung server on the other end can freeze your code indefinitely.

--

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Handling failure</span>

## APIs fail. Plan for it

```python
import requests

try:
    response = requests.get("https://api.github.com/users/doesnotexist123456")
    response.raise_for_status()      # raises an exception on 4xx/5xx
    print(response.json())
except requests.exceptions.HTTPError as e:
    print(f"Request failed: {e}")
except requests.exceptions.ConnectionError:
    print("Couldn't reach the server.")
```

This is Week 2's try/except applied to the network. The exact pattern you'll lean on once your own APIs are calling other services.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">04 · Postman</span>

## Testing APIs without writing a client

- New Request, pick a method (GET, POST, etc.), paste the URL
- Body tab, raw, JSON, for POST/PUT payloads
- Headers tab, set `Content-Type: application/json`, auth tokens
- Save into a Collection so you or teammates can re-run it later

<div class="w3b-callout">Every API you build from Week 6 onward gets tested in Postman before it's considered "working." Get comfortable with it now.</div>

--

<!-- .slide: class="w3b-light" -->
### Environment variables in Postman

Instead of pasting `https://api.example.com` into every request, save it once as a variable, `{{base_url}}`, in a Postman Environment. Switch between a local server and a deployed one by swapping the environment, not editing 15 requests by hand. This starts mattering the moment you have both a `localhost:8000` version and a live Render URL, from Week 10 onward.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Saturday's project</span>

## Pair up: consume a public API

Pick a free public API. GitHub's, a weather API, or similar, something with no auth-key hassle for this exercise. In pairs, build a small script that:

1. Sends a GET request with `requests`
2. Handles a failed request without crashing
3. Parses the JSON response and prints 3 to 5 specific fields
4. Wraps the fetch logic in a function that returns a dict
5. Is tested once by hand in Postman before writing the Python code

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Classes bundle data and behavior. This is how Django models work. Composition ("has-a") is often the safer choice over inheritance ("is-a") when you're unsure.
- `super()` extends a parent class instead of duplicating its logic. `isinstance()` respects inheritance, exact `type()` checks don't.
- `__str__`, `__repr__`, `__eq__`, and `__lt__` control how your objects print, compare, and sort in Python's hands.
- HTTP is request then response. Know your status codes cold, and that `GET`/`PUT`/`DELETE` are meant to be idempotent, `POST` isn't.
- `requests.get(...).json()` is the pattern you'll use constantly. `timeout=` is not optional in real code.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 3 piece: a real class for a real lead

`looks_like_email()` from Week 1 was a plain function. Model a lead properly now.

```python
class EmailLead:
    def __init__(self, address, source_url):
        self.address = address
        self.source_url = source_url
        self.domain = address.split("@")[-1].lower()
        self.verified = None
    def __str__(self):
        return f"{self.address} (from {self.source_url})"
    def __eq__(self, other):
        return self.address.lower() == other.address.lower()
```

`__eq__` matters: the same address found on two pages should count as one lead.

--

<!-- .slide: class="w3b-violet" -->
### One new tool: basic regex

Week 1's string-splitting approach can't pull an email out of a full paragraph of HTML. That needs pattern matching.

```python
import re

EMAIL_PATTERN = re.compile(r"[\w.+-]+@[\w-]+\.[a-zA-Z]{2,}")

text = "Contact us at hello@example.com or press@example.com for more."
found = EMAIL_PATTERN.findall(text)
print(found)   # ['hello@example.com', 'press@example.com']
```

This is the only piece of regex you need for now: one pattern, one method. We're not teaching regex as a topic this cohort, just borrowing this one tool because the job needs it.

--

<!-- .slide: class="w3b-violet" -->
### Fetching and extracting, end to end

```python
import requests

def find_emails_on_page(url):
    try:
        response = requests.get(url, timeout=5)
        response.raise_for_status()
    except requests.exceptions.RequestException:
        return []   # page unreachable, treat as zero leads, don't crash the crawl

    addresses = EMAIL_PATTERN.findall(response.text)
    return [EmailLead(addr, url) for addr in addresses]
```

Same `try/except` pattern from this week's slides on handling failure. A single unreachable page should never take down a crawl of a hundred pages.

--

<!-- .slide: class="w3b-violet" -->
### Deduplicating leads using `__eq__`

```python
def merge_leads(existing_leads, new_leads):
    for lead in new_leads:
        if lead not in existing_leads:   # uses __eq__ under the hood
            existing_leads.append(lead)
    return existing_leads
```

`lead not in existing_leads` works specifically because `EmailLead` defines `__eq__`. Without it, Python would compare by memory identity, and the same email address found twice would be treated as two different leads, silently defeating the entire point of this class.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Next week</span>

## Week 4: Django Fundamentals I

Setting up Django projects and apps. URLs, views, templates. Models and migrations. Django admin panel. Saturday: build CRUD for a "Student Records" app.

<div class="w3b-callout win">Everything from Weeks 1 to 3, functions, classes, JSON, HTTP, comes together starting Thursday.</div>
