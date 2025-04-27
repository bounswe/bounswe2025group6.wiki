# Django Quick-Start Guide

## 🐍 1.1 What is Django? 
Django is a high level Python web framework that enables rapid development of secure and maintainable websites.
It encourages clean, pragmatic design and follows the DRY (Don't Repeat Yourself) principle. Django is also MVT (Model, View, Template) architecture based.

## 🖥️ 1.2 Hold on, what is a web framework? 

A web framework is a server-side application framework which is designed to support the development of dynamic websites. With the help of a framework, you don’t have to handle the hassles of web development and its various components. Therefore, it makes the life of a web application developer much easier as they don’t have to code from scratch. There are various web development frameworks available in the market. Some of them are listed below:

- **Frontend frameworks**: ReactJS, Angular, Vue.js, Svelte
- **Backend frameworks**: Django, Ruby on Rails, Express.js, Flask, Spring Boot

## ⚙️ 1.3 MVT - MVC, what are they? 

Django follows the **MVT (Model-View-Template)** architecture, which is a slight variation of the more commonly known **MVC (Model-View-Controller)** pattern.

### MVC (Model-View-Controller):

- **Model**: Represents the data layer, handling the database interactions.
- **View**: Represents the user interface and display logic.
- **Controller**: Acts as an intermediary between the Model and the View, handling user input, processing requests, and updating the View accordingly.

### MVT (Model-View-Template)(in Django):
- **Model**: Just like in MVC, the Model represents the data layer. It defines the structure of your database (tables) and handles data-related logic.
- **View**:  In Django, the View handles the request processing logic and returns a response, either as JSON (for API responses) or other types of responses.
- **Template**: In Django, the Template is the part responsible for the presentation layer. It is the HTML file that renders the dynamic content, essentially the View in MVC.

### **Quick Note for React Frontend development:**  
In a typical Django setup with a React frontend, **Django will not render HTML templates directly**. Instead, Django will **serve JSON data through APIs**, and React will handle the frontend rendering.

### Key Differences btw MVC and MVT:

- In MVC, the **View** is the part that displays data, whereas in MVT, the **Template** handles rendering data into HTML.
- In Django, the **Controller** concept is handled by the framework itself, meaning the URL routing and the view logic are abstracted away.

---

## 📂 2. Django Project and App Structure 
A Django project is a collection of apps, settings, and configurations. An app in Django is a Python package that is used to perform a specific function within the project.

**Basic Structure of a Django Project:**
```python
my_project/            # Can be any project name
├── manage.py
├── my_project/        # Can be any project name
│   ├── __init__.py
│   ├── asgi.py
│   ├─ settings.py
│   ├─ urls.py
│   ├── wsgi.py
├── my_app/             # Can be any app name
    ├── migrations/
    │   └── __init__.py
    ├── __init__.py
    ├── admin.py
    ├── apps.py
    ├── models.py
    ├── tests.py
    ├── urls.py
    └── views.py
```
### Key Folders and Files:
- **`manage.py`**: The command-line utility for interacting with the project (e.g., starting the server, running migrations).
- **`myproject/`**: The project directory, containing settings and configurations. (The name myproject is a placeholder for a project name)
- **`myapp/`**: A Django app that provides specific functionality within the project. A project can have multiple apps. (The name myapp is a placeholder for an app name)
- **`migrations/`**: Contains database migration files.
- **`admin.py`**: Register models for the Django admin interface.
- **`models.py`**: Define database models for the app.
- **`views.py`**: Define the views that process requests and return responses.
- **`urls.py`**: Define URL patterns that map to views for routing.
- **`static/`**: Stores static files like CSS, JavaScript, and images.
- **`templates/`**: Stores HTML templates used for rendering dynamic content.

This structure allows a Django developer to organize his project logically, with clear separation between the project’s settings, individual apps, templates, static files, and database migrations.

---

## 🚀 3. Setting Up a Django Project 

Before setting up a Django project, it is a good practice to create a virtual environment to manage dependencies. Here's how you can do it:

1. **Create a virtual environment**:
    - For Windows:
      ```bash
      python -m venv .venv
      ```
    - For macOS/Linux:
      ```bash
      python3 -m venv .venv
      ```

2. **Activate the virtual environment**:
    - For Windows:
      ```bash
      .venv\Scripts\activate
      ```
    - For macOS/Linux:
      ```bash
      source .venv/bin/activate
      ```

3. **Install Django** (inside the virtual environment):
    ```bash
    pip install django
    ```

4. **Start a new Django project**:
    ```bash
    django-admin startproject myproject
    ```

5. **Navigate into the project directory**:
    ```bash
    cd myproject
    ```

6. **Run the development server**:
    ```bash
    python manage.py runserver
    ```

After this, you can visit `http://127.0.0.1:8000/` in your browser to see the default Django welcome page.

---

## 🛠️ 4. Creating an App 

A Django project consists of one or more apps. Here's how to create an app:

1. Create an app within your project:
    ```bash
    python manage.py startapp myapp
    ```

2. After creating the app, you'll need to add it to your project's settings. Open `myproject/settings.py` and add `myapp` to the `INSTALLED_APPS` list:
    ```python
    INSTALLED_APPS = [
        'django.contrib.admin',
        'django.contrib.auth',
        # other default apps
        'myapp',  # Add this line
    ]
    ```

---

## 🔗 5. URL Routing in Django 

URL routing in Django is handled by the `urls.py` file, both at the project level and the app level.

- **Project-level URL Routing**:
  In the project’s `urls.py`, you include routes for each app. For example:

  ```python
  from django.contrib import admin
  from django.urls import path, include

  urlpatterns = [
      path('admin/', admin.site.urls),
      path('myapp/', include('myapp.urls')),  # Include app-specific URLs
  ]
  ```

- **App-level URL Routing**: Inside your app, you create a urls.py file to define specific routes for the app.
   ```python
   from django.urls import path
   from . import views

   urlpatterns = [
       path('', views.index, name='index'),
   ]
   ```
## 👀 6. Views in Django 

Views in Django handle the logic behind requests and responses. A view can return a simple response, redirect, or render an HTML template.

- Example of a basic view in `views.py`:

  ```python
  from django.shortcuts import render
  
  def index(request):
      return render(request, 'index.html')
- Views can also return different types of responses:

   ```python
   from django.http import HttpResponse

   def hello(request):
       return HttpResponse("Hello, World!")
   ```

## 🖌️ 7. Templates in Django 
Templates are used to generate dynamic HTML pages in response to requests.

**Creating a Template**:

1. Inside your app, create a folder named templates and inside it, create another folder with the same name as your app (e.g., myapp).

2. Inside this folder, create a file called index.html.

- Example `index.html`:
   ```html
   <!DOCTYPE html>
   <html lang="en">
   <head>
       <meta charset="UTF-8">
       <title>Welcome to Django</title>
   </head>
   <body>
       <h1>Welcome to Django!</h1>
       <p>This is a simple template.</p>
   </body>
   </html>
   ```

**Rendering a Template**: In your view, use the `render()` function to return the template:
   ```python
   from django.shortcuts import render

   def index(request):
       return render(request, 'myapp/index.html')
   ```

### **Quick Note for React Frontend development:**
Since our team will be using React for the frontend, Django won't need to render HTML templates directly.
Instead, Django will serve JSON data through APIs, and the React frontend will handle the rendering of the HTML based on the JSON data it receives.

## 🚧 8. CORS Problem  (Due to development with both a backend and frontend frameworks)

When working with **Django as the backend** and **React as the frontend**, the frontend and backend will typically run on different ports during development. For example, Django might run on `http://127.0.0.1:8000/` and React on `http://127.0.0.1:3000/`. This causes a **CORS (Cross-Origin Resource Sharing)** issue, as browsers block requests between different ports by default.

### To resolve this CORS issue, you need to install **django-cors-headers**:

1. **Install the django-cors-headers package**:
   ```bash
   pip install django-cors-headers
   ```
2. **Update your INSTALLED_APPS and MIDDLEWARE in settings.py**:
   ```python
      INSTALLED_APPS = [
       ...
       'corsheaders',  # Add this line
   ]

   MIDDLEWARE = [
       ...
       'corsheaders.middleware.CorsMiddleware',  # Add this line
       ...
   ]
   ```
3. **Allow all origins for development purposes**:
In your settings.py, add the following setting to allow all origins to make requests to your Django backend:
   ```python
   CORS_ALLOW_ALL_ORIGINS = True  # Allow all origins (use cautiously in development only)
   ````
4. **Important Note**: In production, you should restrict CORS to specific domains (e.g., your frontend domain). To do this, use CORS_ALLOWED_ORIGINS instead
   ```python
   CORS_ALLOWED_ORIGINS = [
       "http://localhost:3000",  # React frontend URL
       "https://yourfrontenddomain.com",
   ]
   ```
# 🧠 Common Questions  

---

### **1. What exactly is a migration? Why is it needed?**
**Answer:**  
A migration is Django's way of recording changes to your database models.  
Whenever you create or modify a model (like adding a field or creating a new table), Django needs to update the actual database to match.  
Migrations **generate small Python files** that tell Django how to update the database without losing data.  
You run them with:

```bash
python manage.py makemigrations
python manage.py migrate
```

### **2. Why does Django separate "Project" and "App"? Why not just one big folder?**
**Answer:**
A Project is the whole website.
An App is a feature or a specific module inside the website.
This modularity lets you:
- Reuse apps in different projects.
- Keep the code clean and organized.
- Work in teams (different people can work on different apps).

✅ Example: A website like Amazon might have separate apps for users, products, payments, and reviews.

### **3. Why do we have to add the app name to INSTALLED_APPS?**
**Answer:**
When you create an app, Django doesn't know about it automatically.
Adding it to INSTALLED_APPS in settings.py tells Django to include the app when:
- Running migrations
- Setting up the database
- Looking for static files, templates, and admin configurations


### **4. Why are there two urls.py files (project-level and app-level)?**
**Answer:**
Project-level urls.py: Controls global URL routing (e.g., include different apps).
App-level urls.py: Controls local URL routing for that specific app.
This keeps things organized as your project grows.

✅ Example:
- /admin/ goes to Django's admin site.
- /blog/ goes to blog app URLs.
- /shop/ goes to shop app URLs.


### **5. What happens if I change a model but forget to run migrations?**
**Answer:**
Your database and your code will be out of sync, leading to errors like:
"no such column" errors when you access the database.
Runtime errors saying a field is missing.

After changing a model, always run the following code to also update the migrations
```bash
python manage.py makemigrations
python manage.py migrate
```

### **6. What is a venv (Virtual Environment)?**

A **virtual environment (venv)** is a tool used to create isolated Python environments. It allows you to manage dependencies for different projects separately, ensuring that each project has its own set of libraries without interfering with others.

#### Why Use a Virtual Environment?

- **Avoid dependency conflicts**: Each project can have its own versions of libraries without affecting other projects.
- **Simplify dependency management**: You can install specific versions of libraries for each project, which is useful for maintaining compatibility and avoiding breaking changes.
- **Reproducibility**: By creating a `requirements.txt` file, you can easily recreate the exact environment on another machine or server.



