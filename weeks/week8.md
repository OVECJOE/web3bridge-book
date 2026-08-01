<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 8
## Authentication & Authorization

Tue & Thu, 7-9 PM

Note:
Two different words, two different problems. Authentication proves who's calling. Authorization decides what they're allowed to do once you know. Keep the distinction sharp all week.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 7

API versioning, nested serializers, computed fields, and custom exception handling. Your tasks or notes API should be versioned under `/api/v1/` and fail cleanly on bad input.

<div class="w3b-callout warn">Every endpoint you've built so far is wide open. Anyone with the URL can read or change data. That ends this week.</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Token-based and JWT authentication
2. Permissions and role-based access control
3. Object-level permissions, the check most beginners skip
4. Securing endpoints and data
5. Saturday: add auth to your API project, tested in Postman

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Authentication vs. authorization</span>

## Two questions, answered separately

**Authentication:** who are you? Proven by a token, a password, a session.

**Authorization:** given who you are, what are you allowed to do? A logged-in user isn't automatically allowed to delete anyone's data.

Conflating these two is where most beginner security bugs come from: checking "is this person logged in" when the real question was "is this person allowed to touch *this specific* record."

--

<!-- .slide: class="w3b-light" -->
### Sessions vs. tokens, briefly

Django's built-in login (what powers the admin panel you've used since Week 4) uses session cookies, the server remembers who you are between requests. JWT, this week's focus, is stateless, the token itself carries the proof, the server checks nothing but the signature. APIs consumed by mobile apps or separate frontends almost always use tokens, cookies don't travel well outside a browser.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · JWT setup</span>

## Token-based auth with `djangorestframework-simplejwt`

```bash
pip install djangorestframework-simplejwt
```

```python
# settings.py
REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework_simplejwt.authentication.JWTAuthentication",
    ],
}
```

A JWT is a signed token the client stores and sends with every request. Django never needs to look up a session, the signature alone proves it's valid.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · JWT setup, continued</span>

## Wiring up the login endpoints

```python
# urls.py
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

urlpatterns += [
    path("api/token/", TokenObtainPairView.as_view()),
    path("api/token/refresh/", TokenRefreshView.as_view()),
]
```

Two endpoints, both provided by the library. One issues tokens on login, the other exchanges a refresh token for a new access token.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Using the token</span>

## From login to an authenticated request

```
POST /api/token/
{"username": "ada", "password": "..."}

HTTP 200
{"access": "eyJhbGciOi...", "refresh": "eyJhbGciOi..."}
```

```
GET /api/students/
Authorization: Bearer eyJhbGciOi...
```

The access token is short-lived on purpose, usually minutes to hours. The refresh token gets a new access token without asking for the password again. Losing the access token to a leak matters far less if it expires in 15 minutes.

--

<!-- .slide: class="w3b-dark" -->
### Configuring token lifetimes

```python
# settings.py
from datetime import timedelta

SIMPLE_JWT = {
    "ACCESS_TOKEN_LIFETIME": timedelta(minutes=15),
    "REFRESH_TOKEN_LIFETIME": timedelta(days=7),
    "ROTATE_REFRESH_TOKENS": True,
}
```

The default lifetimes are reasonable, but worth knowing they're configurable, not fixed. `ROTATE_REFRESH_TOKENS` issues a new refresh token every time one is used, one more layer against a stolen refresh token being reused indefinitely.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Permission classes</span>

## Deciding who can do what, per view

```python
from rest_framework.permissions import IsAuthenticated

class StudentViewSet(viewsets.ModelViewSet):
    queryset = Student.objects.all()
    serializer_class = StudentSerializer
    permission_classes = [IsAuthenticated]
```

```python
# settings.py, applies everywhere unless a view overrides it
REST_FRAMEWORK = {
    "DEFAULT_PERMISSION_CLASSES": ["rest_framework.permissions.IsAuthenticated"],
}
```

`IsAuthenticated` is the baseline: no token, no access, full stop. Everything more specific builds on top of this.

--

