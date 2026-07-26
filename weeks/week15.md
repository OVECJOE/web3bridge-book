<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 15
## Capstone Build, Sprint 1

Tue & Thu, 7-9 PM

Note:
First of two build weeks. The job this week is momentum: models, auth, and core endpoints working end to end, even roughly, before anyone touches polish.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 14

A proposal, an ERD, and a GitHub repo with a README. Whatever you chose, task manager, event booking, e-learning backend, or LeadScout's Org Profile extension, the plan is approved. This week you start building it.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Sprint 1 goals: models, auth, and core endpoints
2. Repo hygiene from day one, not retrofitted later
3. Common Sprint 1 pitfalls
4. Saturday: team sync and a short progress demo

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · This week's target</span>

## What "done" looks like by Saturday

Not a finished project. A working skeleton: your models migrated, at least one auth-protected endpoint responding correctly, and a README that explains what the project does. Everything else, the second half of your endpoints, tests, deployment, is Week 16. Building the skeleton first, correctly, is what prevents Week 16 from turning into a rewrite.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Day-by-day</span>

## A realistic split across the two sessions

**Tuesday:** models from your ERD, migrations run, admin registered. Confirm the schema actually holds the data you think it does before writing a single view.

**Thursday:** serializers and ViewSets for your 2-3 core resources. Auth wired in from the start, `IsAuthenticated` as the baseline, not bolted on later.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Repo hygiene, day one</span>

## The five-minute setup that saves Week 16

- `.gitignore` committed before your first real code, not after your first accidental secret commit
- `.env.example` with variable names but no real values, so a mentor can see what's needed without seeing your secrets
- Commits from day one, small and often, not one giant commit Friday night
- A `requirements.txt` that's actually current, regenerated with `pip freeze` as you add packages

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Sprint 1 pitfalls</span>

## What derails people this specific week

<div class="w3b-callout warn">Perfecting the styling or error messages on endpoint one before endpoint two exists. Breadth first, polish later.</div>

<div class="w3b-callout warn">Scope creep: remembering a "cool feature" from an old tutorial and adding it instead of finishing the plan from Week 14. Write it down for later, don't build it now.</div>

<div class="w3b-callout">Getting stuck alone for hours on something a 10-minute mentor conversation would solve. Ask sooner than feels necessary.</div>

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## If you're building Org Profile

Sprint 1 target: an `Organization` model wrapping your existing `Domain`, a stubbed `fingerprint_stack()` that returns a hardcoded list for now, and one endpoint, `GET /api/organizations/{domain}/`, returning whatever you have so far. The scoring logic from Week 14 comes in Sprint 2. This week is the schema and the endpoint shape, not the intelligence.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday</span>

## Team sync and a progress demo

- Everyone shows their models and one working endpoint, live, in Postman or Swagger, not slides
- Two minutes each. This is a pulse check, not a presentation
- Mentors flag anyone whose schema looks likely to need a rework before Week 16 starts, better to catch it now
- Peer review: pair with someone building a different capstone, read their models for 10 minutes, ask one honest question

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Acceptance criteria</span>

## What to have by end of week

1. All models migrated, admin panel showing real or seeded data
2. At least one endpoint working end to end, authenticated, tested by hand in Postman
3. README with a one-paragraph project description
4. Commit history showing incremental work, not one dump

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Skeleton first, correctly. Polish is worthless on a foundation that gets rewritten.
- Auth from day one costs almost nothing now and a painful retrofit later.
- Write down feature ideas that aren't in your Week 14 proposal. Don't build them yet.
- A stuck hour is a good time to ask a mentor, not a failure to push through alone.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Next week</span>

## Week 16: Capstone Build, Sprint 2

Everything from Weeks 9 through 13 applied: deployment, tests, docs, performance, and security, against your own project this time.

<div class="w3b-callout win">The skeleton exists. Next week it becomes something you'd actually show someone.</div>
