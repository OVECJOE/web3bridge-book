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

--

<!-- .slide: class="w3b-dark" -->
### Applied to the task manager option, concretely

**Tuesday:** `Team`, `Membership`, `Task` models. Migrate. Register all three in admin, add a test team and task by hand to confirm the schema holds real data.

**Thursday:** `TaskSerializer` and `TaskViewSet`, `permission_classes = [IsAuthenticated]`. One endpoint working: `GET /api/tasks/`, tested in Postman with a real token from Week 8's login flow.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Repo hygiene, day one</span>

## The five-minute setup that saves Week 16

- `.gitignore` committed before your first real code, not after your first accidental secret commit
- `.env.example` with variable names but no real values, so a mentor can see what's needed without seeing your secrets
- Commits from day one, small and often, not one giant commit Friday night
- A `requirements.txt` that's actually current, regenerated with `pip freeze` as you add packages

--

<!-- .slide: class="w3b-light" -->
### What `.env.example` actually looks like

```
DJANGO_SECRET_KEY=
DJANGO_DEBUG=True
DB_NAME=
DB_USER=
DB_PASSWORD=
DB_HOST=
DB_PORT=5432
```

Every variable name your `settings.py` reads from `os.environ`, values left blank. A mentor, or a teammate, clones the repo, copies this to `.env`, fills in their own values, and runs the project without asking you what's needed. This one file removes an entire category of setup friction.

--

<!-- .slide: class="w3b-dark" -->
### What a good commit history looks like, concretely

```
a3f21c9  Add Team and Membership models
b8e40d1  Wire up TaskSerializer and basic ViewSet
c92f118  Add IsAuthenticated to TaskViewSet
d1a5e77  Fix migration conflict from merge
```

Versus one commit: `e77f2a3  final version`, three days of untracked work, indistinguishable from having built it in one sitting the night before. The first tells a mentor a story. The second tells them nothing, and looks exactly like panic, whether it was or not.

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

--

<!-- .slide: class="w3b-dark" -->
### A minimal README that's already good enough

```
# Task Manager API

A backend for team task management with role-based
permissions. Built for Web3Bridge's Backend with
Python capstone.

## Running locally
1. Clone the repo
2. Copy .env.example to .env, fill in values
3. pip install -r requirements.txt
4. python manage.py migrate
5. python manage.py runserver
```

This is genuinely enough for Week 15. It grows in Week 16, once there's more to document, endpoints, a live URL, test instructions. Don't wait for the project to be finished to start writing it.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Skeleton first, correctly. Polish is worthless on a foundation that gets rewritten.
- Auth from day one costs almost nothing now and a painful retrofit later.
- Write down feature ideas that aren't in your Week 14 proposal. Don't build them yet.
- A stuck hour is a good time to ask a mentor, not a failure to push through alone.
- A minimal README today beats a perfect one you keep postponing until the project "feels done enough."

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Next week</span>

## Week 16: Capstone Build, Sprint 2

Everything from Weeks 9 through 13 applied: deployment, tests, docs, performance, and security, against your own project this time.

<div class="w3b-callout win">The skeleton exists. Next week it becomes something you'd actually show someone.</div>
