<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 11
## Testing & Documentation

Tue & Thu, 7-9 PM

Note:
Least glamorous week in the cohort, and also the one that separates a project from a portfolio piece. Frame it that way: untested code is a draft, not a finished thing.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 10

Docker, environment variables, and a live deployment on Render or Railway. Your API project should be running on a real URL, backed by managed Postgres.

<div class="w3b-callout warn">Nothing you've built so far has a single automated test. That's normal at this stage, and it changes this week.</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Unit testing with pytest, fixtures, and parametrized tests
2. API testing in DRF
3. Generating OpenAPI and Swagger docs
4. Saturday: write and publish API docs for your deployed project

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Why tests, specifically now</span>

## You've been testing by hand since Week 4

Every time you clicked through the admin panel or hit an endpoint in Postman to check it worked, that was a manual test. It worked, and it doesn't scale. A test suite runs the same checks in seconds, every time you change anything, without you remembering to re-click through five pages by hand.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · pytest basics</span>

## A test is a function that asserts something

```bash
pip install pytest pytest-django
```

```python
# tests/test_utils.py
def add(a, b):
    return a + b

def test_add_positive_numbers():
    assert add(2, 3) == 5
```

Run it with `pytest` from the project root. `assert` is the entire mechanism: true passes silently, false shows what was expected versus what happened.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Testing Django models</span>

## pytest-django adds one thing: database access

```python
# pytest.ini
[pytest]
DJANGO_SETTINGS_MODULE = campus_backend.settings
```

--

<!-- .slide: class="w3b-dark" -->
### Writing a model test

```python
# students/tests/test_models.py
import pytest
from students.models import Student

@pytest.mark.django_db
def test_student_str_returns_name():
    student = Student.objects.create(name="Ada", email="ada@example.com")
    assert str(student) == "Ada"
```

`@pytest.mark.django_db` gives the test a real, temporary database. Without it, any test touching `.objects` fails immediately, on purpose.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Fixtures</span>

## Reusable setup, without copy-pasting it into every test

```python
# students/tests/conftest.py
import pytest
from students.models import Student

@pytest.fixture
def sample_student(db):
    return Student.objects.create(name="Ada", email="ada@example.com")

def test_student_is_active_by_default(sample_student):
    assert sample_student.is_active is True
```

A fixture runs automatically when a test names it as a parameter. Define setup once in `conftest.py`, every test in that folder can reuse it, no manual `create()` repeated everywhere.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Parametrized tests</span>

## One test function, several cases

```python
import pytest

@pytest.mark.parametrize("email,expected", [
    ("ada@example.com", True),
    ("not-an-email", False),
    ("missing-at-sign.com", False),
])
def test_looks_like_email(email, expected):
    assert looks_like_email(email) == expected
```

Without `@pytest.mark.parametrize`, testing three cases means three nearly-identical functions. With it, pytest runs the same test body three times, once per tuple, and reports each case's pass or fail separately. This is exactly the right tool for `looks_like_email()` from Week 1, several inputs, one rule being checked.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Testing DRF endpoints</span>

## Hitting your API the way a client would

```python
# students/tests/test_api.py
import pytest
from rest_framework.test import APIClient

@pytest.mark.django_db
def test_create_student():
    client = APIClient()
    response = client.post("/api/students/", {"name": "Tunde", "email": "tunde@example.com"})
    assert response.status_code == 201
    assert response.data["name"] == "Tunde"
```

`APIClient` is a fake HTTP client built for this. No live server needed, it talks to your Django app in-process.

--

<!-- .slide: class="w3b-dark" -->
### Testing update and delete too

```python
@pytest.mark.django_db
def test_update_student(sample_student):
    client = APIClient()
    response = client.patch(f"/api/students/{sample_student.pk}/", {"name": "Adaeze"})
    assert response.status_code == 200
    sample_student.refresh_from_db()
    assert sample_student.name == "Adaeze"
```

`refresh_from_db()` re-fetches the object from the database, since the Python object in memory doesn't update itself just because the API call changed the row. Skipping this is a common false-positive, the test passes even when the update secretly failed, because you're checking the stale in-memory value.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Testing auth-protected endpoints</span>

## Proving both the lock and the key work

```python
@pytest.mark.django_db
def test_list_requires_auth():
    client = APIClient()
    response = client.get("/api/students/")
    assert response.status_code == 401
```

--

<!-- .slide: class="w3b-dark" -->
### And that the key actually works

```python
@pytest.mark.django_db
def test_list_works_when_authenticated(django_user_model):
    user = django_user_model.objects.create_user("ada", password="pass123")
    client = APIClient()
    client.force_authenticate(user=user)
    response = client.get("/api/students/")
    assert response.status_code == 200
```

