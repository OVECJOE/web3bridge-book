<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 12
## Performance & Background Tasks

Tue & Thu, 7-9 PM

Note:
This is the week where "it works on my machine with 3 test rows" stops being good enough. Push on what happens at real scale for every topic.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 11

pytest, mocked external calls, and generated API docs via drf-spectacular. Your API should have a real test suite and a browsable `/api/docs/` page, live.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Query optimization, beyond what Week 9 covered
2. Caching with Redis
3. Introduction to Celery for background jobs
4. Saturday: add async email notifications to your API project

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Finding slow queries</span>

## Don't guess. Measure

```python
from django.db import connection
from django.test.utils import CaptureQueriesContext

with CaptureQueriesContext(connection) as ctx:
    list(Student.objects.filter(is_active=True))
print(len(ctx.captured_queries))
```

```bash
# Or, for a single query's actual plan:
python manage.py dbshell
EXPLAIN ANALYZE SELECT * FROM students_student WHERE is_active = true;
```

`EXPLAIN ANALYZE` is Postgres telling you exactly how it executed a query: sequential scan versus index scan, actual time spent. Guessing which query is slow wastes far more time than just checking.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Indexes</span>

## The fix for "sequential scan on a big table"

```python
class Student(models.Model):
    email = models.EmailField(unique=True)   # unique already creates an index
    is_active = models.BooleanField(default=True, db_index=True)

    class Meta:
        indexes = [
            models.Index(fields=["is_active", "date_enrolled"]),
        ]
```

An index speeds up reads at a real cost: it slows down writes slightly, and takes disk space. Index the fields you actually filter or order by often, not every field defensively.

--

<!-- .slide: class="w3b-dark" -->
### Composite index order matters

```python
class Meta:
    indexes = [
        models.Index(fields=["is_active", "date_enrolled"]),   # good for filtering by BOTH
    ]
```

A composite index on `["is_active", "date_enrolled"]` speeds up queries filtering by `is_active` alone, or by both fields together, but does nothing for a query filtering by `date_enrolled` alone. Field order in the index has to roughly match how you actually query, not just which fields are involved.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Why cache</span>

## Some queries are expensive and asked for constantly

A dashboard endpoint that counts every active student across every course, recalculated on every single request, is wasted work if the underlying data only changes once an hour. Caching stores the answer once and reuses it.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Django cache with Redis</span>

## Setup

```bash
pip install django-redis
```

```python
# settings.py
CACHES = {
    "default": {
        "BACKEND": "django_redis.cache.RedisCache",
        "LOCATION": "redis://localhost:6379/1",
    }
}
```

```bash
docker run --name campus-redis -p 6379:6379 -d redis:7
```

Same pattern as Postgres in Week 9: run it in Docker locally, connect via settings, deploy a managed instance later.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Using the cache</span>

## Cache-aside: check, miss, compute, store

```python
from django.core.cache import cache

def get_active_student_count():
    count = cache.get("active_student_count")
    if count is None:
        count = Student.objects.filter(is_active=True).count()
        cache.set("active_student_count", count, timeout=3600)
    return count
```

Check the cache first. On a miss, compute the real value, store it, then return it. The next call within the hour skips the database entirely.

<div class="w3b-callout warn">A cache with no timeout is a bug waiting to happen: stale data that never refreshes. Always set one.</div>

--

<!-- .slide: class="w3b-light" -->
### Invalidating a cache on purpose

```python
def create_student(name, email):
    student = Student.objects.create(name=name, email=email)
    cache.delete("active_student_count")   # force a fresh count next read
    return student
```

A timeout alone means data can be stale for up to an hour. When you know a change makes a cached value wrong immediately, delete that key explicitly the moment the underlying data changes, rather than waiting for it to expire on its own.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Why background tasks</span>

## Some work is too slow for a request-response cycle

A user hits an endpoint expecting a fast reply, not a 30-second wait while your server sends an email or crawls a website. Background tasks let a view respond immediately while the slow work happens separately.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Celery setup</span>

