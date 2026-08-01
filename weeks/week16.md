<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 16
## Capstone Build, Sprint 2

Tue & Thu, 7-9 PM

Note:
Everything from Weeks 9-13 gets applied here, for real, against each person's own project instead of a shared example. Expect the room to be at very different stages, that's normal this week specifically.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 15

A working skeleton: models migrated, one authenticated endpoint responding, a README describing the project. This week turns that skeleton into something deployed, tested, and documented.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Finishing your core endpoints
2. Applying Weeks 9-13: deployment, testing, docs, and security, to your own project
3. Common Sprint 2 pitfalls
4. Saturday: team sync and a longer progress demo

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · The checklist</span>

## Everything from the last five weeks, applied once

| From | Apply it as |
|---|---|
| Week 9 | Postgres in production, not SQLite |
| Week 10 | Dockerized, deployed, live URL |
| Week 11 | A real test suite, `/api/docs/` live |
| Week 12 | Caching or a background task, if your project has a slow operation |
| Week 13 | Rate limiting, and an honest look for SQL injection or XSS risk |

Not every row applies equally to every project. A background task only matters if something in your project is genuinely slow. Use judgment, don't force it in for the sake of the checklist.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Deployment first, not last</span>

## Deploy now, even incomplete

Deploy this week's version today, whatever state it's in, rather than waiting until everything feels finished. A live URL that's been working for three days is worth more at demo time than one you stood up twenty minutes before presenting. Deployment problems are far cheaper to find now than Thursday of Week 17.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Testing what actually matters</span>

## You don't need 100% coverage. You need the right tests

Prioritize tests for: anything involving money or state changes, every auth-protected endpoint (both the allowed and denied case, like Week 11), and anything you've personally broken once already while building it. That last category matters more than it sounds, a bug you already hit once is a bug worth guarding against permanently.

--

<!-- .slide: class="w3b-light" -->
### Applied to the event booking option, concretely

The highest-value test in that project isn't "can I create an event," it's "can two simultaneous requests both book the last ticket." That's the actual risk identified back in Week 14. A test suite with 20 passing tests that never exercises this one real risk is weaker than 5 tests that do, coverage percentage alone doesn't tell you this.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · The security checklist, applied to your own project</span>

## Walking through Week 13's list, for real this time

- Any `.raw()` calls? Confirm they use `%s` placeholders, not an f-string.
- Any template using `|safe`? Confirm the content is genuinely trusted, not user-submitted.
- Any endpoint that fetches a user-supplied URL? Confirm an SSRF check runs first.
- Rate limits set on anything that triggers real work, not just the default.

This isn't a new topic, it's Week 13's checklist, run against code that's actually yours instead of the shared class example. Doing it for real, once, matters more than having read it in Week 13.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Sprint 2 pitfalls</span>

## What derails people this specific week

<div class="w3b-callout warn">Adding a new feature Thursday night instead of testing and documenting what already exists. This is exactly backwards this late.</div>

<div class="w3b-callout warn">Skipping deployment because "it works locally." A mentor and an employer can only see what's live.</div>

<div class="w3b-callout">Polishing README formatting for an hour while a core endpoint is still broken. Function first, always.</div>

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## If you're building Org Profile

Sprint 2 target: replace the hardcoded `fingerprint_stack()` stub with real signal detection, wire up the confidence scoring from Week 14, and deploy it. Test the scoring function specifically with disagreeing signals, what happens when tech-stack detection succeeds but the email-count signal comes back empty. That edge case is exactly what a mentor will probe during your demo.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday</span>

## Team sync and a longer progress demo

- Five minutes each this time, live URL required, not localhost
- Show one thing working end to end: request in, correct response out, on the deployed version
- Peer review: same partner as last week if possible, focus specifically on their README and docs this time, would a stranger understand this project from reading it alone

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Acceptance criteria</span>

## What to have by end of week

1. Deployed to a live URL, tested there, not just locally
2. A test suite covering auth and your core business logic, passing
3. `/api/docs/` live and accurate
4. At least one item from the security checklist genuinely verified, not assumed

--

<!-- .slide: class="w3b-dark" -->
### What the README should look like by now

```
# Task Manager API

A backend for team task management with role-based permissions.

## Live URL
https://task-manager-api.onrender.com/api/docs/

## Running locally
1. Clone the repo, copy .env.example to .env
2. pip install -r requirements.txt
3. python manage.py migrate
4. python manage.py runserver
```

--

<!-- .slide: class="w3b-dark" -->
### Tests and endpoints, added this week

```
## Running tests
pytest

## Key endpoints
POST /api/v1/teams/          Create a team
GET  /api/v1/tasks/          List tasks (auth required)
PATCH /api/v1/tasks/{id}/    Update a task
```

Compare this to Week 15's version, a live URL, a test command, and real endpoints have replaced placeholders. This is what "documentation grows with the project" actually looks like in practice, not a rewrite, an addition.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Deploy early this week, not at the end. Cheap problems found now, expensive ones found Thursday of Week 17.
- Test what's risky and what's already broken once, specifically the one scenario Week 14 flagged as the interesting engineering problem in your project.
- Run Week 13's security checklist against your own code for real, not just recall having read it.
- No new features this week. Finish, test, document, and harden what exists.
- "Works locally" isn't a finished project. Live is the bar now.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Next week</span>

## Week 17: Submission, Review & Presentation

Final submission, mentor review, and demo day. Seventeen weeks, presented in the time it takes to make a real first impression.

<div class="w3b-callout win">One week left. Show what you built.</div>
