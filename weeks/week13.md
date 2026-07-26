<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 13
## CI/CD & Security

Tue & Thu, 7-9 PM

Note:
Last content week before capstone prep. Everything here is about what happens after you stop watching your own code, automated checks, and defenses against people who aren't using your API the way you intended.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 12

Query optimization, Redis caching, and Celery background tasks. LeadScout should now actually verify email addresses via SMTP, running as a background job, with catch-all detection and cached MX lookups.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. GitHub Actions for automated testing and deployment
2. Security: SQL injection, XSS, CSRF
3. Rate limiting and throttling
4. Saturday: implement rate limiting and a security audit of your project

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · What CI/CD actually automates</span>

## Your Week 11 test suite, running without you

Continuous integration means your tests run automatically on every push, not just when you remember to run `pytest` yourself. Continuous deployment means a passing test suite can trigger an actual deploy. The value isn't the automation for its own sake, it's that a broken change gets caught before it reaches your live URL.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · A GitHub Actions workflow</span>

## Tests on every push

```yaml
# .github/workflows/test.yml
name: Run tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env: { POSTGRES_PASSWORD: testpass }
        ports: ["5432:5432"]
```

--

<!-- .slide: class="w3b-dark" -->
### The steps themselves

```yaml
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r requirements.txt
      - run: pytest
```

A real Postgres instance, spun up just for the test run, exactly like Week 9's setup. Same test suite from Week 11, running somewhere other than your laptop now.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · What a red X actually means</span>

## The workflow is a gate, not a formality

Once this is set up, a pull request with a failing test shows a red X directly on GitHub, before anyone reviews the code by hand. Most teams configure this as a hard requirement: no merge until it's green. That single rule catches an enormous share of "it worked on my machine" bugs before they ship.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · SQL injection</span>

## The vulnerability the ORM already prevents, mostly

```python
# Safe: the ORM parameterizes this automatically
Student.objects.filter(name=user_input)

# Dangerous: raw SQL with string formatting
Student.objects.raw(f"SELECT * FROM students_student WHERE name = '{user_input}'")
```

If `user_input` is `' OR '1'='1`, the raw query above returns every row in the table. The ORM version is safe because Django parameterizes the query instead of building a string. The lesson isn't "avoid `.raw()` forever," it's "never build one with an f-string."

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · XSS</span>

## Cross-site scripting: when user input becomes executable

```html
<!-- Django templates auto-escape by default, this is safe -->
<p>{{ comment.text }}</p>

<!-- This disables escaping. Only do this for content you trust -->
<p>{{ comment.text|safe }}</p>
```

If `comment.text` contains `<script>steal_cookies()</script>`, the first line renders it as harmless text. The second line executes it in every visitor's browser. `|safe` exists for a reason, trusted, admin-authored content, but it means exactly what it says: you're vouching for this content yourself.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · CSRF</span>

## Why Django asks for a token on form submissions

CSRF tricks a logged-in user's browser into submitting a request they didn't intend, using their existing session. Django's CSRF middleware requires a matching token on state-changing requests, one an attacker's site can't forge. DRF endpoints using token or JWT auth are naturally less exposed to this, since there's no ambient session cookie to hijack, but any endpoint that also supports session auth still needs the protection.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Rate limiting and throttling</span>

## Stopping one client from overwhelming your API

```python
# settings.py
REST_FRAMEWORK = {
    "DEFAULT_THROTTLE_CLASSES": ["rest_framework.throttling.UserRateThrottle"],
    "DEFAULT_THROTTLE_RATES": {"user": "100/hour"},
}

class LeadViewSet(viewsets.ModelViewSet):
    throttle_scope = "leads"
```

Without this, one script hammering your API in a loop degrades it for everyone else, malicious or just a bug. `100/hour` is a starting point, tune it to your actual usage.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 13 piece: a crawler that behaves

LeadScout's crawler has a risk earlier examples don't: it makes outbound requests to URLs someone else supplies.

```python
import ipaddress
from urllib.parse import urlparse

BLOCKED_NETWORKS = [
    ipaddress.ip_network("127.0.0.0/8"),    # localhost
    ipaddress.ip_network("10.0.0.0/8"),     # private
    ipaddress.ip_network("169.254.0.0/16"), # cloud metadata lives here
]
```

--

<!-- .slide: class="w3b-violet" -->
### Checking before every fetch

```python
def is_safe_to_crawl(url):
    host = urlparse(url).hostname
    try:
        ip = ipaddress.ip_address(socket.gethostbyname(host))
    except (socket.gaierror, ValueError):
        return False
    return not any(ip in network for network in BLOCKED_NETWORKS)
```

--

<!-- .slide: class="w3b-violet" -->
### Why this specific check matters

Without it, a crawl target of `http://169.254.169.254/` (a real, commonly-used cloud metadata address) could trick your own server into fetching its own cloud credentials and returning them as "page content." This is a well-documented, real-world attack class called SSRF, server-side request forgery, and any tool that fetches user-supplied URLs is a candidate for it.

```python
def find_emails_on_page(url):
    if not is_safe_to_crawl(url):
        return []
    # ... existing fetch logic from Week 3
```

One check, called before every fetch. This is the difference between a crawler and a crawler someone can weaponize against your own infrastructure.

--

<!-- .slide: class="w3b-violet" -->
### Rate limiting the crawl itself, not just the API

```python
import time

def crawl_domain(domain, urls, delay_seconds=1):
    results = []
    for url in urls:
        if is_safe_to_crawl(url):
            results.extend(find_emails_on_page(url))
        time.sleep(delay_seconds)   # be a good citizen, don't hammer their server
    return results
```

Throttling from earlier in this deck protects *your* API from abuse. This protects *someone else's* server from your crawler. Both matter, and they're solving different problems.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Implement rate limiting and a security audit

1. GitHub Actions running your test suite on every push, visibly passing
2. `DEFAULT_THROTTLE_RATES` set and tested: confirm a request past the limit returns 429
3. Audit checklist: no `.raw()` with string-formatted input, no `|safe` on user content, CSRF protection confirmed on any session-based endpoint
4. If your project fetches any user-supplied URL: an SSRF check in place before every fetch

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- CI turns your test suite into a gate other people can trust, not just a command you remember to run.
- The ORM prevents SQL injection by default. String-formatted raw SQL is where that protection breaks.
- Auto-escaping prevents XSS by default too. `|safe` is an explicit opt-out, use it deliberately.
- Rate limiting protects your API from abuse. A crawl delay protects the servers your own tool talks to. Different direction, both necessary.
- Any tool that fetches a user-supplied URL needs an SSRF check. This isn't optional hardening, it's a known, common attack class.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 14: Capstone Prep Week

Project ideation and planning. Designing your ERD and API endpoints. Saturday: finalize your project proposal and GitHub repo setup.

<div class="w3b-callout win">Thirteen weeks of pieces. Next week you pick what they add up to.</div>
