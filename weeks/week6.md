<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 6
## Django REST Framework I

Tue & Thu, 7-9 PM

Note:
This is the week Django stops rendering HTML and starts speaking JSON. Frame it that way explicitly: same models, same views concept, different output format.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 5

QuerySets, Q objects, forms with custom validation, static and media files, and the Eviction Test. Your Student Records app should have search, a proper ModelForm, and a working photo upload.

<div class="w3b-callout warn">If Week 5 left something broken, fix it before Tuesday. DRF sits directly on top of your existing models and views.</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. DRF setup and architecture
2. Serializers, ViewSets, and routers
3. Pagination, filtering, and ordering
4. Saturday: convert your Student Records app into API endpoints

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Why DRF</span>

## Django gives you HTML. DRF gives you JSON

```bash
pip install djangorestframework
```

```python
# settings.py
INSTALLED_APPS = [
    # ...
    "rest_framework",
]
```

Django Rest Framework is not a replacement for Django. It's a toolkit built on top of it: same models, same URL routing concepts, same ORM. The difference is what a view returns at the end.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Serializers</span>

## Turning a model instance into JSON, and back

```python
# students/serializers.py
from rest_framework import serializers
from .models import Student

class StudentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Student
        fields = ["id", "name", "email", "is_active", "date_enrolled"]
```

A serializer is a `ModelForm` for APIs. It validates incoming data and converts model instances into JSON-safe Python data on the way out.

--

<!-- .slide: class="w3b-dark" -->
### Field-level validation

```python
class StudentSerializer(serializers.ModelSerializer):
    class Meta:
        model = Student
        fields = ["id", "name", "email"]

    def validate_email(self, value):
        if not value.endswith((".com", ".org", ".dev")):
            raise serializers.ValidationError("Use a standard email domain.")
        return value
```

`validate_<fieldname>` is the serializer equivalent of Week 5's `clean_<fieldname>` on forms. Same idea, same naming pattern, DRF was deliberately built to feel familiar once you know Django forms.

--

<!-- .slide: class="w3b-light" -->
### Read-only and write-only fields

```python
class StudentSerializer(serializers.ModelSerializer):
    full_profile_url = serializers.SerializerMethodField(read_only=True)

    class Meta:
        model = Student
        fields = ["id", "name", "email", "password", "full_profile_url"]
        extra_kwargs = {
            "password": {"write_only": True},
        }

    def get_full_profile_url(self, obj):
        return f"/students/{obj.pk}/"
```

`write_only` means a field can be sent in, `password` for instance, but never appears in the response back out. `read_only` is the reverse, present in output, ignored on input. Getting this wrong on a password field is a real, embarrassing security bug, not a style issue.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Using a serializer directly</span>

## Before ViewSets, see what's actually happening

```python
student = Student.objects.get(pk=1)
serializer = StudentSerializer(student)
print(serializer.data)
# {'id': 1, 'name': 'Ada', 'email': 'ada@example.com', ...}
```

```python
serializer = StudentSerializer(data={"name": "Tunde", "email": "tunde@example.com"})
if serializer.is_valid():
    serializer.save()
```

Same `is_valid()` then `save()` shape you saw with forms in Week 5. This is not a coincidence, DRF was designed to feel familiar to anyone who already knows Django forms.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · ViewSets</span>

## One class, every CRUD operation

```python
# students/views.py
from rest_framework import viewsets
from .models import Student
from .serializers import StudentSerializer

class StudentViewSet(viewsets.ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
```

That's the entire view layer. `ModelViewSet` gives you list, create, retrieve, update, and delete, all from two lines. Compare this to Week 4's separate `student_list` and `student_detail` functions.

--

<!-- .slide: class="w3b-dark" -->
### Adding a custom action

```python
from rest_framework.decorators import action
from rest_framework.response import Response

class StudentViewSet(viewsets.ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer

    @action(detail=True, methods=["post"])
    def deactivate(self, request, pk=None):
        student = self.get_object()
        student.is_active = False
        student.save()
        return Response({"status": "deactivated"})
```

`@action` adds an endpoint beyond the standard five. `detail=True` means it operates on one object, generating `POST /api/students/7/deactivate/`. `detail=False` would generate a list-level endpoint instead, like `/api/students/summary/`.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Routers</span>

## Wiring URLs automatically

```python
# students/urls.py
from rest_framework.routers import DefaultRouter
from .views import StudentViewSet

router = DefaultRouter()
router.register("students", StudentViewSet)

urlpatterns = router.urls
```

A router inspects your ViewSet and generates every URL pattern for you: list, detail, create, update, delete. No more hand-writing five `path()` entries per model.

