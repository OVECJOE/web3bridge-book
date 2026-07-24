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
### The ViewSet, filterable and ordered

```python
# leadscout/views.py
from rest_framework import viewsets
from .models import Lead
from .serializers import LeadSerializer

class LeadViewSet(viewsets.ModelViewSet):
    queryset = Lead.objects.all()
    serializer_class = LeadSerializer
    filterset_fields = ["domain", "is_verified"]
    ordering_fields = ["date_found"]
```

`GET /api/leads/?domain=example.com&is_verified=true` works with zero extra code. This is the exact endpoint a dashboard or script would call to pull verified leads for one domain.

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

- A serializer is a form for APIs: validates in, converts out.
- `ModelViewSet` replaces separate list/detail view functions with one class.
- Routers generate URLs from a ViewSet. Stop hand-writing `path()` per model.
- Pagination and filtering are settings and fields, not custom view logic.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 7: Django REST Framework II

API versioning. Advanced serializers, nested and custom. Exception handling and error responses. Saturday: build a basic REST API for tasks or notes.

<div class="w3b-callout">Everything from this week gets more precise next week, especially what happens when a request goes wrong.</div>
