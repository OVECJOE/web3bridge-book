<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 7
## Django REST Framework II

Tue & Thu, 7-9 PM

Note:
Less new syntax this week, more judgment: how to structure a response when things aren't a simple flat model, and how to fail predictably instead of leaking a stack trace to a client.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 6

Serializers, ViewSets, routers, pagination, and filtering. Your Student Records app should now be a working API at `/api/students/`, not just server-rendered pages.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. API versioning
2. Advanced serializers: nested and custom fields
3. Exception handling and error responses
4. Saturday: build a basic REST API for tasks or notes

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · API versioning</span>

## Your API will change. Plan for it now, not during a breaking change

```python
# settings.py
REST_FRAMEWORK = {
    "DEFAULT_VERSIONING_CLASS": "rest_framework.versioning.URLPathVersioning",
}

# urls.py
urlpatterns = [
    path("api/v1/", include("students.urls")),
]
```

`/api/v1/students/` today means you can ship `/api/v2/students/` later with a different shape, without breaking whatever already depends on v1. Skipping this is fine for a class project. It's a real problem the first time an actual client depends on your API.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Nested serializers</span>

## When one object contains another

```python
class CourseSerializer(serializers.ModelSerializer):
    class Meta:
        model = Course
        fields = ["id", "title"]

class StudentSerializer(serializers.ModelSerializer):
    courses = CourseSerializer(many=True, read_only=True)

    class Meta:
        model = Student
        fields = ["id", "name", "email", "courses"]
```

A student's response now includes their full course objects, not just IDs. `many=True` because it's a list of related objects. `read_only=True` because creating courses through the student endpoint isn't what this is for.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Custom fields</span>

## Computing a value that isn't a column

```python
class StudentSerializer(serializers.ModelSerializer):
    days_enrolled = serializers.SerializerMethodField()

    class Meta:
        model = Student
        fields = ["id", "name", "days_enrolled"]

    def get_days_enrolled(self, obj):
        from django.utils import timezone
        return (timezone.now().date() - obj.date_enrolled).days
```

`SerializerMethodField` runs a method you write, not a database lookup. Use it for anything computed rather than stored.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · What happens when a request fails</span>

## DRF's default error shape

```
POST /api/students/
{"name": "Ada"}   # missing required "email"

HTTP 400 Bad Request
{"email": ["This field is required."]}
```

DRF already does this for validation errors, for free, from your serializer's own field definitions. The problem is everything DRF doesn't catch by default: your own business logic raising a plain Python exception.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Custom exception handling</span>

## Turning a crash into a clean response

```python
# students/exceptions.py
from rest_framework.views import exception_handler
from rest_framework.response import Response

def custom_exception_handler(exc, context):
    response = exception_handler(exc, context)
    if response is not None:
        return response
    return Response({"error": "Something went wrong. Try again shortly."}, status=500)
```

Without this, an unhandled exception can leak a full Python traceback to whoever called your API. A real information disclosure risk, not just an ugly response.

--

<!-- .slide: class="w3b-dark" -->
### Registering it

```python
# settings.py
REST_FRAMEWORK = {
    "EXCEPTION_HANDLER": "students.exceptions.custom_exception_handler",
}
```

One setting, applies globally. Every view in the project now returns this clean shape instead of a raw traceback when something unexpected fails.


Without this, an unhandled exception in a view can leak a full Python traceback to whoever called your API. That's a real information disclosure risk, not just an ugly response.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 7 piece: leads nested under domains

```python
class LeadSerializer(serializers.ModelSerializer):
    class Meta:
        model = Lead
        fields = ["id", "address", "source_url", "is_verified"]
```

--

<!-- .slide: class="w3b-violet" -->
### Nesting it under a domain

```python
class DomainSerializer(serializers.ModelSerializer):
    leads = LeadSerializer(many=True, read_only=True)
    lead_count = serializers.SerializerMethodField()

    class Meta:
        model = Domain
        fields = ["id", "name", "lead_count", "leads"]

    def get_lead_count(self, obj):
        return obj.leads.count()
```

`GET /api/domains/3/` now returns one domain and every lead found on it, plus a computed count, in a single response. One request instead of two.

--

<!-- .slide: class="w3b-violet" -->
### Handling a crawl failure cleanly

A page timing out mid-crawl shouldn't return a raw 500 to whoever triggered the crawl via the API.

```python
class CrawlUnreachableError(Exception):
    pass

def custom_exception_handler(exc, context):
    response = exception_handler(exc, context)
    if response is not None:
        return response
    if isinstance(exc, CrawlUnreachableError):
        return Response({"error": "Target site unreachable."}, status=502)
    return Response({"error": "Unexpected server error."}, status=500)
```

A 502 here is deliberate: it signals "the site you asked me to check failed," not "my server is broken." That distinction matters to whoever's calling this API.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Build a basic REST API for tasks or notes

1. A new Django app, model, serializer, and ViewSet, similar shape to Week 6
2. At least one nested or computed field
3. A custom exception handler registered in settings
4. Versioned under `/api/v1/`
5. Tested by hand in Postman, including at least one deliberate error case

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Version your API from day one. Retrofitting `/v1/` later is painful.
- Nested serializers embed related objects. `SerializerMethodField` computes values that aren't columns.
- DRF handles validation errors for you. Your own exceptions need a custom handler, or they leak a traceback.
- A deliberate status code, like 502 for an unreachable dependency, communicates more than a generic 500.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 8: Authentication & Authorization

Token-based and JWT authentication. Permissions and role-based access control. Securing endpoints and data. Saturday: add auth to your API project, tested in Postman.

<div class="w3b-callout warn">Right now, anyone can hit every endpoint you've built. That changes next week.</div>
