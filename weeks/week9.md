<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 9
## PostgreSQL Integration

Tue & Thu, 7-9 PM

Note:
SQLite has been quietly doing its job since Week 4 and most people haven't thought about it once. This week makes the database itself visible for the first time.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 8

JWT authentication, permission classes, and object-level permissions. Your API should now reject unauthenticated requests and enforce at least one role-based rule.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Installing and connecting to Postgres, locally and via Docker
2. Relationships: foreign keys, many-to-many, and constraints
3. Aggregation and writing efficient queries
4. Saturday: migrate your API project from SQLite to Postgres

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Why Postgres, why now</span>

## SQLite was never meant for this

SQLite is a single file on disk. Great for development, genuinely risky in production: it handles concurrent writes poorly, and "the database" is one file that has to live somewhere durable. Postgres is a real server process, built for multiple connections, real concurrency, and the kind of load an actual deployed API sees.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Running Postgres via Docker</span>

## No local install needed

```bash
docker run --name campus-db \
  -e POSTGRES_USER=campus \
  -e POSTGRES_PASSWORD=devpassword \
  -e POSTGRES_DB=campus_backend \
  -p 5432:5432 \
  -d postgres:16
```

One container, one command, a running Postgres server on `localhost:5432`. This is the same image you'll eventually deploy with in Week 10, so getting comfortable with it now pays off directly.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Connecting Django to it</span>

## Swapping the database backend

```bash
pip install psycopg2-binary
```

```python
# settings.py
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": "campus_backend",
        "USER": "campus",
        "PASSWORD": "devpassword",
        "HOST": "localhost",
        "PORT": "5432",
    }
}
```

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · One more command</span>

## Same migrate command, new database

```bash
python manage.py migrate
```

Same command as every week so far. Django's ORM abstracts the actual database engine, that's the entire point of using an ORM instead of hand-written SQL.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Foreign keys</span>

## Modeling a real relationship

```python
class Course(models.Model):
    title = models.CharField(max_length=200)

class Enrollment(models.Model):
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    enrolled_on = models.DateField(auto_now_add=True)
```

`on_delete=models.CASCADE` means deleting a student deletes their enrollments too. `on_delete=models.PROTECT` would refuse the delete instead. This choice is a real design decision, not boilerplate, think about which one is correct for your data before copying either.

--

<!-- .slide: class="w3b-dark" -->
### The other `on_delete` options, and `related_name`

```python
class Enrollment(models.Model):
    student = models.ForeignKey(
        Student, on_delete=models.SET_NULL, null=True, related_name="enrollments"
    )
```

`SET_NULL` keeps the enrollment record but clears the reference, useful when you want history to survive even after the student is removed, and requires `null=True` on the field. `related_name="enrollments"` is what lets you write `student.enrollments.all()` instead of Django's clunkier default, `student.enrollment_set.all()`.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Many-to-many</span>

## When Django can skip the join table for you

```python
class Course(models.Model):
    title = models.CharField(max_length=200)
    students = models.ManyToManyField(Student, related_name="courses")
```

```python
ada.courses.add(python_101)
python_101.students.all()   # every student in this course
ada.courses.all()           # every course this student is in
```

Django creates the join table automatically. Reach for an explicit `Enrollment` model instead, like the previous slide, the moment the relationship itself needs extra data, like an enrollment date or a grade.

--

<!-- .slide: class="w3b-light" -->
### `through=`, the bridge between the two

```python
class Course(models.Model):
    title = models.CharField(max_length=200)
    students = models.ManyToManyField(Student, through="Enrollment")

class Enrollment(models.Model):
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)
    grade = models.CharField(max_length=2, blank=True)   # extra data, lives on the join
```

`through=` tells Django "use my own model as the join table, not an automatic one." You get the convenience of `course.students.all()` from a plain `ManyToManyField`, while `grade` and `enrolled_on` still have somewhere to live. This is the pattern once a many-to-many relationship needs its own data.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Constraints</span>

## Making the database enforce your rules

```python
class Enrollment(models.Model):
    student = models.ForeignKey(Student, on_delete=models.CASCADE)
    course = models.ForeignKey(Course, on_delete=models.CASCADE)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["student", "course"], name="unique_enrollment")
        ]
```

