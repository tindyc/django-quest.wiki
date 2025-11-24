# Django Concepts – Beginner Guide

## 📌 Table of Contents
- [🧠 How Django Works (The Big Picture)](#-how-django-works-the-big-picture)
- [🗂 Django Project Structure](#-django-project-structure)
- [🔌 URLs, Views & Templates](#-urls-views--templates)
- [🗃 Models & Databases](#-models--databases)
- [🔄 Understanding Migrations](#-understanding-migrations)
- [👑 Django Admin](#-django-admin)
- [🎨 Django Templates](#-django-templates)
- [📦 Static Files Guide](#-static-files-guide)
- [🤝 Forms (Beginner Guide)](#-forms-beginner-guide)
- [🔐 Authentication Basics](#-authentication-basics)
- [📚 Django Glossary](#-django-glossary)
- [🐞 Common Errors & Fixes](#-common-errors--fixes)

## 🧠 How Django Works (The Big Picture)
Django follows the **MVT Pattern**:

```
Browser → URL → View → Model → Template → Browser
```

### 🔍 What each part does
| Part | Responsibility |
|------|----------------|
| **URL Router** | Decides *which view* handles a request |
| **View** | Python logic — gets data, prepares output |
| **Model** | Defines and interacts with database tables |
| **Template** | Turns Python data into HTML |
| **Response** | Final HTML sent back to the browser |

### Simple Flow Diagram
```
[User Clicks] → [URL Pattern] → [View] → [Model/DB]
                                   ↓
                              [Template HTML]
                                   ↓
                              [Browser Output]
```

## 🗂 Django Project Structure
When you create a project:

```
django-admin startproject myproject
```

Structure:

```
myproject/
    manage.py
    myproject/
        settings.py
        urls.py
        asgi.py
        wsgi.py
```

### 📌 What each file does
- **manage.py** → project command tool  
- **settings.py** → config  
- **urls.py** → routing  
- **asgi.py/wsgi.py** → deployment  

## 🔌 URLs, Views & Templates
Three pieces working together:

### 1. URL
```python
path("hello/", views.hello_page)
```

### 2. View
```python
def hello_page(request):
    return render(request, "hello.html", {"name": "Student"})
```

### 3. Template
```html
<h1>Hello {{ name }}!</h1>
```

## 🗃 Models & Databases
Example:

```python
class Post(models.Model):
    title = models.CharField(max_length=100)
    content = models.TextField()
```

Creates table:

```
post
 ├── id
 ├── title
 └── content
```

## 🔄 Understanding Migrations
Create migrations:
```
python manage.py makemigrations
```

Apply:
```
python manage.py migrate
```

### Common issues
| Issue | Fix |
|-------|-----|
| table doesn’t exist | run migrate |
| no changes detected | save file + makemigrations |

## 👑 Django Admin
Register model:

```python
admin.site.register(Post)
```

Create superuser:
```
python manage.py createsuperuser
```

## 🎨 Django Templates
- Variables: `{{ post.title }}`
- Tags: `{% for ... %}`
- Inheritance: `{% extends "base.html" %}`

## 📦 Static Files Guide
Load static:
```html
{% load static %}
```

Use:
```html
<link rel="stylesheet" href="{% static 'css/style.css' %}">
```

## 🤝 Forms (Beginner Guide)
HTML Form:
```html
<form method="POST">
  {% csrf_token %}
  <input type="text" name="title" />
</form>
```

View:
```python
if request.method == "POST":
    title = request.POST["title"]
```

## 🔐 Authentication Basics
Built-in login, logout, users:
```python
from django.contrib.auth import authenticate, login
```

## 📚 Django Glossary
| Term | Meaning |
|------|---------|
| Model | Python → DB table |
| View | Logic |
| Template | HTML with tags |
| Migration | DB change file |

## 🐞 Common Errors & Fixes
| Error | Fix |
|-------|-----|
| Template not found | wrong path |
| Static not loading | missing `{% load static %}` |
