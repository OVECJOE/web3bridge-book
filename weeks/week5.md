<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 5
## Django Fundamentals II & Eviction Test

Tue & Thu, 7-9 PM

Note:
Highest-stress week so far. Be direct about the eviction format early so nobody spends the session anxious about the unknown instead of learning. Then teach normally.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 4

Django projects and apps, URLs, views, templates, models, migrations, and the admin panel. Your Student Records CRUD app should be working end to end: list, detail, admin add/edit.

<div class="w3b-callout warn">If your Week 4 project doesn't run cleanly right now, fix it before Tuesday. The eviction test assumes this foundation works.</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. The Eviction Test: format, rules, submission
2. QuerySets and ORM filters
3. Forms and validation
4. Static and media files
5. Saturday: extend your Student Records app with everything above

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">The Eviction Test</span>

## What it actually is

A timed CRUD project. You get a spec, a clock, and a GitHub repo. When time is up, you push what you have and submit the link. No extensions for "almost done."

<div class="w3b-callout warn">This is not designed to be finished by everyone. It's designed to show mentors exactly where you are, honestly, right now.</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">The Eviction Test</span>

## Format and rules

- Time limit announced at the start of the session, not before
- A new Django app, model, and CRUD views, similar shape to Week 4's project but a different domain
- Git commits expected throughout, not one commit at the end
- Submission is a GitHub repo link, posted before the clock hits zero
- Open internet, open docs, open notes. Closed collaboration: this one is solo.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">The Eviction Test</span>

## What mentors are actually looking for

<div class="w3b-callout">Working CRUD beats elegant CRUD. A list view and a working "add" form beat a beautifully styled page that crashes on submit.</div>

Commit history matters almost as much as the final state. A repo with one commit at minute 118 tells mentors you panicked instead of working the problem. Commit as you go.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · QuerySets</span>

## Talking to the database without writing SQL

```python
Student.objects.all()                     # every row
Student.objects.get(pk=7)                  # exactly one, or raises an error
Student.objects.filter(is_active=True)     # a subset, as a QuerySet
Student.objects.filter(is_active=True).count()
```

`.get()` raises `DoesNotExist` if nothing matches, and `MultipleObjectsReturned` if more than one does. Use `.filter().first()` when "zero or one" is a normal outcome, not an error.

--

<!-- .slide: class="w3b-dark" -->
### Bulk updates, deletes, and existence checks

```python
Student.objects.filter(is_active=False).delete()             # deletes every match
Student.objects.filter(year="1").update(is_active=True)        # updates every match, no loop
Student.objects.filter(email="ada@example.com").exists()         # True/False, no data fetched
```

`.update()` on a QuerySet changes every matching row in one SQL statement, dramatically faster than looping and calling `.save()` on each object individually. `.exists()` is cheaper than `.count() > 0` or fetching the object, it asks the database a yes/no question instead of returning data.

--

<!-- .slide: class="w3b-light" -->
### `.values()` and `.values_list()`

```python
Student.objects.values("name", "email")
# [{'name': 'Ada', 'email': 'ada@example.com'}, ...], dicts, not model instances

Student.objects.values_list("email", flat=True)
# ['ada@example.com', 'tunde@example.com', ...], a flat list
```

When you only need specific fields, not full model instances, `.values()` and `.values_list()` skip building Python objects for data you'd immediately discard anyway. `flat=True` only works when you're asking for exactly one field.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Field lookups</span>

## Filtering by more than exact match

```python
Student.objects.filter(name__icontains="ada")       # case-insensitive contains
Student.objects.filter(date_enrolled__gte="2024-01-01")
Student.objects.filter(email__endswith="@web3bridge.dev")
Student.objects.exclude(is_active=False)
```

The double underscore is a lookup, not a typo. `field__lookup=value`. `icontains`, `gte`, `lte`, `startswith`, and `endswith` cover most of what you'll need this cohort.

--

<!-- .slide: class="w3b-dark" -->
### More lookups worth knowing

