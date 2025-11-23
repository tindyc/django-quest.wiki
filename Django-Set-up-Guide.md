# 🐍 How to Build a Django Project

A complete guide to building a Django project from scratch - including diagrams, explanations, and step-by-step commands.

Use `<project_name>` and `<app_name>` to choose your own names.

---

![Django Quest](https://img.shields.io/badge/Django_Quest-Learning_Guide-44aa44?style=for-the-badge&logo=python&logoColor=white)

You can use this guide to build **any** Django project. The blog example is just there to make things concrete.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Prepare Your Environment](#prepare-your-environment)
- [Create the Django Project](#create-the-django-project)
- [Understand the Project Structure](#understand-the-project-structure)
- [Create a Django App](#create-a-django-app)
- [Add Your First View and URL](#add-your-first-view-and-url)
- [How Django Handles a Request](#how-django-handles-a-request)
- [Create a Model (BlogPost example)](#create-a-model-blogpost-example)
- [Apply Migrations](#apply-migrations)
- [Use the Admin Site](#use-the-admin-site)
- [Show Blog Posts on a Page (List view)](#show-blog-posts-on-a-page-list-view)
- [Add a Blog Post Detail Page](#add-a-blog-post-detail-page)
- [Full Request–Response Flow Diagrams](#full-requestresponse-flow-diagrams)
- [Use a Base Template with Django Template Inheritance](#use-a-base-template-with-django-template-inheritance)
- [Congratulations](#congratulations)

---

## Project Overview

You will build a **small blog-style site** that has:

- A Django project  
- One app (you choose the name, e.g. `blog`, `main`, `core`)  
- A `BlogPost` model  
- A list page that shows all posts  
- A detail page that shows one post  

Under the hood you’ll learn how Django uses:

- **Python functions** → views  
- **Python classes** → models  
- **Modules & imports** → `from x import y`  
- **URLs** → routing  
- **Templates** → HTML with placeholders  
- **The ORM** → `BlogPost.objects.all()` to talk to the database  

---

## Prepare Your Environment

All commands below are run **inside your project folder** in a terminal.

### 1. Create a project folder

You can call it anything, e.g.:

```text
django-quest-project/
```

Open your terminal in that folder.

---

### 2. Create a virtual environment

```bash
python -m venv venv
```

**What this does:**

- Runs Python (`python`)
- Tells it to use the built-in `venv` module (`-m venv`)
- Creates a folder called `venv` that contains an **isolated Python environment**

This means any packages you install (like Django) are kept **separate from your system Python**, which makes things safer and more predictable.

Your folder now looks like:

```text
django-quest-project/
├── venv/
└── (nothing else yet)
```

---

### 3. Activate the virtual environment

On **macOS / Linux**:

```bash
source venv/bin/activate
```

On **Windows PowerShell**:

```bash
venv\Scripts\Activate.ps1
```

After activation, your terminal prompt should start with something like:

```text
(venv) >
```

**Why this matters:**

- It tells your shell: “Use the Python that lives in `venv/`, not the global one.”
- Every `python` and `pip` command now belongs to this project.

---

### 4. Upgrade `pip` (optional but recommended)

```bash
python -m pip install --upgrade pip
```

**Why:**

- `pip` is the package installer for Python.
- A newer `pip` understands more modern packages and avoids some common errors.

---

### 5. Install Django

```bash
pip install django
```

**What this does:**

- Downloads the `django` package from the Python Package Index (PyPI)
- Installs it into your active virtual environment

You can confirm:

```bash
python -m django --version
```

---

### 6. Save your dependencies

```bash
pip freeze > requirements.txt
```

This creates a file:

```text
django-quest-project/
├── venv/
└── requirements.txt
```

`requirements.txt` is a **list of all installed packages** and their versions.  
Later, someone can re-create your environment with:

```bash
pip install -r requirements.txt
```

---

## Create the Django Project

Run this in your project folder (with the venv activated):

```bash
django-admin startproject <project_name> .
```

Replace `<project_name>` with whatever you like, e.g. `config`, `mysite`, `project`.

The `.` at the end means:

> “Create the project files **here**, not in a new nested folder.”

Now your folder looks like:

```text
django-quest-project/
├── venv/
├── requirements.txt
├── manage.py
└── <project_name>/
    ├── __init__.py
    ├── asgi.py
    ├── settings.py
    ├── urls.py
    └── wsgi.py
```

---

## Understand the Project Structure

### `manage.py`

- A small script that helps you run Django commands.
- You’ll use it for things like:
  - `python manage.py runserver`
  - `python manage.py migrate`
  - `python manage.py startapp`

### `<project_name>/settings.py`

- A **Python module** (a `.py` file) that stores configuration:
  - Installed apps  
  - Database settings  
  - Templates, static files, etc.

### `<project_name>/urls.py`

- Defines the **URL patterns** at the project level.
- It decides which app handles which URL paths.

### `<project_name>/wsgi.py` / `asgi.py`

- Entry points for web servers (not important for beginners, but used when deploying).

---

## Create a Django App

Now create an app for your features (e.g. blog, tasks, portfolio):

```bash
python manage.py startapp <app_name>
```

Example:

```bash
python manage.py startapp blog
```

This creates:

```text
<app_name>/
├── __init__.py
├── admin.py
├── apps.py
├── migrations/
│   └── __init__.py
├── models.py
├── tests.py
└── views.py
```

### What these files are:

- `views.py` → Python functions or classes that handle requests (“controllers”)  
- `models.py` → Python classes that define your database tables  
- `admin.py` → Hooks to customise the Django admin interface  
- `apps.py` → Configuration for this app  
- `migrations/` → Files that describe how to change your database over time  

---

### Register your app in settings

Open:

```text
<project_name>/settings.py
```

Find `INSTALLED_APPS` and add your app **as a string**:

```python
INSTALLED_APPS = [
    # built-in Django apps...
    "<app_name>",
]
```

This tells Django:

> “This app exists, load its models, admin configuration, and signals.”

---

## Add Your First View and URL

### 1. Create a basic view function

Open:

```text
<app_name>/views.py
```

Add:

```python
from django.http import HttpResponse  # imports the HttpResponse class

def home(request):
    # A basic view function.
    # - 'request' is a Python object that represents the HTTP request.
    # - We return an HttpResponse object with simple text.
    return HttpResponse("Hello, Django Quest!")
```

**Python concept:**

- A **function** is defined with `def`.  
- `home` is the function name.  
- `request` is a parameter (a value passed in) representing the incoming HTTP request.  
- `return` sends back the response.

Later, when you add templates and a base layout, you’ll update this view to render a real HTML page instead of plain text.

---

### 2. Create `urls.py` for the app

Create this new file:

```text
<app_name>/urls.py
```

Add:

```python
from django.urls import path
from . import views  # import your views module from the same package

urlpatterns = [
    path("", views.home, name="home"),
]
```

**What this means:**

- `urlpatterns` is a list of URL patterns.  
- `path("", views.home, name="home")`:
  - `""` = the root of this app (e.g. `/`)  
  - `views.home` = call the `home` function when that path is requested  
  - `name="home"` = gives this URL a name you can refer to in templates  

---

### 3. Connect the app URLs to the project URLs

Open:

```text
<project_name>/urls.py
```

At the top, add:

```python
from django.urls import path, include
```

Make sure `urlpatterns` looks like:

```python
urlpatterns = [
    path("", include("<app_name>.urls")),
]
```

Now Django knows:

> “For any URL starting at `/`, look inside `<app_name>/urls.py` for more patterns.”

---

### 4. Run the development server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/
```

You should see:

```text
Hello, Django Quest!
```

If yes → your first view & URL are working 🎉

---

## How Django Handles a Request

High-level flow:

```text
Browser → Project URLs → App URLs → View → Response → Browser
```

Diagram:

```mermaid
sequenceDiagram
    Browser->>Project URLs: GET /
    Project URLs->>App URLs: include("<app_name>.urls")
    App URLs->>Views: home()
    Views-->>Browser: "Hello, Django Quest!"
```

- **Browser** sends an HTTP request  
- **Project URLs** decide which app handles it  
- **App URLs** pick a specific view  
- **View** runs Python code and returns a response  
- **Browser** displays the response  

---

## Create a Model (BlogPost example)

Now we’ll use a **BlogPost** as an example of a model.  
You can adapt the pattern for *any* type of data (tasks, products, notes, etc.).

Open:

```text
<app_name>/models.py
```

Add:

```python
from django.db import models  # import Django's model base classes

class BlogPost(models.Model):
    # A simple blog post model example.
    # Each instance (row) represents one blog post.
    title = models.CharField(max_length=200)
    content = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self):
        # This controls how the object is shown in the admin
        # and in other places. We return the title.
        return self.title
```

### Python & Django concepts here:

- `class BlogPost(models.Model):`  
  - Defines a **class** called `BlogPost`  
  - Inherits from `models.Model` → makes it a Django model (backed by a database table)

- `title = models.CharField(max_length=200)`  
  - Defines a **field** (column) named `title`  
  - `CharField` = short text  
  - `max_length=200` = validation rule and DB column size  

- `content = models.TextField()`  
  - Longer, unbounded text  

- `created_at = models.DateTimeField(auto_now_add=True)`  
  - Stores date & time when the post was created  
  - `auto_now_add=True` → automatically set on creation  

- `__str__` method:  
  - Special Python method used when printing the object  
  - Returning `self.title` makes it readable in admin  

---

## Apply Migrations

Django doesn’t change the database automatically when you edit models.  
Instead, you generate and apply **migrations**.

### 1. Make migrations

```bash
python manage.py makemigrations
```

This looks at your `models.py` and creates a migration file inside:

```text
<app_name>/migrations/
    0001_initial.py
```

This is like a **recipe** describing how to create the table for `BlogPost`.

---

### 2. Apply migrations

```bash
python manage.py migrate
```

This applies all outstanding migrations to your database (by default, SQLite).

Now your database has a table for `BlogPost`.

---

### Migration flow diagram

```text
Edit models.py
      ↓
makemigrations  → produce migration files
      ↓
migrate         → change the actual database
```

---

## Use the Admin Site

Django comes with a built-in admin interface to manage your models.

### 1. Register your model in admin

Open:

```text
<app_name>/admin.py
```

Add:

```python
from django.contrib import admin
from .models import BlogPost  # import the model you created

admin.site.register(BlogPost)
```

This tells Django:

> “Show BlogPost in the admin interface so I can add, edit, and delete posts.”

---

### 2. Create a superuser account

```bash
python manage.py createsuperuser
```

You’ll be asked for:

- Username  
- Email (optional)  
- Password (type carefully; it won’t show as you type)  

---

### 3. Log in to admin

Run the server (if not running):

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000/admin/
```

Log in with your superuser account and you should see **Blog posts** (or similar) in the list.

Click it and add a few posts.

---

## Show Blog Posts on a Page (List view)

Now you’ll show these posts on a normal page (not just in admin).

### 1. Create the list view

Open:

```text
<app_name>/views.py
```

Add below your `home` view:

```python
from django.shortcuts import render
from .models import BlogPost

def blog_list(request):
    # Show a list of all blog posts.
    posts = BlogPost.objects.all().order_by("-created_at")
    # 'objects' is the model manager. '.all()' returns a QuerySet (like a list from the DB).
    # '.order_by("-created_at")' sorts newest first.

    context = {
        "posts": posts,
    }

    return render(request, "<app_name>/blog_list.html", context)
```

**Concepts:**

- `BlogPost.objects` → the **manager** that lets you query the database  
- `.all()` → get all rows  
- `.order_by()` → sort them  
- `render(request, template_name, context)`:
  - Turns a template and data into an `HttpResponse`  
  - `context` is a dictionary mapping names to Python objects  

---

### 2. Add a URL pattern for the list view

Open:

```text
<app_name>/urls.py
```

Update:

```python
from django.urls import path
from . import views

urlpatterns = [
    path("", views.home, name="home"),
    path("blog/", views.blog_list, name="blog_list"),
]
```

Now:

- `/` → `home` view  
- `/blog/` → `blog_list` view  

---

### 3. Create the template for the blog list

Create the folder structure:

```text
<app_name>/
└── templates/
    └── <app_name>/
        └── blog_list.html
```

So the full path is:

```text
<app_name>/templates/<app_name>/blog_list.html
```

Now edit `blog_list.html` (initial, standalone version):

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Blog Posts</title>
  </head>
  <body>
    <h1>Blog Posts</h1>

    {% if posts %}
      {% for post in posts %}
        <article>
          <h2>
            <a href="{% url 'blog_detail' post.id %}">
              {{ post.title }}
            </a>
          </h2>
          <p><em>Published: {{ post.created_at|date:"F j, Y" }}</em></p>
          <p>{{ post.content|truncatechars:150 }}</p>
          <hr />
        </article>
      {% endfor %}
    {% else %}
      <p>No posts yet. Log into the admin and create one.</p>
    {% endif %}
  </body>
</html>
```

**Template concepts:**

- `{% for post in posts %}` → loops through the `posts` list from the view  
- `{{ post.title }}` → prints the `title` field of each `BlogPost`  
- `|truncatechars:150` → filter to shorten long content  

You’ll later refactor this template to use a shared `base.html` layout, but this standalone version is a good first step.

---

### 4. Test the list page

Ensure server is running:

```bash
python manage.py runserver
```

Visit:

```text
http://127.0.0.1:8000/blog/
```

You should now see your blog posts listed 🎉

---

## Add a Blog Post Detail Page

Now we want:

- `/blog/` → list of posts  
- `/blog/3/` → details for the post with ID 3  

### 1. Detail view

Open:

```text
<app_name>/views.py
```

Add:

```python
from django.shortcuts import get_object_or_404

def blog_detail(request, post_id):
    # Show a single blog post.
    # 'post_id' comes from the URL.
    post = get_object_or_404(BlogPost, id=post_id)
    # get_object_or_404 tries to find the BlogPost with this id.
    # If not found, it returns a 404 page automatically.

    context = {
        "post": post,
    }

    return render(request, "<app_name>/blog_detail.html", context)
```

**Concepts:**

- `get_object_or_404(Model, **lookup)`:
  - Runs a query  
  - If no result → raises a 404 (page not found)  
- Here, `post_id` is a function parameter, passed in from the URL.

---

### 2. URL pattern for detail view

Open:

```text
<app_name>/urls.py
```

Update:

```python
urlpatterns = [
    path("", views.home, name="home"),
    path("blog/", views.blog_list, name="blog_list"),
    path("blog/<int:post_id>/", views.blog_detail, name="blog_detail"),
]
```

**Concepts:**

- `"blog/<int:post_id>/"`:
  - `<int:post_id>` is a **path converter**.  
  - It captures a number from the URL and passes it as the `post_id` argument to `blog_detail`.  

Example:

- URL `/blog/5/` → `post_id = 5`

---

### 3. Detail template

Create:

```text
<app_name>/templates/<app_name>/blog_detail.html
```

Add (initial, standalone version):

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>{{ post.title }}</title>
  </head>
  <body>
    <p><a href="{% url 'blog_list' %}">← Back to all posts</a></p>

    <article>
      <h1>{{ post.title }}</h1>
      <p><em>Published: {{ post.created_at|date:"F j, Y, H:i" }}</em></p>
      <p>{{ post.content }}</p>
    </article>
  </body>
</html>
```

---

### 4. Confirm the flow

- Visit `/blog/`  
- Click a post title  
- You should be taken to `/blog/<id>/` showing the full post  

---

## Full Request–Response Flow Diagrams

### Blog list (`/blog/`)

```mermaid
sequenceDiagram
    Browser->>Project URLs: GET /blog/
    Project URLs->>App URLs: include("<app_name>.urls")
    App URLs->>Views: blog_list()
    Views->>Database: BlogPost.objects.all()
    Database-->>Views: QuerySet[BlogPost,...]
    Views-->>Browser: Rendered blog_list.html
```

---

### Blog detail (`/blog/<id>/`)

```mermaid
sequenceDiagram
    Browser->>Project URLs: GET /blog/3/
    Project URLs->>App URLs: include("<app_name>.urls")
    App URLs->>Views: blog_detail(post_id=3)
    Views->>Database: BlogPost.objects.get(id=3)
    Database-->>Views: BlogPost
    Views-->>Browser: Rendered blog_detail.html
```

---

## Use a Base Template with Django Template Inheritance

By now you have:

- A homepage (`home` view)
- A blog list page at `/blog/`
- A blog detail page at `/blog/<id>/`
- Templates: `blog_list.html` and `blog_detail.html`

Each template currently has its **own full HTML structure**:

- `<!DOCTYPE html>`  
- `<html>`, `<head>`, `<body>`  
- Page title  
- Layout / header / footer  

This works, but it means you are **repeating the same HTML** on every page.  
Django gives you a better way: **template inheritance**.

With template inheritance you:

- Create **one base layout** (e.g. `base.html`)  
- Put shared HTML and navigation there  
- Let other templates **extend** it and fill in only what changes (title + content)

You’ll also upgrade your `home` view so it uses the same layout as your blog pages.

---

### 1. Create a branded `base.html`

Create this file:

```text
<app_name>/templates/<app_name>/base.html
```

For example, if your app is called `blog`, the path will be:

```text
blog/templates/blog/base.html
```

Add:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>{% block title %}Django Quest{% endblock %}</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <style>
      :root {
        --dq-bg: #050816;
        --dq-panel: #0b1020;
        --dq-accent: #22c55e;
        --dq-accent-soft: rgba(34, 197, 94, 0.15);
        --dq-text: #e5e7eb;
        --dq-muted: #9ca3af;
      }

      * {
        box-sizing: border-box;
      }

      body {
        margin: 0;
        min-height: 100vh;
        font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI",
          sans-serif;
        background: radial-gradient(circle at top, #111827, #020617 55%);
        color: var(--dq-text);
        display: flex;
        flex-direction: column;
      }

      .dq-shell {
        max-width: 960px;
        margin: 0 auto;
        padding: 1.5rem 1rem 2.5rem;
        width: 100%;
      }

      header.dq-header {
        background: linear-gradient(135deg, #111827, #020617);
        border-radius: 1.25rem;
        padding: 1.25rem 1.5rem;
        border: 1px solid rgba(148, 163, 184, 0.35);
        box-shadow: 0 18px 45px rgba(15, 23, 42, 0.75);
        margin-bottom: 1.75rem;
      }

      .dq-brand-row {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 1rem;
        flex-wrap: wrap;
      }

      .dq-logo-mark {
        display: inline-flex;
        align-items: center;
        justify-content: center;
        width: 40px;
        height: 40px;
        border-radius: 999px;
        background: radial-gradient(circle at 30% 20%, #4ade80, #16a34a 55%, #052e16);
        box-shadow: 0 0 0 1px rgba(21, 128, 61, 0.6),
          0 14px 30px rgba(22, 163, 74, 0.6);
        font-weight: 700;
        color: white;
        letter-spacing: 0.08em;
        font-size: 0.8rem;
      }

      .dq-title-block h1 {
        font-size: 1.45rem;
        margin: 0;
        letter-spacing: 0.03em;
      }

      .dq-title-block p {
        margin: 0.25rem 0 0;
        font-size: 0.9rem;
        color: var(--dq-muted);
      }

      .dq-badge {
        padding: 0.4rem 0.75rem;
        border-radius: 999px;
        background: var(--dq-accent-soft);
        color: var(--dq-accent);
        font-size: 0.75rem;
        font-weight: 600;
        border: 1px solid rgba(34, 197, 94, 0.45);
        white-space: nowrap;
      }

      nav.dq-nav {
        margin-top: 1rem;
        display: flex;
        flex-wrap: wrap;
        gap: 0.75rem;
        font-size: 0.9rem;
      }

      nav.dq-nav a {
        color: var(--dq-text);
        text-decoration: none;
        padding: 0.35rem 0.7rem;
        border-radius: 999px;
        border: 1px solid transparent;
      }

      nav.dq-nav a:hover {
        border-color: rgba(148, 163, 184, 0.6);
        background: rgba(15, 23, 42, 0.9);
      }

      nav.dq-nav a.dq-primary {
        background: var(--dq-accent);
        color: #022c22;
        font-weight: 600;
        box-shadow: 0 12px 25px rgba(34, 197, 94, 0.28);
      }

      main.dq-main {
        background: rgba(15, 23, 42, 0.92);
        border-radius: 1.25rem;
        padding: 1.5rem 1.6rem 1.8rem;
        border: 1px solid rgba(30, 64, 175, 0.5);
        box-shadow: 0 18px 45px rgba(15, 23, 42, 0.85);
      }

      footer.dq-footer {
        margin-top: 1.5rem;
        padding: 1.1rem 1.4rem 0.2rem;
        border-radius: 1.25rem;
        border: 1px solid rgba(55, 65, 81, 0.8);
        background: radial-gradient(circle at top left, #111827, #020617 60%);
        font-size: 0.8rem;
        color: var(--dq-muted);
      }

      .dq-footer-row {
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 0.75rem;
        flex-wrap: wrap;
      }

      .dq-footer-row strong {
        color: var(--dq-accent);
      }

      .dq-footer-badge {
        display: inline-flex;
        align-items: center;
        gap: 0.4rem;
        padding: 0.25rem 0.6rem;
        border-radius: 999px;
        border: 1px solid rgba(148, 163, 184, 0.6);
        background: rgba(15, 23, 42, 0.9);
      }

      .dq-footer-badge span {
        font-size: 0.75rem;
      }

      @media (max-width: 640px) {
        header.dq-header,
        main.dq-main,
        footer.dq-footer {
          padding-left: 1.1rem;
          padding-right: 1.1rem;
        }
      }
    </style>
  </head>
  <body>
    <div class="dq-shell">
      <header class="dq-header">
        <div class="dq-brand-row">
          <div style="display: flex; gap: 0.85rem; align-items: center">
            <div class="dq-logo-mark">DQ</div>
            <div class="dq-title-block">
              <h1>Django Quest</h1>
              <p>Your guided path to a real Django project.</p>
            </div>
          </div>
          <div class="dq-badge">Learning Quest • In Progress</div>
        </div>

        <nav class="dq-nav">
          <a href="{% url 'home' %}" class="dq-primary">Home</a>
          <a href="{% url 'blog_list' %}">Blog</a>
        </nav>
      </header>

      <main class="dq-main">
        {% block content %}
        <!-- Each page will put its main content here -->
        {% endblock %}
      </main>

      <footer class="dq-footer">
        <div class="dq-footer-row">
          <p>
            Built as part of the <strong>Django Quest</strong> learning
            journey. Keep experimenting, keep shipping 🚀
          </p>
          <div class="dq-footer-badge">
            <span>🏅 Django Quest</span>
            <span>Beginner → Builder</span>
          </div>
        </div>
      </footer>
    </div>
  </body>
</html>
```

> Don’t worry if the CSS looks busy — the important Django parts are:
>
> - The `{% block title %}` and `{% block content %}` placeholders  
> - The `{% url 'home' %}` and `{% url 'blog_list' %}` links in the navigation  

All the styling just makes things look nicer.

---

### 2. Update `blog_list.html` to extend `base.html`

Open:

```text
<app_name>/templates/<app_name>/blog_list.html
```

Replace **all** the old HTML with:

```django
{% extends "<app_name>/base.html" %}

{% block title %}Blog Posts · Django Quest{% endblock %}

{% block content %}
  <h1>Blog Posts</h1>

  {% if posts %}
    {% for post in posts %}
      <article style="margin-bottom: 1.25rem;">
        <h2 style="margin-bottom: 0.25rem;">
          <a href="{% url 'blog_detail' post.id %}" style="color: #4ade80; text-decoration: none;">
            {{ post.title }}
          </a>
        </h2>
        <p style="margin: 0 0 0.35rem; font-size: 0.85rem; color: #9ca3af;">
          Published: {{ post.created_at|date:"F j, Y" }}
        </p>
        <p style="margin: 0; font-size: 0.95rem;">
          {{ post.content|truncatechars:150 }}
        </p>
      </article>
      <hr style="border-color: rgba(55,65,81,0.8); margin: 0.75rem 0 1.1rem;" />
    {% endfor %}
  {% else %}
    <p>No posts yet. Log into the admin and create one.</p>
  {% endif %}
{% endblock %}
```

Key bits:

- `{% extends "<app_name>/base.html" %}` → use the shared layout  
- `{% block title %}` → set the `<title>` for this page  
- `{% block content %}` → put this page’s main HTML into the `content` block from `base.html`  

Replace `<app_name>` with your actual app name (for example `blog`).

---

### 3. Update `blog_detail.html` to extend `base.html`

Open:

```text
<app_name>/templates/<app_name>/blog_detail.html
```

Replace everything with:

```django
{% extends "<app_name>/base.html" %}

{% block title %}{{ post.title }} · Django Quest{% endblock %}

{% block content %}
  <p style="margin-top: 0; margin-bottom: 0.75rem;">
    <a href="{% url 'blog_list' %}" style="text-decoration: none; color: #a5b4fc;">
      ← Back to all posts
    </a>
  </p>

  <article>
    <h1 style="margin-bottom: 0.3rem;">{{ post.title }}</h1>
    <p style="margin-top: 0; margin-bottom: 0.75rem; color: #9ca3af; font-size: 0.9rem;">
      Published: {{ post.created_at|date:"F j, Y, H:i" }}
    </p>
    <p style="margin: 0; font-size: 0.98rem;">{{ post.content }}</p>
  </article>
{% endblock %}
```

Again, replace `<app_name>` with your app name (e.g. `blog`).  
Now both list and detail pages use the same header, navigation, and footer from `base.html`.

---

### 4. Create a template for the homepage and update the `home` view

So far, your `home` view returns a plain `HttpResponse`.  
Let’s upgrade it to use the same `base.html` layout.

#### a) Create `home.html`

Create:

```text
<app_name>/templates/<app_name>/home.html
```

Add:

```django
{% extends "<app_name>/base.html" %}

{% block title %}Home · Django Quest{% endblock %}

{% block content %}
  <h1>Welcome to your Django Quest project</h1>
  <p>
    This is your starting hub. Use the navigation bar above to open your blog list,
    explore posts, or extend this app with your own ideas.
  </p>

  <ul>
    <li>✅ Django project and app created</li>
    <li>✅ BlogPost model and admin set up</li>
    <li>✅ List and detail pages wired up</li>
    <li>✨ Ready to add more features</li>
  </ul>
{% endblock %}
```

Remember to replace `<app_name>` with your app’s actual name.

#### b) Update `home` in `views.py`

Open:

```text
<app_name>/views.py
```

Change your `home` view from:

```python
from django.http import HttpResponse

def home(request):
    return HttpResponse("Hello, Django Quest!")
```

to:

```python
from django.shortcuts import render

def home(request):
    return render(request, "<app_name>/home.html")
```

If you already imported `render` earlier for `blog_list` / `blog_detail`, just reuse that import and update the function.

Now:

- `/` → uses `home.html` (and thus `base.html`)  
- `/blog/` → list page with the same layout  
- `/blog/<id>/` → detail page with the same layout  

Everything feels like one cohesive site.

---

### 5. Test the new template workflow

Make sure your server is running:

```bash
python manage.py runserver
```

Then visit:

- `http://127.0.0.1:8000/` → homepage  
- `http://127.0.0.1:8000/blog/` → list of posts  
- `http://127.0.0.1:8000/blog/1/` (or another ID) → detail page  

Check that:

- The navigation bar appears on every page  
- The Django Quest branding and footer appear consistently  
- The page titles (`<title>`) are different for each page  
- Content looks correct and no template errors are shown  

---

### 6. Why this pattern is used in real Django projects

Using a base template is **standard practice** because it:

- Keeps your HTML **DRY** (Don’t Repeat Yourself)  
- Makes it easy to change navigation or layout in **one place**  
- Helps your project scale as you add more pages  
- Matches how professional Django apps are structured

You now have a clean foundation to add:

- CSS and static files  
- More pages that all extend `base.html`  
- Consistent branding and layout across your site

---

## Congratulations

You now understand:

- How to **set up** a Django project  
- How **apps** fit inside projects  
- How **views**, **URLs**, and **templates** work together  
- How to define **models** and use **migrations**  
- How to use the **admin** to manage data  
- How to use Django’s **ORM** to query the database  
- How to build **list and detail views**  
- How to use a **Base Template with Django Template Inheritance**

With this foundation you can explore:

- Static files (CSS, JS, images)  
- Django forms (`forms.Form` / `forms.ModelForm`)  
- User authentication (login, signup, permissions)  
- Class-based views  
- REST APIs with Django REST Framework  

You’ve built the core of a **real, dynamic Django site**.  
From here, you can shape it into anything you like 🚀

---

# 🏅 Django Quest Badge  

![Django Quest](https://img.shields.io/badge/Quest_Complete-Django_Builder-44aa44?style=for-the-badge&logo=django&logoColor=white)
