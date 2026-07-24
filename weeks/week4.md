<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 4
## Django Fundamentals I

Tue & Thu, 7-9 PM

Note:
This is the week the cohort "becomes real" for most people. They've written scripts, now they're building an actual web app. Expect setup friction, budget extra time for it.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 3

Classes, inheritance, magic methods, HTTP basics, and the `requests` library. You paired up and consumed a public API, tested by hand in Postman first.

<div class="w3b-callout">Django models are classes. Django views often return HTTP responses you built by hand in Week 3. Nothing here is new territory. It's assembly.</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Setting up Django projects and apps
2. URLs, views, and templates
3. Models and migrations
4. Django admin panel
5. Saturday: build CRUD for a "Student Records" web app

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Project setup</span>

## A Django project vs. a Django app

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install django
django-admin startproject campus_backend
cd campus_backend
python manage.py startapp students
```

A project is the whole site: settings, URLs. An app is one feature inside it, like `students`, `courses`, or `payments`. You'll add multiple apps to one project all cohort.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Registering the app</span>

## Django doesn't know your app exists yet

```python
# campus_backend/settings.py
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "students",          # your app, added manually
]
```

Forgetting this line is the number one "why isn't my model showing up" bug this week. Add it the moment you run `startapp`.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Run it</span>

## Verify before writing any code

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000`. That's Django's default "it worked" page. If you see this, your project and app registration are both fine. If not, read the traceback top to bottom. Django's errors usually name the exact file and line.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · URLs</span>

## Every request starts here

```python
# campus_backend/urls.py
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("students/", include("students.urls")),
]
```

`include()` lets each app own its own URL file. This is how a 6-app project stays sane.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · URLs, continued</span>

## Each app owns its own routes

```python
# students/urls.py
from django.urls import path
from . import views

urlpatterns = [
    path("", views.student_list, name="student-list"),
    path("<int:pk>/", views.student_detail, name="student-detail"),
]
```

The project's `urls.py` points to this file with `include()`. Every app in the project follows the same shape: its own `urls.py`, included once from the top.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Views</span>

## Where the actual logic lives

```python
# students/views.py
from django.shortcuts import render, get_object_or_404
from .models import Student

def student_list(request):
    students = Student.objects.all()
    return render(request, "students/list.html", {"students": students})

def student_detail(request, pk):
    student = get_object_or_404(Student, pk=pk)
    return render(request, "students/detail.html", {"student": student})
```

`get_object_or_404` is the idiom. Don't hand-roll a try/except around a missing row. Django already has the pattern.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Templates</span>

## HTML with Python-ish logic inside

```html
<!-- students/templates/students/list.html -->
<h1>Students</h1>
<ul>
  {% for student in students %}
    <li><a href="{% url 'student-detail' student.pk %}">{{ student.name }}</a></li>
  {% empty %}
    <li>No students yet.</li>
  {% endfor %}
</ul>
```

`{{ }}` outputs a value. `{% %}` runs logic. `{% url %}` builds links from the URL name, not a hardcoded path. Rename a route later and every link still works.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Models</span>

## Your database schema, written as a Python class

```python
# students/models.py
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=120)
    email = models.EmailField(unique=True)
    date_enrolled = models.DateField(auto_now_add=True)
    is_active = models.BooleanField(default=True)

    def __str__(self):
        return self.name
```

Recognize `__str__`? Same magic method from Week 3. This is why the admin panel and shell show readable names instead of `<Student object (1)>`.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Migrations</span>

## Turning that class into real database tables

```bash
python manage.py makemigrations
python manage.py migrate
```

`makemigrations` reads your models and writes a migration file describing the schema change. `migrate` actually applies it to the database. Every time you change a model, both commands run, in that order.

<div class="w3b-callout warn">Forgetting `makemigrations` after editing a model is this week's second most common bug. The error will mention a missing column.</div>

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Reading the migration</span>

## What actually got generated

```python
# students/migrations/0001_initial.py
class Migration(migrations.Migration):
    initial = True
    operations = [
        migrations.CreateModel(
            name="Student",
            fields=[
                ("id", models.AutoField(auto_created=True, primary_key=True)),
                ("name", models.CharField(max_length=120)),
                ("email", models.EmailField(unique=True)),
                ("date_enrolled", models.DateField(auto_now_add=True)),
                ("is_active", models.BooleanField(default=True)),
            ],
        ),
    ]
```

You rarely hand-write these. But read one at least once so "migration" stops being a black box.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">04 · Django admin</span>

## A free CRUD interface, almost for nothing

```python
# students/admin.py
from django.contrib import admin
from .models import Student

@admin.register(Student)
class StudentAdmin(admin.ModelAdmin):
    list_display = ("name", "email", "is_active", "date_enrolled")
    search_fields = ("name", "email")
```

```bash
python manage.py createsuperuser
```

Visit `/admin/` and log in. You can now add, edit, and delete students with zero HTML written. This is why Django ships an admin panel: staff-facing CRUD, free.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Build: CRUD for a "Student Records" app

1. `Student` model with at least 4 fields (name, email, course, is_active)
2. Migrations run, superuser created, model registered in admin
3. A list view and template showing all students
4. A detail view and template for one student by ID
5. Working navigation between list and detail pages

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Acceptance criteria</span>

## What "done" looks like

<div class="w3b-callout win">A mentor can add a student via `/admin/`, then immediately see it appear on your `/students/` list page. No restart required.</div>

<div class="w3b-callout warn">Visiting `/students/9999/` (a student that doesn't exist) should show Django's clean 404 page, not an unhandled traceback.</div>

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Project is the whole site. App is one feature. Register every app in `INSTALLED_APPS`.
- URLs to views to templates is the request lifecycle. Trace a bug by walking that order.
- `makemigrations` then `migrate`, every single model change, no exceptions.
- `get_object_or_404` beats a hand-rolled try/except for "not found" logic.
- The admin panel is free CRUD. Register your models early, use it to seed test data.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 4 piece: the same shape, a different domain

Everything you just built for `Student` applies directly. A `Lead` model is structurally identical.

```python
# leadscout/models.py
from django.db import models

class Lead(models.Model):
    address = models.EmailField(unique=True)
    domain = models.CharField(max_length=255)
    source_url = models.URLField()
    date_found = models.DateTimeField(auto_now_add=True)
    is_verified = models.BooleanField(null=True)

    def __str__(self):
        return self.address
```

--

<!-- .slide: class="w3b-violet" -->
### Same admin pattern, too

`unique=True` on `address` does at the database level what `__eq__` did in Python at Week 3.

Register `Lead` in the admin exactly the way you registered `Student`, and you already have a working CRUD interface for every lead your crawler finds. No new concept here, just the same pattern applied to different data.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Next week</span>

## Week 5: Django Fundamentals II & Eviction Test

The Eviction Test: a timed CRUD project, GitHub submission. QuerySets and ORM filters. Forms and validation. Static and media files.

<div class="w3b-callout warn">Come Tuesday with your Week 4 CRUD app working end to end. Week 5 builds directly on it, and the eviction clock doesn't wait for setup issues.</div>