```python
Student.objects.filter(year__in=["1", "2"])            # matches either value
Student.objects.filter(date_enrolled__range=("2024-01-01", "2024-12-31"))
Student.objects.filter(photo__isnull=True)                # explicit null check
Student.objects.filter(name__iexact="ada")                  # case-insensitive exact match
```

`__in` beats chaining several `Q(field=x) | Q(field=y)` calls for the same field. `__isnull=True` is the correct way to check for `NULL`, not `field=None`, which doesn't translate to SQL the way you'd expect.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Chaining and ordering</span>

## QuerySets are lazy, and that's the point

```python
students = (
    Student.objects
    .filter(is_active=True)
    .exclude(email__endswith="@test.com")
    .order_by("-date_enrolled")
)
```

Nothing hits the database until you actually use the result, like looping over it or calling `list()`. Chain filters freely, Django builds one SQL query from the whole chain.

--

<!-- .slide: class="w3b-light" -->
### `.distinct()` and why duplicates sneak in

```python
Student.objects.filter(courses__title__icontains="python").distinct()
```

Filtering across a many-to-many relationship (Week 9 covers these properly) can return the same student once per matching course, three Python courses means the same student appears three times. `.distinct()` removes the duplicates. You won't need this every query, but the first time results look "duplicated" for no obvious reason, this is usually why.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Q objects</span>

## When AND isn't enough

```python
from django.db.models import Q

Student.objects.filter(
    Q(name__icontains="ada") | Q(email__icontains="ada")
)
```

Chaining `.filter()` calls always means AND. For OR logic, or anything more complex, `Q` objects are the tool. You'll reach for this the first time a search box needs to check two fields at once.

--

<!-- .slide: class="w3b-dark" -->
### Combining and negating Q objects

```python
Student.objects.filter(
    Q(is_active=True) & (Q(year="1") | Q(year="2"))
)

Student.objects.filter(~Q(email__endswith="@test.com"))   # NOT, negation
```

`Q` objects combine with `&`, `|`, and `~` the same way booleans do, and parentheses control precedence exactly like in ordinary Python expressions. `~Q(...)` is the `Q`-object equivalent of `.exclude()`, useful specifically when the negation needs to live inside a larger combined expression.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Forms</span>

## Django's answer to "validate this user input"

```python
# students/forms.py
from django import forms
from .models import Student

class StudentForm(forms.ModelForm):
    class Meta:
        model = Student
        fields = ["name", "email", "is_active"]
```

A `ModelForm` builds form fields directly from your model. Change the model, the form mostly keeps up on its own.

--

<!-- .slide: class="w3b-dark" -->
### Customizing widgets and labels

```python
class StudentForm(forms.ModelForm):
    class Meta:
        model = Student
        fields = ["name", "email", "bio"]
        widgets = {
            "bio": forms.Textarea(attrs={"rows": 4, "placeholder": "Short bio..."}),
        }
        labels = {"name": "Full Name"}
```

A `ModelForm` picks a sensible default widget per field type, `CharField` gets a text input, `TextField` gets a small textarea. Override either when the default doesn't fit, a bio deserves more than one visible row.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Using the form in a view</span>

## The pattern you'll type a hundred times

```python
def student_create(request):
    if request.method == "POST":
        form = StudentForm(request.POST)
        if form.is_valid():
            form.save()
            return redirect("student-list")
    else:
        form = StudentForm()
    return render(request, "students/form.html", {"form": form})
```

GET shows a blank form. POST validates and saves, or re-renders with errors. This exact shape appears in almost every Django CRUD view you'll write.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Custom validation</span>

## Rules your model alone can't express

```python
class StudentForm(forms.ModelForm):
    class Meta:
        model = Student
        fields = ["name", "email", "is_active"]

    def clean_email(self):
        email = self.cleaned_data["email"]
        if not email.endswith((".com", ".org", ".dev")):
            raise forms.ValidationError("Use a standard email domain.")
        return email
```

`clean_<fieldname>` runs automatically during `is_valid()`. This is where business rules live, not in the view, and not in the template.

--

<!-- .slide: class="w3b-light" -->
### Whole-form validation with `clean()`

