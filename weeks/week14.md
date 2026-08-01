<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 14
## Capstone Prep Week

Tue & Thu, 7-9 PM

Note:
No new technical content this week. The job is helping people scope realistically, three weeks is not a lot of time, and steering anyone whose idea has quietly grown into a six-month startup plan back to something finishable.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 13

GitHub Actions, SQL injection, XSS, CSRF, rate limiting, and an SSRF-safe crawler. Thirteen weeks of pieces. This week is about choosing what they add up to.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. What makes a capstone finishable in three weeks
2. The mentor-approved options
3. Designing your ERD and API endpoints
4. Saturday: finalize your project proposal and GitHub repo setup

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Scoping for three weeks</span>

## The failure mode isn't a small idea. It's a big one

Weeks 15 through 17 is build, mentor sprints, and a demo. Realistically, that's enough time for 3 to 5 models, a working auth system, and a handful of well-tested endpoints, not an entire platform. A finished small project beats an ambitious half-built one, every time, in front of a mentor or an employer.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Option 1</span>

## Task management API with roles and permissions

Users, teams, tasks, and role-based access, who can assign, who can complete, who can only view. This is Week 8's permission classes as the entire spine of a project. Straightforward scope, genuinely useful to have in a portfolio, the kind of thing a hiring manager immediately understands.

--

<!-- .slide: class="w3b-dark" -->
### Core models, a starting point

```
Team (name)
Membership (team, user, role)   # role: owner / member / viewer
Task (team, title, assignee, status, due_date)
```