Two tests, not one. Confirming access is blocked matters as much as confirming it's granted. A permission class with a typo can silently let everyone through.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · How much to test</span>

## Coverage as a signal, not a target

```bash
pip install pytest-cov
pytest --cov=students
```

Coverage tells you what percentage of your code ran during the test suite, useful for spotting an entire untested file, not something to chase to 100%. A test that asserts nothing meaningful just to inflate the number is worse than no test at all, it adds false confidence.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Generating docs from code</span>

## OpenAPI schema, without hand-writing it

```bash
pip install drf-spectacular
```

```python
# settings.py
INSTALLED_APPS += ["drf_spectacular"]
REST_FRAMEWORK = {
    "DEFAULT_SCHEMA_CLASS": "drf_spectacular.openapi.AutoSchema",
}
```

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Generating docs, continued</span>

## Wiring up the docs URL

```python
# urls.py
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

urlpatterns += [
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path("api/docs/", SpectacularSwaggerView.as_view(url_name="schema")),
]
```

The schema generates from your serializers and views directly. Change a field, the docs update on the next request. No separate document to forget to update.

--

<!-- .slide: class="w3b-light" -->
### Making the generated docs actually useful

```python
class StudentViewSet(viewsets.ModelViewSet):
    """
    Manage student records.

    list: Returns all students, paginated.
    create: Add a new student. Requires staff access.
    """
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
```

drf-spectacular reads docstrings directly off your ViewSet and turns them into the descriptions shown in Swagger. A bare auto-generated field list is technically documentation, a docstring explaining *why* `create` needs staff access is what actually helps someone using your API for the first time.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · What Swagger gives you</span>

## A browsable, testable API reference

Visit `/api/docs/`. Every endpoint, every field, every required permission, laid out and clickable. Anyone, a mentor, a teammate, a future employer looking at your GitHub, can try your API without reading your source code first.

<div class="w3b-callout">This is the same tool you installed in Week 0, on the other side now. Then it was for testing someone else's API. Now it documents yours.</div>

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 11 piece: testing the crawl logic

Testing anything that touches the real internet is a trap. Mock it instead.

```python
# leadscout/tests/test_crawler.py
from unittest.mock import patch, Mock
from leadscout.crawler import find_emails_on_page

@patch("leadscout.crawler.requests.get")
def test_find_emails_extracts_addresses(mock_get):
    mock_get.return_value = Mock(status_code=200, text="Contact hello@example.com for details.")
    mock_get.return_value.raise_for_status = Mock()
    leads = find_emails_on_page("https://example.com")
    assert leads[0].address == "hello@example.com"
```

`mock_get` stands in for `requests.get`. No real HTTP request happens, and you can reproduce responses that would otherwise be slow or unreliable, like a timeout.

--

<!-- .slide: class="w3b-violet" -->
### Parametrizing the syntax check from Week 1

```python
@pytest.mark.parametrize("email,expected", [
    ("ada@example.com", True),
    ("no-at-sign.com", False),
    ("two@at@signs.com", False),
    ("missing-domain@", False),
])
def test_looks_like_email(email, expected):
    assert looks_like_email(email) == expected
```

Four cases, one test function. This is exactly the kind of function `looks_like_email()` is, worth revisiting now that you have a tool built specifically for testing several inputs against one rule.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Write and publish API docs for your deployed project

1. At least 5 tests covering models and endpoints, including one auth-rejection test
2. At least one test using a fixture, and one using `@pytest.mark.parametrize`
3. `pytest` runs clean, all passing, against your Week 9-10 Postgres setup
4. `drf-spectacular` installed and wired up, with docstrings on at least 2 ViewSets
5. `/api/docs/` live and browsable on your deployed URL, not just localhost

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- A test is an assertion. pytest just runs a lot of them and tells you which failed.
- `@pytest.mark.django_db` gives a test a real, disposable database. Fixtures remove repeated setup, `@pytest.mark.parametrize` removes repeated test bodies.
- Test both sides of a permission check: that access is granted correctly, and that it's denied correctly.
- Mock external calls, HTTP requests, SMTP, anything leaving your process, in tests. Real network calls in a test suite are slow and unreliable by nature.
- Generated docs stay honest because they're generated from the same code that runs. A docstring on a ViewSet is what turns an auto-generated field list into documentation someone can actually use.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 12: Performance & Background Tasks

Query optimization, deeper. Caching with Redis. An introduction to Celery for background jobs. Saturday: add async email notifications to your API project.

<div class="w3b-callout win">This is where LeadScout's verification logic actually gets written. Everything so far has been the scaffolding around it.</div>