--

<!-- .slide: class="w3b-light" -->
### What the router actually generates

```
GET    /students/           list
POST   /students/           create
GET    /students/{pk}/      retrieve
PUT    /students/{pk}/      update
PATCH  /students/{pk}/      partial update
DELETE /students/{pk}/      destroy
POST   /students/{pk}/deactivate/   your custom @action from the previous slide
```

Worth seeing this table once so "the router handles it" stops being a black box. Every one of these maps to a specific method DRF calls on your ViewSet, `list()`, `create()`, and so on, all provided automatically by `ModelViewSet`.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Pagination</span>

## Don't return 10,000 rows in one response

```python
# settings.py
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.PageNumberPagination",
    "PAGE_SIZE": 20,
}
```

```
GET /api/students/?page=2
```

Set this once, globally, and every ViewSet respects it. A response now includes `count`, `next`, `previous`, and `results`, instead of one enormous array.

--

<!-- .slide: class="w3b-dark" -->
### A different pagination style

```python
# settings.py
REST_FRAMEWORK = {
    "DEFAULT_PAGINATION_CLASS": "rest_framework.pagination.LimitOffsetPagination",
}
```

```
GET /api/students/?limit=10&offset=20
```

`PageNumberPagination` (previous slide) is simplest for a typical paged UI. `LimitOffsetPagination` gives the client finer control, useful when a frontend wants "the next 10 starting from item 20" instead of thinking in page numbers. Pick one per project, not per endpoint, consistency matters more than which one.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Filtering and ordering</span>

## Letting the client shape the query

```bash
pip install django-filter
```

```python
# settings.py
INSTALLED_APPS += ["django_filters"]

# students/views.py
class StudentViewSet(viewsets.ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
    filterset_fields = ["is_active"]
    ordering_fields = ["date_enrolled", "name"]
```

```
GET /api/students/?is_active=true&ordering=-date_enrolled
```

The client controls the query string. Your view code doesn't change per request.

--

<!-- .slide: class="w3b-light" -->
### Free-text search

```python
from rest_framework import filters

class StudentViewSet(viewsets.ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
    filter_backends = [filters.SearchFilter]
    search_fields = ["name", "email"]
```

```
GET /api/students/?search=ada
```

`SearchFilter` checks the query against every field in `search_fields`, matching Week 5's `Q(name__icontains=...) | Q(email__icontains=...)` pattern, but built in, no manual `Q` object required.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 6 piece: an API for your leads

```python
# leadscout/serializers.py
from rest_framework import serializers
from .models import Lead

class LeadSerializer(serializers.ModelSerializer):
    class Meta:
        model = Lead
        fields = ["id", "address", "domain", "source_url", "date_found", "is_verified"]
```

--

<!-- .slide: class="w3b-violet" -->
### The ViewSet, filterable, searchable, and ordered

```python
# leadscout/views.py
from rest_framework import viewsets, filters
from .models import Lead
from .serializers import LeadSerializer

class LeadViewSet(viewsets.ModelViewSet):
    queryset = Lead.objects.all()
    serializer_class = LeadSerializer
    filterset_fields = ["domain", "is_verified"]
    filter_backends = [filters.SearchFilter]
    search_fields = ["address", "domain"]
    ordering_fields = ["date_found"]
```

`GET /api/leads/?domain=example.com&is_verified=true` works with zero extra code. `?search=ada` checks both `address` and `domain` in one query param, this is the exact endpoint a dashboard or script would call to pull verified leads for one domain.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Convert Student Records into API endpoints

1. `StudentSerializer` exposing at least 4 fields
2. `StudentViewSet` using `ModelViewSet`
3. Routed through `DefaultRouter`, mounted at `/api/students/`
4. Pagination active, page size 20 or fewer
5. At least one filter field and one ordering field working

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- A serializer is a form for APIs: `validate_<field>` mirrors Week 5's `clean_<field>`. `write_only` and `read_only` matter for anything sensitive, like a password.
- `ModelViewSet` replaces separate list/detail view functions with one class. `@action` adds endpoints beyond the standard five.
- Routers generate URLs from a ViewSet. Stop hand-writing `path()` per model.
- Pagination and filtering are settings and fields, not custom view logic. `SearchFilter` covers free-text search without a manual `Q` object.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 7: Django REST Framework II

API versioning. Advanced serializers, nested and custom. Exception handling and error responses. Saturday: build a basic REST API for tasks or notes.

<div class="w3b-callout">Everything from this week gets more precise next week, especially what happens when a request goes wrong.</div>