Three models, one many-to-many relationship (`Membership`, exactly Week 9's `through=` pattern) done as its own model because role needs somewhere to live. Small enough to build well in three weeks, real enough to demo convincingly.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Option 2</span>

## Event booking API with mocked payments

Events, ticket types, bookings, and a payment step you simulate rather than integrate with a real processor. The interesting engineering problem here is concurrency: two people trying to book the last ticket at the same time. That's a real distributed-systems question in miniature.

--

<!-- .slide: class="w3b-light" -->
### Core models, a starting point

```
Event (title, venue, starts_at)
TicketType (event, name, price, quantity_available)
Booking (ticket_type, user, quantity, status)   # status: pending / confirmed / cancelled
```

The concurrency problem lives specifically in `Booking` creation: two requests both reading `quantity_available` as 1, both deciding to proceed. Worth researching `select_for_update()` while scoping this option, it's the actual tool for this exact race condition.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Option 3</span>

## E-learning backend

Courses, lessons, and progress tracking per student. The interesting problem is the data model: a student's progress through a course is more like a state machine than a simple flag, and modeling that cleanly is harder than it first looks.

--

<!-- .slide: class="w3b-dark" -->
### Core models, a starting point

```
Course (title, description)
Lesson (course, title, order)
Progress (student, lesson, status, completed_at)   # status: not_started / in_progress / done
```

`order` on `Lesson` matters more than it looks, it's what lets you answer "what's the next lesson" without hardcoding a sequence. `Progress` as its own model, not a field on `Lesson`, is what makes per-student tracking possible at all.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Option 4</span>

## Extend LeadScout into an org profile tool

If you've been building LeadScout since Week 1, this is the natural next step: instead of just finding and verifying emails for one domain, aggregate what's publicly discoverable about the *organization* behind that domain into a single profile.

<div class="w3b-callout">Worth saying explicitly: this is scoped to organizations, not individuals, on purpose. Profiling a company from public signals is standard, legitimate B2B tooling. Correlating someone's identity across the web from personal information is a different thing entirely, closer to the mechanics behind doxxing than a portfolio project, regardless of intent. This capstone stays on the organization side of that line.</div>

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Option 4, detail</span>

## Signal one: tech stack fingerprinting

```python
def fingerprint_stack(response):
    signals = []
    generator = response.headers.get("X-Powered-By", "")
    if "express" in generator.lower():
        signals.append("Node.js / Express")
    if "wp-content" in response.text:
        signals.append("WordPress")
    if "csrfmiddlewaretoken" in response.text:
        signals.append("Django")
    return signals
```

Response headers, script tags, and telltale markup patterns. This is exactly what commercial tools like Wappalyzer do, reading what's already public in every page response.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Option 4, detail</span>

## Signal two: team size and contact structure

How many distinct `firstname.lastname@` addresses has your Week 1-13 crawler already found at one domain? That's a real, if rough, headcount signal. Separately: does the domain have `sales@`, `support@`, and `press@` as distinct addresses, or one catch-all inbox handling everything? That split is itself a signal about how established the organization is, and it's the exact catch-all detection you built in Week 12, repurposed.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Option 4, detail</span>

## The actual hard problem: confidence scoring

Every signal above is individually weak. A tech stack guess from one header can be wrong. An email count is a rough proxy at best. The real engineering problem is combining several weak, sometimes disagreeing signals into one number you'd actually trust.

```python
def estimate_confidence(signals_found, signals_expected=5):
    agreement = len(signals_found) / signals_expected
    return round(min(agreement, 1.0) * 100)
```

This is a genuinely simplified starting point, not a finished answer. Whoever picks this capstone will need to think harder than this slide does about how disagreeing signals should actually be weighed.

--

<!-- .slide: class="w3b-dark" -->
### Core models, a starting point

```
Organization (domain, name, confidence_score)
Signal (organization, signal_type, value, weight)   # e.g. "tech_stack", "Django", 0.8
```

Storing each signal as its own row, rather than a handful of fixed fields on `Organization`, is deliberate, it's what lets `estimate_confidence()` actually weigh disagreeing evidence instead of just overwriting one field with the latest guess.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Designing your ERD</span>

## Before writing a single model

Whatever you pick, draw the entities and relationships first, on paper or a whiteboard tool, before opening `models.py`. Which fields belong on which model. Which relationships are one-to-many versus many-to-many. Getting this wrong in Week 15 costs you a migration headache in Week 16. Getting it wrong on paper costs you five minutes.

--

<!-- .slide: class="w3b-light" -->
### Reading a simple ERD

```
Team ──1───────N── Task
 │
 1
 │
 N
Membership ──N───1── User
```

`1` and `N` on each end of a line describe the relationship: one `Team` has many `Task`s, one `Team` has many `Membership`s, each pointing to one `User`. This is exactly what a `ForeignKey` becomes in code, `Task.team = models.ForeignKey(Team, ...)` is the `N` side pointing back to the `1`. A tool like dbdiagram.io draws this for you from a short text description, worth using instead of a free-hand sketch once you have more than 3 models.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Designing your endpoints</span>

## Resource-first, not action-first

```
Good:  POST /api/bookings/          (create a booking)
       GET  /api/bookings/42/
       PATCH /api/bookings/42/cancel/

Avoid: POST /api/cancel_booking/    (verb-shaped, not resource-shaped)
```

Design around nouns, your models, with HTTP methods carrying the verbs. This is the same convention every DRF ViewSet you've built since Week 6 already follows. Keep following it deliberately, not by accident.

--

<!-- .slide: class="w3b-dark" -->
### Don't forget what Weeks 6-13 already gave you

Every endpoint you plan should already assume: versioned under `/api/v1/` (Week 7), paginated and filterable by default (Week 6), behind a permission class appropriate to who should access it (Week 8), and rate-limited if it triggers real work (Week 13). None of this is new to plan, it's the same checklist applied to a new set of models. Proposals that skip straight to "here's my model list" and forget these are the ones that need the most rework once building starts.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Proposal requirements</span>

## What to submit

1. One paragraph: what the project does and who it's for
2. An ERD, hand-drawn or a tool like dbdiagram.io, exported as an image
3. A list of planned endpoints, method and path, one line each
4. A GitHub repo, created now, empty commit is fine, README with the paragraph from step 1

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Saturday</span>

## Finalize your proposal and repo setup

- Mentors review each proposal individually, scope check before Week 15 starts
- Repo created, `.gitignore` in place, `Dockerfile` skeleton if you're starting from a previous week's project
- Leave with a clear "day one" task for Monday, not just an approved idea

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Scope for three weeks, not for the version of this you'd build if you had six months. 3 to 5 models, a working auth system, and a handful of well-tested endpoints is the realistic target.
- An ERD on paper first, `1` and `N` notation maps directly onto `ForeignKey`. A model file is not the place to think through relationships for the first time.
- Design endpoints around resources. The verb belongs in the HTTP method, not the URL, and versioning, pagination, and permissions should already be assumed, not an afterthought.
- If you're doing LeadScout's org-profile extension: the interesting engineering problem is confidence scoring across weak signals, not just adding more signals.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Next up</span>

## Weeks 15-17: Capstone Build & Demo Day

Full implementation, mentored sprints Tuesday and Thursday, team syncs Saturday. Peer code reviews throughout. Final submission, mentor review, and presentation in Week 17.

<div class="w3b-callout win">Everything since Week 0 was preparation for this. Build the smaller, finished version.</div>