```python
class EnrollmentForm(forms.ModelForm):
    class Meta:
        model = Enrollment
        fields = ["student", "course", "start_date", "end_date"]

    def clean(self):
        cleaned_data = super().clean()
        start = cleaned_data.get("start_date")
        end = cleaned_data.get("end_date")
        if start and end and start > end:
            raise forms.ValidationError("Start date must be before end date.")
        return cleaned_data
```

`clean_<field>` validates one field in isolation. Plain `clean()` runs after all the individual `clean_<field>` methods and is for rules that compare *multiple* fields against each other, exactly what a single-field method can't do.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Static files</span>

## CSS, JS, and images that don't change per request

```python
# settings.py
STATIC_URL = "static/"
STATICFILES_DIRS = [BASE_DIR / "static"]
```

```html
{% load static %}
<link rel="stylesheet" href="{% static 'css/main.css' %}">
```

Static files are shipped with your code: stylesheets, scripts, your own images. `{% static %}` builds the right URL so this keeps working after deployment, when the actual file path changes.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Media files</span>

## Files your users upload

```python
# settings.py
MEDIA_URL = "media/"
MEDIA_ROOT = BASE_DIR / "media"
```

```python
class Student(models.Model):
    photo = models.ImageField(upload_to="student_photos/", blank=True)
```

Media is user-generated: profile photos, uploaded documents. Different from static files, and handled with different settings. Confusing the two is a common deployment bug later in the cohort.

--

<!-- .slide: class="w3b-dark" -->
### Serving media files locally

```python
# campus_backend/urls.py
from django.conf import settings
from django.conf.urls.static import static

urlpatterns = [
    # ... your existing patterns
]

if settings.DEBUG:
    urlpatterns += static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)
```

Django doesn't serve uploaded files automatically, this snippet is needed in development, only while `DEBUG=True`. Production deployment (Week 10) handles media differently, this specific setup is purely a local convenience.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Extend your Student Records app

1. Add a search feature using `Q` objects across name and email
2. Replace your raw HTML add-form with a proper `ModelForm`
3. Add at least one custom `clean_` validation rule
4. Add a `photo` field with a working upload
5. Style the app with a static CSS file, loaded correctly with `{% static %}`

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- QuerySets are lazy. Chain filters freely, only the final evaluation hits the database. `.update()` and `.delete()` act on every match in one query, no loop needed.
- `Q` objects handle OR logic and negation that chained `.filter()` calls can't express.
- `ModelForm` builds fields from your model. `clean_<field>` validates one field, plain `clean()` validates across several.
- Static files ship with your code. Media files come from users. Different settings, different purpose, and media needs an explicit URL pattern in development.
- The eviction test rewards visible progress and honest commit history over a rushed, undocumented finish.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 5 piece: filtering a growing pile of leads

Once you've crawled more than a handful of pages, "show me everything" stops being useful.

```python
# Leads from one domain, not yet verified
Lead.objects.filter(domain="example.com", is_verified__isnull=True)

# Search across address AND source_url
from django.db.models import Q
Lead.objects.filter(Q(address__icontains="ada") | Q(source_url__icontains="ada"))
```

<div class="w3b-callout">The Eviction Test this week is solo and graded. LeadScout is neither. Don't let one eat time from the other this week.</div>

--

<!-- .slide: class="w3b-violet" -->
### A bulk operation LeadScout actually needs

```python
# Mark every lead from a domain as unverified, e.g. after a bounce report
Lead.objects.filter(domain="oldcompany.com").update(is_verified=False)

# Quick health check before running a fresh crawl
Lead.objects.filter(domain="example.com").exists()
```

`.update()` here does in one query what would otherwise mean fetching every lead, looping in Python, and saving each one individually, a real performance difference once a domain has hundreds of leads.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 6: Django REST Framework I

DRF setup and architecture. Serializers, ViewSets, routers. Pagination, filtering, and ordering. Saturday: convert your Student Records app into API endpoints.

<div class="w3b-callout win">Everything you just built with forms and QuerySets is about to become an API. The logic barely changes, only the output format does.</div>
