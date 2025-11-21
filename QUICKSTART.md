# Quick Start Guide

## Run the Application

The database has already been set up. To start the server:

```bash
python manage.py runserver
```

Then open your browser and go to: **http://127.0.0.1:8000/**

## First Steps

1. **Register a new account** at http://127.0.0.1:8000/register/
2. **Login** with your credentials
3. **Create tasks** from the dashboard
4. **Manage your tasks** - edit, delete, or mark as completed

## Create Admin User (Optional)

To access the admin panel at http://127.0.0.1:8000/admin/:

```bash
python manage.py createsuperuser
```

## Project Features

✓ User authentication (register, login, logout)
✓ Personal task dashboard
✓ Create, edit, delete tasks
✓ Mark tasks as completed
✓ Modern, responsive UI
✓ Secure - users only see their own tasks

## Troubleshooting

If you encounter any issues:

1. Make sure Django is installed: `pip install django`
2. Check if migrations are applied: `python manage.py migrate`
3. Verify the server is running on port 8000

Enjoy your Task Manager! 🚀