## A task queue, with Redis as the message broker

```bash
pip install celery
```

```python
# campus_backend/celery.py
from celery import Celery

app = Celery("campus_backend", broker="redis://localhost:6379/0")
app.autodiscover_tasks()
```

Run the worker with `celery -A campus_backend worker --loglevel=info`, a separate process alongside your Django server, picking up jobs from the Redis queue.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Writing and calling a task</span>

## From synchronous function to background job

```python
# students/tasks.py
from celery import shared_task
from django.core.mail import send_mail

@shared_task
def send_welcome_email(student_id):
    student = Student.objects.get(pk=student_id)
    send_mail("Welcome!", f"Hi {student.name}", "noreply@campus.dev", [student.email])
```

--

<!-- .slide: class="w3b-dark" -->
### Calling it from a view

```python
# students/views.py
def student_create_view(request):
    student = Student.objects.create(...)
    send_welcome_email.delay(student.id)   # returns immediately
    return redirect("student-list")
```

`.delay()` is the entire difference. The view returns to the user instantly, the email sends whenever the worker gets to it, seconds later, not blocking the response.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Retrying a failed task</span>

## Background jobs fail too. Plan for it, the same as Week 3's requests calls

```python
@shared_task(bind=True, max_retries=3)
def send_welcome_email(self, student_id):
    student = Student.objects.get(pk=student_id)
    try:
        send_mail("Welcome!", f"Hi {student.name}", "noreply@campus.dev", [student.email])
    except Exception as exc:
        raise self.retry(exc=exc, countdown=60)   # try again in 60 seconds
```

`bind=True` gives the task access to itself as `self`, needed to call `self.retry()`. A flaky email provider or a temporary network blip shouldn't permanently fail a task, this is the background-task equivalent of the `try/except` you'd wrap around a `requests` call.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Scheduled, recurring tasks</span>

## Not every background job is triggered by a request

```python
# settings.py
CELERY_BEAT_SCHEDULE = {
    "reverify-old-leads": {
        "task": "leadscout.tasks.reverify_stale_leads",
        "schedule": 86400.0,   # every 24 hours, in seconds
    },
}
```

`celery beat` is a scheduler, running tasks on a timer instead of waiting for `.delay()` to be called from a view. Useful for anything that should just happen periodically, re-checking leads that haven't been verified recently, a nightly cleanup, a weekly report, without a user's request triggering it.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 12 piece: actually verifying an email

`is_verified` has sat on the model doing nothing until now.

```python
import smtplib
import socket

def verify_email_smtp(address, timeout=5):
    domain = address.split("@")[-1]
    mx_host = get_mx_record(domain)
    return _rcpt_check(mx_host, address, timeout)
```

--

<!-- .slide: class="w3b-violet" -->
### The actual handshake

```python
def _rcpt_check(mx_host, address, timeout=5):
    try:
        with smtplib.SMTP(mx_host, timeout=timeout) as server:
            server.helo("leadscout.example.com")
            server.mail("verify@leadscout.example.com")
            code, _ = server.rcpt(address)
            return code == 250
    except (smtplib.SMTPException, socket.error):
        return None
```

--

<!-- .slide: class="w3b-violet" -->
### What this deliberately doesn't do

No `DATA` command runs. No message is ever actually sent. `RCPT TO` alone asks the receiving mail server whether it would accept mail for this address, without sending anything, and a `250` response means yes. `get_mx_record()` does the DNS lookup, cached in Redis, covered two slides from here.

--

<!-- .slide: class="w3b-violet" -->
### Catch-all detection, the gotcha from Week 5

Some mail servers accept `RCPT TO` for *any* address at their domain, valid or not. Without checking for this, every address at that domain looks "verified."

