# 🐍 How to Build a Django Project

A complete guide to building a Django project from scratch - including diagrams, explanations, and step-by-step commands.

Use `<project_name>` and `<app_name>` to choose your own names.

---

# 📑 Table of Contents

- [🎨 Overview Diagram](#-overview-diagram)
- [1️⃣ Prepare Your Environment](#1️⃣-prepare-your-environment)
- [2️⃣ Create Your Django Project](#2️⃣-create-your-django-project)
- [3️⃣ Create a Django App](#3️⃣-create-a-django-app)
- [4️⃣ Add View & URL](#4️⃣-add-view--url)
- [🌐 URL Flow — Diagram & Explanation](#-url-flow--diagram--explanation)
- [5️⃣ Create a Model & Apply Migrations](#5️⃣-create-a-model--apply-migrations)
- [6️⃣ Create Superuser & Use Admin](#6️⃣-create-superuser--use-admin)
- [🏁 Final Overview Diagram](#-final-overview-diagram)
- [🎉 Completion](#-completion)

---

# 🎨 Overview Diagram

```mermaid
flowchart TD
    A[Setup Environment<br/>venv + install Django] --> B[Create Project<br/>django-admin startproject]
    B --> C[Create App<br/>startapp]
    C --> D[Add Views & URLs]
    D --> E[Create Models]
    E --> F[Run Migrations]
    F --> G[Create Superuser & Use Admin]
```

---

# 1️⃣ Prepare Your Environment

### 🔧 Upgrade Python tools
```bash
python -m pip install --upgrade pip setuptools wheel
```

### 🏗️ Create a virtual environment
```bash
python -m venv venv
```

### 🚦 Activate it
```bash
# macOS / Linux
source venv/bin/activate

# Windows PowerShell
venv\Scripts\Activate.ps1

# Windows CMD
venv\Scripts\activate.bat
```

### 📦 Install Django
```bash
pip install django
```

### 🧾 Save installed packages
```bash
pip freeze > requirements.txt
```

---

## 📁 Environment Diagram

```
project-folder/
│
├── venv/                 (your Python sandbox)
├── requirements.txt      (saved packages)
└── ...                   (other project files)
```

---

# 2️⃣ Create Your Django Project

```bash
django-admin startproject <project_name> .
```

### ▶️ Run your server
```bash
python manage.py runserver
```

Visit:
```
http://127.0.0.1:8000/
```

---

## 📦 Project Structure

```
<project_root>/
│
├── <project_name>/
│     ├── settings.py
│     ├── urls.py
│     ├── asgi.py
│     ├── wsgi.py
│     └── __init__.py
│
├── manage.py
└── requirements.txt
```

---

# 3️⃣ Create a Django App

```bash
python manage.py startapp <app_name>
```

Add it to `<project_name>/settings.py`:

```python
INSTALLED_APPS = [
    "<app_name>",
]
```

---

## 🧩 App Structure

```
<app_name>/
│
├── views.py
├── models.py
├── urls.py
├── admin.py
├── tests.py
└── apps.py
```

---

# 4️⃣ Add View & URL

### 🖥️ Create a view  
`<app_name>/views.py`
```python
from django.http import HttpResponse

def home(request):
    return HttpResponse("Hello, Django!")
```

### 🔀 Create app URLs  
`<app_name>/urls.py`
```python
from django.urls import path
from . import views

urlpatterns = [
    path("", views.home, name="home"),
]
```

### 🔗 Connect app URLs to project  
`<project_name>/urls.py`
```python
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("<app_name>.urls")),
]
```

---

# 🌐 URL Flow — Diagram & Explanation

```mermaid
sequenceDiagram
    Browser->>Project URLs: /
    Project URLs->>App URLs: include("<app_name>.urls")
    App URLs->>Views: home()
    Views-->>Browser: "Hello, Django!"
```

---

This diagram shows **how Django decides what to display** when someone visits your website.

### 🔹 1. Browser → Project URLs  
The user visits `/`.  
Django checks `<project_name>/urls.py` to see who should handle the request.

### 🔹 2. Project URLs → App URLs  
Because you added:

```python
path("", include("<app_name>.urls"))
```

Django hands the request to:  
`<app_name>/urls.py`

### 🔹 3. App URLs → View  
The app URL pattern:

```python
path("", views.home)
```

tells Django to run the `home()` view.

### 🔹 4. View → Browser  
Your view returns:

```python
HttpResponse("Hello, Django!")
```

Django sends this to the browser.

### 💡 Summary  
**Browser → Project URLs → App URLs → View → Browser**  
Every Django page follows this path.

---

# 5️⃣ Create a Model & Apply Migrations

### Define a model  
`<app_name>/models.py`
```python
from django.db import models

class Item(models.Model):
    name = models.CharField(max_length=100)

    def __str__(self):
        return self.name
```

### Create migration files
```bash
python manage.py makemigrations
```

### Apply migrations
```bash
python manage.py migrate
```

### Optional: Register model in admin  
`<app_name>/admin.py`
```python
from django.contrib import admin
from .models import Item

admin.site.register(Item)
```

---

## 🗄️ Model → Database Diagram

```
Item Model
 ├── name : CharField(100)
 └── __str__()
      ↓
makemigrations
      ↓
0001_initial.py (migration file)
      ↓
migrate
      ↓
Database table created ✔
```

---

# 6️⃣ Create Superuser & Use Admin

### Create superuser
```bash
python manage.py createsuperuser
```

### Run server
```bash
python manage.py runserver
```

Visit:
```
http://127.0.0.1:8000/admin/
```

Login with your admin credentials.

---

# 🏁 Final Overview Diagram

```mermaid
graph LR
    A[Project Created] --> B[App Created]
    B --> C[Views & URLs Added]
    C --> D[Models Created]
    D --> E[Migrations Applied]
    E --> F[Superuser Created]
    F --> G[Admin Panel Working]
```

---

# 🎉 Completion

You've built:

- A Django project  
- A working app  
- A homepage view  
- URL routing  
- A database model  
- Migrations  
- A superuser  
- A working admin panel  

You now have the full foundation for any future Django project! 🚀
