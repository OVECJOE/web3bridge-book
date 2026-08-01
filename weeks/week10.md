<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Web3Bridge · Backend Development with Python</span>

# Week 10
## Deployment Basics

Tue & Thu, 7-9 PM

Note:
The first time most people in this room see their own code running on a URL that isn't localhost. Let that land before rushing into the next topic.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Where we left off</span>

## Recap: Week 9

Postgres running locally via Docker, foreign keys, constraints, and query optimization. Your API project should be running against Postgres, not SQLite, with existing endpoints still working.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Tonight & Thursday</span>

## Agenda

1. Dockerizing a Django app
2. Environment variables and settings management
3. Deploying to Render or Railway with Postgres
4. Debugging a failed first deploy
5. Saturday: deploy your API project to a live URL

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Why Docker for deployment</span>

## "Works on my machine" stops being an excuse

A Docker image packages your code, Python version, and every dependency into one artifact. The exact same image runs on your laptop and on the server. No more debugging a deployment failure that only happens because the server has a different Python patch version than you do.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">01 · Writing a Dockerfile</span>

## One file, describing the whole environment

```dockerfile
FROM python:3.12-slim
WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN python manage.py collectstatic --noinput

CMD ["gunicorn", "campus_backend.wsgi:application", "--bind", "0.0.0.0:8000"]
```

`gunicorn`, not `manage.py runserver`. The dev server is single-threaded, not meant for production traffic. Add `gunicorn` to `requirements.txt` first.

--

<!-- .slide: class="w3b-dark" -->
### `.dockerignore`

```
# .dockerignore
.venv/
__pycache__/
*.pyc
.env
.git/
```

The same idea as `.gitignore`, applied to what gets copied into the image. `COPY . .` on the previous slide would otherwise drag your entire `.venv` folder, and possibly a `.env` file with real secrets in it, into the built image. Smaller image, and one less way to accidentally ship a secret.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">01 · Building and running it locally</span>

## Test the image before you deploy it

```bash
docker build -t campus-backend .
docker run -p 8000:8000 --env-file .env campus-backend
```

If it doesn't run correctly here, it won't run correctly on Render either. This step exists specifically to catch that before you're debugging it on a live server with a slower feedback loop.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Environment variables</span>

## Secrets don't belong in your code

```python
# settings.py
import os

SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]
DEBUG = os.environ.get("DJANGO_DEBUG", "False") == "True"
```

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">02 · Environment variables, continued</span>

## The database connection, too

```python
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.postgresql",
        "NAME": os.environ["DB_NAME"],
        "USER": os.environ["DB_USER"],
        "PASSWORD": os.environ["DB_PASSWORD"],
        "HOST": os.environ["DB_HOST"],
        "PORT": os.environ.get("DB_PORT", "5432"),
    }
}
```

<div class="w3b-callout warn">If your database password is sitting in `settings.py` as a plain string right now, this is the fix. It goes in an environment variable, never committed to Git.</div>

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">02 · Local `.env` for development</span>

## Keeping local and production settings the same shape

```bash
pip install python-dotenv
```

```python
# manage.py, top of file
from dotenv import load_dotenv
load_dotenv()
```

```
# .env, never committed
DJANGO_SECRET_KEY=dev-only-secret-not-for-production
DJANGO_DEBUG=True
DB_NAME=campus_backend
```

Add `.env` to `.gitignore` before your first commit with this in place, not after.

--

<!-- .slide: class="w3b-dark" -->
### `os.environ[]` vs. `os.environ.get()`

```python
SECRET_KEY = os.environ["DJANGO_SECRET_KEY"]           # crashes loudly if missing
DEBUG = os.environ.get("DJANGO_DEBUG", "False")          # falls back to a default
```

Use `[]` for anything the app genuinely cannot run without, a missing `SECRET_KEY` should crash immediately and obviously, not fail mysteriously later. Use `.get()` with a sensible default for anything optional. Choosing the wrong one either hides a real misconfiguration or makes a trivial setting mandatory for no reason.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · Deploying to Render</span>

## From GitHub push to live URL

