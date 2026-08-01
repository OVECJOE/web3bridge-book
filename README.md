# Web3Bridge — Backend Development with Python: Cohort Handbook

A slide-deck "book" for the 16-week Backend with Python cohort. `index.html` is
the table of contents. Each chapter link opens `deck.html?week=N`, a reveal.js
presentation built from the matching file in `weeks/`.

The complete cohort: Weeks 0 through 17. Onboarding through capstone
submission and demo day. 443 slides total, each topic given real depth
rather than one slide per bullet point, dictionaries, for example, get
8 slides covering safe access, mutation, iteration, comprehensions,
nesting, `defaultdict`, and the mutable-default-argument trap, not one.

Each week's deck also carries a running project thread called **LeadScout**
(an email-discovery and deliverability-verification tool), marked with a
distinct violet slide background and a "Your project: LeadScout" eyebrow.
It's optional, separate from the cohort's own graded assignments, and applies
that week's skills to one consistent build across the cohort. Rename it, or
drop it, without touching anything else in the deck.

LeadScout reaches feature-complete, as originally scoped (crawling, SMTP
verification, caching, background jobs, tests, docs, security hardening) by
the end of Week 13. Week 14 introduces an optional capstone extension,
**Org Profile**: aggregating public signals about the *organization* behind
a domain (tech stack, team size, contact structure) into a scored profile.
It's deliberately scoped to organizations, not individuals, a boundary the
Week 14 deck itself explains, since the same technique aimed at a person
instead of a company is the mechanism behind doxxing tooling, not a
legitimate B2B use case. Weeks 15-17 build, harden, and present it (or
whichever of the four capstone options a student picks) through to demo day.

## Running it locally

You need a real HTTP server, not a double-clicked file, because the deck
fetches each week's markdown over `fetch()`, and browsers block that on
`file://` URLs.

```bash
cd web3bridge-book
python3 -m http.server 8080
```

Open `http://localhost:8080`. No build step, no dependencies to install.

If you don't have Python, any static server works the same way, for example
`npx serve .` or the VS Code "Live Server" extension.

## Putting it on GitHub

```bash
cd web3bridge-book
git init
git add .
git commit -m "Web3Bridge cohort handbook: weeks 0-5"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

Replace `<your-username>/<your-repo>` with a repo you've created on GitHub
(empty, no README/license added on GitHub's side, so the push doesn't conflict).

## Hosting it on Render

Render treats this as a plain static site. No build command, no server process.

**Dashboard method (no extra files needed):**

1. Go to the Render dashboard and choose **New > Static Site**.
2. Connect the GitHub repo you just pushed.
3. Settings:
   - **Build Command:** leave blank
   - **Publish Directory:** `.`
4. Click **Create Static Site**. Render gives you a `https://<name>.onrender.com` URL within a minute or two.

**Blueprint method (uses the included `render.yaml`):**

1. In the Render dashboard, choose **New > Blueprint**.
2. Point it at the same GitHub repo. Render reads `render.yaml` from the repo
   root and configures the static site automatically.

Either way works. The dashboard method is one click faster if you're doing
this once; the Blueprint method is nicer if you'll be tearing down and
recreating the service later.

## Updating content later

Because it's a static site, publishing an update is just:

```bash
git add .
git commit -m "Add week 6"
git push
```

Render auto-deploys on every push to the connected branch. No manual redeploy step.

## Project structure

```
.
├── index.html              Table of contents / book cover
├── deck.html                Reveal.js chapter viewer (?week=N picks the file)
├── render.yaml               Render Blueprint config
├── css/
│   └── web3bridge-theme.css  Custom theme (see the comment at the top for
│                              the honest note on where the palette came from)
├── vendor/reveal/            Local copy of reveal.js, no CDN dependency
└── weeks/
    ├── week0.md ... week5.md
```
