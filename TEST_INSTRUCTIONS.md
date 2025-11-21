# Testing Your Task Manager

The server is running at: **http://127.0.0.1:8000/**

## Test Steps:

### 1. Test Login Page

- Visit http://127.0.0.1:8000/
- You should see a clean login form with purple gradient background
- ✅ Page loads successfully!

### 2. Test Registration

- Click "Register here" link
- Fill in the registration form:
  - Username: testuser
  - Email: test@example.com
  - Password: TestPass123!
  - Confirm Password: TestPass123!
- Click "Register"
- You should be automatically logged in and redirected to the dashboard

### 3. Test Dashboard

- After registration, you'll see the dashboard
- It should show "No tasks yet" message
- Click "+ Add New Task" button

### 4. Test Create Task

- Fill in the task form:
  - Title: "My First Task"
  - Description: "This is a test task"
  - Completed: Leave unchecked
- Click "Create Task"
- You should be redirected to dashboard with your new task

### 5. Test Edit Task

- Click "Edit" button on your task
- Change the title or description
- Check the "Completed" checkbox
- Click "Edit Task"
- Task should update and show as completed (with green border)

### 6. Test Delete Task

- Click "Delete" button on a task
- Confirm deletion
- Task should be removed from dashboard

### 7. Test Logout

- Click "Logout" in the navigation
- You should be redirected to login page

### 8. Test Login

- Login with your credentials
- You should see your tasks again

## Expected Features:

✅ User authentication (register, login, logout)
✅ Personal task dashboard
✅ Create new tasks
✅ Edit existing tasks
✅ Delete tasks
✅ Mark tasks as completed
✅ Modern, responsive UI with purple gradient
✅ Users only see their own tasks

## Server Status:

🟢 Server is running on http://127.0.0.1:8000/
