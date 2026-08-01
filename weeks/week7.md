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
2. Advanced serializers: nested, custom, and writable fields
3. Generic views, an alternative to ViewSets
4. Exception handling and error responses
5. Saturday: build a basic REST API for tasks or notes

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

--

<!-- .slide: class="w3b-light" -->
### Reading the version inside a view

```python
class StudentViewSet(viewsets.ModelViewSet):
    def list(self, request, *args, **kwargs):
        if request.version == "v2":
            # a different response shape for newer clients
            pass
        return super().list(request, *args, **kwargs)
```

`request.version` is available anywhere a view runs, once `URLPathVersioning` is configured. Most projects don't need branching logic like this often, but it's the mechanism when a v2 client genuinely needs different behavior than v1, without duplicating the entire view.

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

--

<!-- .slide: class="w3b-dark" -->
### Why nested writes need extra work

```python
class StudentSerializer(serializers.ModelSerializer):
    courses = CourseSerializer(many=True)   # no read_only this time

    def create(self, validated_data):
        courses_data = validated_data.pop("courses")
        student = Student.objects.create(**validated_data)
        for course_data in courses_data:
            Course.objects.create(student=student, **course_data)
        return student
```

DRF doesn't know how to save nested data automatically, unlike reading it. The moment a nested serializer isn't `read_only`, you're responsible for overriding `create()` (and usually `update()`) yourself. This is exactly why most nested serializers you'll write stay read-only, it's simpler, and the write side usually happens through the child's own dedicated endpoint instead.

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

--

<!-- .slide: class="w3b-light" -->
### `source=`, renaming and reaching across relationships

```python
class StudentSerializer(serializers.ModelSerializer):
    full_name = serializers.CharField(source="name")            # rename in output
    school_name = serializers.CharField(source="school.name")     # reach through a relation

    class Meta:
        model = Student
        fields = ["id", "full_name", "school_name"]
```

`source=` points a serializer field at a different attribute name, or even follows a relationship with dot notation. Useful when your API's field names shouldn't have to match your database column names exactly, a common situation once an API has external consumers who expect a specific shape.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Generic views, an alternative to ViewSets</span>

## When you don't want the full CRUD set

```python
from rest_framework import generics

class StudentListView(generics.ListCreateAPIView):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

class StudentDetailView(generics.RetrieveUpdateDestroyAPIView):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
```

`ModelViewSet` bundles all five operations into one class, sometimes more than you need, a read-only endpoint doesn't need create or delete. Generic views give you exactly the operations named, nothing extra.

---

<!-- .slide: class="w3b-light" -->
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

<!-- .slide: class="w3b-dark" -->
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
- Nested serializers embed related objects, read-only by default. Writable nesting needs a manual `create()`, so most projects avoid it.
- `source=` renames a field or reaches across a relationship without changing your model. Generic views give you exactly the CRUD operations you need, not always all five.
- DRF handles validation errors for you. Your own exceptions need a custom handler, or they leak a traceback. A deliberate status code, like 502, communicates more than a generic 500.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 8: Authentication & Authorization

Token-based and JWT authentication. Permissions and role-based access control. Securing endpoints and data. Saturday: add auth to your API project, tested in Postman.

<div class="w3b-callout warn">Right now, anyone can hit every endpoint you've built. That changes next week.</div>