<!-- .slide: class="w3b-dark" -->
### The built-in permission classes

```python
from rest_framework.permissions import (
    AllowAny,                  # no restriction at all
    IsAuthenticated,             # must be logged in
    IsAuthenticatedOrReadOnly,     # anyone can GET, only logged-in users can write
    IsAdminUser,                    # must have is_staff=True
)
```

`IsAuthenticatedOrReadOnly` is the one worth remembering specifically, it's the exact shape of "public to browse, restricted to edit" that a huge share of real APIs actually need, without writing a custom permission class for it.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Role-based access</span>

## Not every authenticated user should see everything

```python
from rest_framework.permissions import BasePermission

class IsAdminOrReadOnly(BasePermission):
    def has_permission(self, request, view):
        if request.method in ("GET", "HEAD", "OPTIONS"):
            return True
        return request.user.is_staff

class StudentViewSet(viewsets.ModelViewSet):
    permission_classes = [IsAdminOrReadOnly]
```

Any authenticated user can read. Only staff can write. This custom permission class pattern is how you express almost any role-based rule DRF doesn't ship out of the box.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Object-level permissions</span>

## The check most beginners skip

```python
class IsOwnerOrReadOnly(BasePermission):
    def has_object_permission(self, request, view, obj):
        if request.method in ("GET", "HEAD", "OPTIONS"):
            return True
        return obj.owner == request.user
```

`has_permission` checks "can this user hit this endpoint at all." `has_object_permission` checks "can this user touch *this specific row*." Skipping the second one is how User A ends up able to delete User B's data through an API that "has permissions" but checks the wrong thing.

--

<!-- .slide: class="w3b-light" -->
### The gotcha: `has_object_permission` doesn't run on list

`has_object_permission` only fires for actions involving one specific object, retrieve, update, delete. It never runs for `list`, there's no single object yet to check it against. If a list endpoint needs to show only a user's own records, that filtering happens in the queryset itself, not in a permission class:

```python
class TaskViewSet(viewsets.ModelViewSet):
    permission_classes = [IsOwnerOrReadOnly]

    def get_queryset(self):
        return Task.objects.filter(owner=self.request.user)
```

Two separate mechanisms, doing two separate jobs. Permission classes gate individual actions, `get_queryset()` scopes what "all" even means for this user.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 8 piece: locking down the leads API

```python
class LeadViewSet(viewsets.ModelViewSet):
    queryset = Lead.objects.all()
    serializer_class = LeadSerializer
    permission_classes = [IsAuthenticated]
    filterset_fields = ["domain", "is_verified"]
```

<div class="w3b-callout">An open, unauthenticated API that returns email addresses gets scraped by someone else's crawler within days. Auth here isn't optional even for a learning project.</div>

Read access could reasonably stay open to any team member. Write access, triggering a crawl, deleting a lead, probably shouldn't. That's exactly what `IsAdminOrReadOnly` expresses.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Add auth to your API, tested in Postman

1. JWT login working: `/api/token/` returns access and refresh tokens
2. At least one endpoint requiring `IsAuthenticated`
3. At least one endpoint with a custom permission (staff-only write, or owner-only)
4. A Postman collection showing both an authorized request (200) and an unauthorized one (401 or 403)

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Authentication proves identity. Authorization decides what that identity can do. Sessions are stateful, tokens are stateless, most APIs consumed outside a browser use tokens.
- JWT access tokens are short-lived by design. Refresh tokens exist so that's not annoying, and both lifetimes are configurable.
- `IsAuthenticatedOrReadOnly` covers "public to browse, restricted to edit" without a custom class.
- `has_object_permission` is not optional if "users can only touch their own data" is a real requirement, but it never runs on `list`. Scope list results in `get_queryset()` instead.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 9: PostgreSQL Integration

Installing and connecting to Postgres, locally and via Docker. Relationships and constraints. Writing efficient queries. Saturday: migrate your API project from SQLite to Postgres.

<div class="w3b-callout">Everything you've built so far runs on SQLite, a single file. Week 9 moves it to a real database server, the kind that runs in production.</div>