1. Push your project to GitHub, `Dockerfile` at the repo root
2. On Render: **New > Web Service**, connect the repo
3. Render detects the `Dockerfile` automatically, no build command needed
4. Add a **PostgreSQL** instance from Render's dashboard, copy its connection details into your service's environment variables
5. Deploy. Render builds the image and gives you a live URL

Railway follows the same shape: connect the repo, add a Postgres plugin, set environment variables, deploy.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Migrations after deploy</span>

## They don't run automatically

```bash
# Run as a one-off command from Render's dashboard, or SSH into the service
python manage.py migrate
```

Your Dockerfile builds the image and starts `gunicorn`, it doesn't touch the database on its own. The first deploy will boot successfully and then 500 on every request that touches a model, because the tables don't exist yet. Running `migrate` once, manually, against the live database is a normal part of a first deploy, not a sign something's broken.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">03 · `ALLOWED_HOSTS`</span>

## Django rejecting your own live site

```python
# settings.py
ALLOWED_HOSTS = [
    "campus-backend.onrender.com",
    "localhost",
    "127.0.0.1",
]
```

Django refuses every request with a 400 if the host header doesn't match this list, a deliberate security check against a class of attack called host header injection. Forgetting to add your Render domain here is the single most common "why does my live site show a 400" question in Week 10.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">03 · Static files, confirmed</span>

## Trust the build log, not assumption

```
==> Running 'python manage.py collectstatic --noinput'
132 static files copied to '/app/staticfiles'.
```

`collectstatic`, already in your Dockerfile, gathers every static file into one folder Django (or a dedicated static file server) can serve in production. Check the build log for this exact line after every deploy, an empty or missing static folder is a silent failure, your site loads, just with no CSS.

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">04 · When a deploy fails</span>

## Reading the logs, not guessing

Render's dashboard shows build logs and runtime logs separately. A build failure means something went wrong installing dependencies or running `collectstatic`, read from the top, the first error is usually the real one. A runtime failure, the build succeeded but the site 500s, means checking the runtime logs instead, which show the actual Django traceback exactly like a local error would.

<div class="w3b-callout">Guessing what broke wastes more time than reading fifteen seconds of the actual log. This is true at every stage of this cohort, doubly true once you can't just look at your own terminal.</div>

---

<!-- .slide: class="w3b-violet" -->
<span class="eyebrow">Your project: LeadScout</span>

## Week 10 piece: putting the crawler online

Dockerize and deploy LeadScout the same way, with one honest caveat worth sitting with.

<div class="w3b-callout warn">A crawl that visits 50 pages and checks 50 email addresses over SMTP can take minutes. Running that synchronously inside an API request will time out on most hosting platforms, Render included.</div>

For this week, deploy the read side: the `/api/leads/` and `/api/domains/` endpoints, backed by whatever your local crawl has already found. Triggering a live crawl *from* the deployed API, without it timing out, is exactly what Week 12's background task queue is for. Don't try to solve that problem this week, just notice it.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Saturday's project</span>

## Deploy your API project to a live URL

1. `Dockerfile` builds and runs cleanly, locally, before you touch Render
2. All secrets in environment variables, nothing hardcoded, `.env` git-ignored
3. Deployed to Render or Railway, with a managed Postgres instance
4. `ALLOWED_HOSTS` updated, migrations run against the live database
5. At least one endpoint tested against the live URL in Postman, not just localhost

---

<!-- .slide: class="w3b-dark" -->
<span class="eyebrow">Key takeaways</span>

## What should stick from this week

- Docker packages your app so "works on my machine" stops being a meaningful excuse. `.dockerignore` keeps secrets and bloat out of the image.
- `gunicorn`, never `runserver`, for anything that isn't your own laptop.
- Secrets live in environment variables, checked in nowhere, not even in a `.env` file that accidentally gets committed.
- Migrations, `ALLOWED_HOSTS`, and static files are the three things that catch almost everyone on their first deploy. Check all three before assuming something's broken, then read the actual logs.

---

<!-- .slide: class="w3b-light" -->
<span class="eyebrow">Next week</span>

## Week 11: Testing & Documentation

Unit testing with pytest. API testing in DRF. Generating OpenAPI and Swagger docs. Saturday: write and publish API docs for your deployed project.

<div class="w3b-callout">Your API is live now. Next week is about proving it actually works, and making that provable to someone who isn't you.</div>