```python
def is_catchall_domain(domain, mx_host):
    fake_address = f"definitely-not-a-real-user-{uuid.uuid4().hex[:8]}@{domain}"
    with smtplib.SMTP(mx_host, timeout=5) as server:
        server.helo("leadscout.example.com")
        server.mail("verify@leadscout.example.com")
        code, _ = server.rcpt(fake_address)
        return code == 250   # accepted a made-up address: this domain is catch-all
```

If a domain is catch-all, a `250` for any single address tells you nothing. This is the single biggest source of false "verified" results in email tools, including commercial ones.

--

<!-- .slide: class="w3b-violet" -->
### Wiring it up as a background task

```python
@shared_task
def verify_lead(lead_id):
    lead = Lead.objects.get(pk=lead_id)
    mx_host = get_mx_record(lead.domain, use_cache=True)   # Redis-cached, see next slide
    if is_catchall_domain(lead.domain, mx_host):
        lead.is_verified = None   # can't trust a result from a catch-all domain
    else:
        lead.is_verified = verify_email_smtp(lead.address)
    lead.save()
```

```python
verify_lead.delay(lead.id)   # called from the view, returns instantly
```

A single verification can take several seconds, an SMTP handshake plus the catch-all check doubles that. This must run as a background task, running it synchronously inside a view is exactly the timeout problem flagged back in Week 10.

--

<!-- .slide: class="w3b-violet" -->
### Caching MX lookups

```python
import dns.resolver
from django.core.cache import cache

def get_mx_record(domain, use_cache=True):
    if use_cache:
        cached = cache.get(f"mx:{domain}")
        if cached:
            return cached
    answers = dns.resolver.resolve(domain, "MX")
    mx_host = str(sorted(answers, key=lambda r: r.preference)[0].exchange)
    cache.set(f"mx:{domain}", mx_host, timeout=86400)
    return mx_host
```

The same domain shows up across many leads. Caching its MX record for 24 hours avoids a redundant DNS lookup, and a redundant SMTP handshake against the same catch-all check, for every single one.

--

<!-- .slide: class="w3b-violet" -->
### Re-verifying leads on a schedule

```python
@shared_task
def reverify_stale_leads():
    from datetime import timedelta
    from django.utils import timezone

    cutoff = timezone.now() - timedelta(days=30)
    stale = Lead.objects.filter(is_verified=True, date_found__lt=cutoff)
    for lead in stale:
        verify_lead.delay(lead.id)
```

Paired with the `CELERY_BEAT_SCHEDULE` entry from earlier this deck, this keeps `is_verified` honest over time. A mailbox that was live 30 days ago may not be anymore, a one-time check has a shelf life.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Add async email notifications to your API project

1. Celery and Redis running, worker process confirmed alive
2. At least one `@shared_task`, called with `.delay()` from a view
3. The view returns immediately, confirmed by timing the response
4. At least one value cached with Django's cache framework, with a sensible timeout and an explicit `cache.delete()` somewhere it's invalidated
5. One query from an earlier week rewritten using an index, with `EXPLAIN ANALYZE` showing the improvement

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Measure before optimizing. `EXPLAIN ANALYZE` beats guessing every time. Composite index field order should match how you actually query.
- Cache-aside is the whole pattern: check, miss, compute, store, always with a timeout, and delete explicitly when you know data just changed.
- Celery moves slow work out of the request-response cycle. `.delay()` is the entire API surface you need to start, `self.retry()` handles the failures that will happen eventually.
- `celery beat` runs tasks on a schedule, not just in response to a request, useful for anything recurring.
- Email verification via `RCPT TO` never sends real mail, but catch-all domains make a single check meaningless without a second, specific test against a fake address.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 13: CI/CD & Security

GitHub Actions for automated testing and deployment. SQL injection, XSS, and CSRF. Rate limiting and throttling. Saturday: implement rate limiting and a security audit of your project.

<div class="w3b-callout warn">LeadScout can now verify real emails at scale. That capability needs guardrails before it's genuinely production-grade, which is exactly next week's topic.</div>
