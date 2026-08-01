<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 17
## Submission, Review & Presentation

Demo Day

Note:
Last session. Keep the energy up, this is a celebration as much as an assessment. Most of the room has been anxious about this week for a while, be the calm, direct presence they need.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 16

A deployed project, a test suite, live docs, and at least one security check genuinely verified. Whatever's true right now is what gets presented. There's no more build time after today.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Today</span>

## Agenda

1. Final submission requirements
2. What mentors are actually evaluating
3. Structuring a demo that works
4. Demo Day

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Final submission</span>

## What to submit, exactly

1. GitHub repo link, `main` branch reflecting what you're presenting
2. Live deployed URL
3. `/api/docs/` link on that live URL
4. A README covering: what it does, the ERD or a summary of the schema, how to run it locally

Submit even if it's not everything you hoped for three weeks ago. An honest, working smaller project outscores an ambitious broken one, every time, with every mentor.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · What actually gets evaluated</span>

## The real rubric, plainly stated

- **Does it work.** A live endpoint that returns a correct response beats an elegant one that 500s.
- **Is it tested.** Not exhaustively, but the auth and core logic, per Week 16.
- **Is it documented.** Could a stranger run this from your README alone.
- **Is the Git history honest.** Incremental commits over 3 weeks tell a very different story than one commit an hour before submission.

Polish and extra features are real, but they're a tiebreaker, not the main event.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Structuring your demo</span>

## A shape that works under time pressure

1. **Problem** (30 seconds): what this solves, for whom
2. **Live demo** (2-3 minutes): request in, response out, on the deployed URL, not slides
3. **One technical decision** (1 minute): something you chose deliberately and why, a schema choice, an auth approach, a tradeoff you made
4. **What you'd do next** (30 seconds): honest, not a sales pitch

--

<!-- .slide: class="w3b-light" -->
### What a strong 30-second problem statement sounds like

"Teams coordinating tasks over Slack lose track of who owns what. This API gives them roles and assignment, so a manager can see exactly what's pending per person, with permissions that stop a viewer from marking someone else's task complete."

Specific, names a real user, states the actual problem in one breath. Compare that to "this is a task management API with CRUD operations," which is technically true and tells a mentor nothing about why it exists.

--

<!-- .slide: class="w3b-dark" -->
### What a strong technical-decision answer sounds like

"I used `select_for_update()` on the ticket row during booking, so two simultaneous requests for the last ticket can't both succeed. The tradeoff is it locks that row briefly under load, but for this scale, correctness mattered more than raw throughput."

Names the specific tool, the specific problem it solves, and the tradeoff accepted knowingly. This is a much stronger answer than "I used Django's ORM," which is true of every project in the room and demonstrates nothing.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Common demo day mistakes</span>

## What to avoid, specifically

<div class="w3b-callout warn">Opening with slides about your project instead of the project itself. Show the thing working in the first minute.</div>

<div class="w3b-callout warn">Apologizing for bugs before anyone's noticed one. If something breaks live, fix it calmly or move past it, don't spiral.</div>

<div class="w3b-callout warn">Running long. Practice against a timer once before today, even roughly.</div>

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Handling questions</span>

## Mentors will probe, that's the point

"What happens if two requests hit this at the same time" or "why this field, not that one" aren't attacks, they're how a mentor checks whether you understand your own project or just followed steps. "I didn't handle that, here's what I'd do" is a completely fine answer. Guessing confidently and being wrong is worse than an honest "I'm not sure."

--

<!-- .slide: class="w3b-dark" -->
### A sample exchange, worth rehearsing the shape of

**Mentor:** "What stops someone from marking another team's task as complete?"

**Strong answer:** "The ViewSet's `get_queryset()` filters to tasks belonging to the requester's team, so another team's task never even appears as an option, it's not just a permission check, it's not in the result set at all."

**Weak answer:** "I think there's a permission for that, let me check." Said live, mid-demo, without having actually verified it beforehand. The strong answer took the same amount of prep time as reading this slide once, the night before.

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## If you're presenting Org Profile

Worth naming directly in your demo, not glossing over: why this stays scoped to organizations, not individuals. That wasn't an arbitrary limit, it's the line between legitimate B2B intelligence tooling and something closer to doxxing infrastructure. A mentor who asks about it isn't looking for a defense, they're checking whether you understood the tradeoff you made. Explaining it well is a genuine strength in this demo, not a weakness to minimize.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">After today</span>

## What happens next

Your GitHub repo doesn't stop mattering after today, it's the first thing a hiring manager checks. Keep the live deployment running if you can, a dead demo link months later undercuts the whole thing. Web3Bridge alumni have gone on to Consensys, Polygon, Nethermind, and similar teams. This project, live and documented, is the concrete proof-of-work that conversation starts from.

--

<!-- .slide: class="w3b-dark" -->
### Concretely, this week or next

- Pin the repo on your GitHub profile, it shouldn't be buried under old coursework
- Add the live URL and a one-line description to your LinkedIn or portfolio site
- Keep committing to it occasionally, even small fixes, a repo with a single burst of activity three weeks ago reads differently than one that's still alive
- If you extended LeadScout: the crawler, verification, and now profiling logic are a genuinely differentiated portfolio piece, most bootcamp projects don't touch background jobs, SMTP, or SSRF hardening at all

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">The arc, briefly</span>

## Seventeen weeks, in one line each

Weeks 1-3: Python itself. Weeks 4-5: Django and your first real app. Weeks 6-8: APIs, auth, and permissions. Weeks 9-10: a real database, deployed live. Weeks 11-13: tests, performance, and security. Weeks 14-17: your own project, planned, built, and shown.

<div class="w3b-callout win">You didn't watch seventeen weeks of tutorials. You built something, tested it, and deployed it. That's the entire difference.</div>

---

<!-- .slide: class="w3b-dark" -->
# Congratulations

Learn, Build and Network. You did all three.