This makes double-enrollment impossible at the database level, not just something view code checks. A constraint holds even if someone edits the data directly, outside Django entirely.

--

<!-- .slide: class="w3b-dark" -->
### `CheckConstraint`, validating a value's shape

```python
class Course(models.Model):
    credit_hours = models.IntegerField()

    class Meta:
        constraints = [
            models.CheckConstraint(check=models.Q(credit_hours__gt=0), name="positive_credits")
        ]
```

`UniqueConstraint` stops duplicates. `CheckConstraint` enforces a condition on a single row, here, credit hours must be greater than zero. Same principle as before: the rule lives in the database, not just in a form's `clean()` method, so it holds no matter how the row gets written.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Aggregation</span>

## Asking the database to do the counting

```python
from django.db.models import Count, Avg

Student.objects.count()                                    # total rows
Course.objects.annotate(student_count=Count("students"))     # count per course
Enrollment.objects.aggregate(Avg("grade_points"))              # one summary value
```

`.count()` on a QuerySet returns a single number. `.annotate()` adds a computed value *per row* in the results, a count of students for each course. `.aggregate()` computes one summary value across the whole QuerySet. Doing any of this counting in a Python loop instead is both slower and more code.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Efficient queries</span>

## The N+1 problem, and how to avoid it

```python
# Bad: one query per student, N+1 total
for student in Student.objects.all():
    print(student.courses.count())

# Good: one query, fetched up front
students = Student.objects.prefetch_related("courses")
for student in students:
    print(student.courses.count())
```

`select_related` for foreign keys, `prefetch_related` for many-to-many and reverse foreign keys. Both exist for exactly one reason: turning N+1 queries into a fixed, small number.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 9 piece: a real Domain-Lead schema

```python
class Domain(models.Model):
    name = models.CharField(max_length=255, unique=True)
    last_crawled = models.DateTimeField(null=True, blank=True)

class Lead(models.Model):
    domain = models.ForeignKey(Domain, on_delete=models.CASCADE, related_name="leads")
    address = models.EmailField()
    source_url = models.URLField()
    is_verified = models.BooleanField(null=True)

    class Meta:
        constraints = [
            models.UniqueConstraint(fields=["domain", "address"], name="unique_lead_per_domain")
        ]
```

--

<!-- .slide: class="w3b-violet" -->
### The same one idea, a third time

The unique constraint does the deduplication work that `set()` did in Week 2, and `__eq__` did in Week 3. Except now it holds even if two crawl runs write to the same table at the same time.

Same idea, three different tools, applied at the layer where each one actually belongs: a `set` in memory, a magic method in Python, a constraint in the database itself.

--

<!-- .slide: class="w3b-violet" -->
### Querying it efficiently

```python
# Every domain with its lead count, one query
Domain.objects.annotate(lead_count=models.Count("leads"))

# Every unverified lead, with its domain preloaded
Lead.objects.filter(is_verified__isnull=True).select_related("domain")
```

`select_related` here because `domain` is a foreign key. This is the N+1 fix from earlier in this deck, applied directly to LeadScout's own schema.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Migrate your API project from SQLite to Postgres

1. Postgres running via Docker, connected in `settings.py`
2. `python manage.py migrate` runs clean against the new database
3. At least one foreign key relationship with a `UniqueConstraint`
4. One query rewritten to use `select_related` or `prefetch_related`
5. Existing API endpoints from Weeks 6-8 still working against the new database

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- SQLite is fine for development. Postgres is what you deploy with.
- `ForeignKey` for one-to-many, `ManyToManyField` when Django should manage the join table, `through=` the moment that relationship needs its own data.
- `UniqueConstraint` and `CheckConstraint` both live in the database, not just in view-level checks. They hold regardless of how the data gets written.
- `.annotate()` and `.aggregate()` push counting and summarizing into the database, faster than a Python loop.
- `select_related` and `prefetch_related` exist to kill N+1 queries. Reach for them the moment you loop over a queryset and touch a related field.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 10: Deployment Basics

Dockerizing a Django app. Environment variables and settings management. Deploying to Render or Railway with Postgres. Saturday: deploy your API project to a live URL.

<div class="w3b-callout win">Everything you've built since Week 4 goes live next week. A URL you can actually share.</div>
