# Task Manager - Django Project

A complete task management web application built with Django, featuring user authentication and CRUD operations for tasks.

## Features

- User registration and authentication system
- Secure login/logout functionality
- Personal task dashboard (users only see their own tasks)
- Create, read, update, and delete tasks
- Mark tasks as completed/pending
- Clean, modern, responsive UI
- Protected routes with login required

## Project Structure

```
task_manager/
├── manage.py
├── task_manager/
│   ├── __init__.py
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
├── tasks/
│   ├── __init__.py
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── models.py
│   ├── views.py
│   ├── tests.py
│   └── migrations/
├── templates/
│   ├── base.html
│   ├── login.html
│   ├── register.html
│   ├── dashboard.html
│   ├── task_form.html
│   └── confirm_delete.html
└── static/
    └── styles.css
```

## Installation & Setup

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)

### Step 1: Install Django

```bash
pip install django
```

### Step 2: Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Step 3: Create a Superuser (Optional)

To access the Django admin panel:

```bash
python manage.py createsuperuser
```

Follow the prompts to create an admin account.

### Step 4: Run the Development Server

```bash
python manage.py runserver
```

The application will be available at: http://127.0.0.1:8000/

## Usage

### URLs

- `/` - Login page
- `/register/` - User registration
- `/dashboard/` - Task dashboard (requires login)
- `/task/add/` - Create new task (requires login)
- `/task/edit/<id>/` - Edit existing task (requires login)
- `/task/delete/<id>/` - Delete task (requires login)
- `/logout/` - Logout
- `/admin/` - Django admin panel

### Getting Started

1. Navigate to http://127.0.0.1:8000/
2. Click "Register here" to create a new account
3. Fill in the registration form and submit
4. You'll be automatically logged in and redirected to the dashboard
5. Click "Add New Task" to create your first task
6. Manage your tasks from the dashboard

## Task Model

Each task has the following fields:

- `user` - ForeignKey to User (owner of the task)
- `title` - CharField (max 200 characters)
- `description` - TextField (optional)
- `completed` - BooleanField (default: False)
- `created_at` - DateTimeField (auto-generated)

## Security Features

- Password validation and hashing
- CSRF protection on all forms
- Login required decorators on protected views
- User-specific task filtering (users can only access their own tasks)

## Technologies Used

- Django 5.0.1
- SQLite (default database)
- HTML5
- CSS3 (with modern gradient design)
- Django Template Language

## Development

To make changes to the models:

1. Edit `tasks/models.py`
2. Run `python manage.py makemigrations`
3. Run `python manage.py migrate`

## License

This project is open source and available for educational purposes.
