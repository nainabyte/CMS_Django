# 🎓 Django College Management System (CMS)

<p align="center">
  <a href="#" rel="noopener">
  </a>
</p>

<h3 align="center">A complete, role-based solution for managing academic institutions, built on Django.</h3>

<p align="center">
  <img alt="Python Version" src="https://img.shields.io/badge/python-3.8+-blue.svg?style=for-the-badge&logo=python&logoColor=white">
  <img alt="Django Version" src="https://img.shields.io/badge/django-3.1-green.svg?style=for-the-badge&logo=django&logoColor=white">
  <img alt="Database" src="https://img.shields.io/badge/database-PostgreSQL-blue.svg?style=for-the-badge&logo=postgresql&logoColor=white">
  <img alt="Frontend" src="https://img.shields.io/badge/frontend-AdminLTE-orange.svg?style=for-the-badge&logo=bootstrap&logoColor=white">
</p>

This isn't just another admin panel. It's a comprehensive, secure, and scalable College Management System built from the ground up. This system provides three distinct, powerful dashboards for **HODs (Admins)**, **Staff (Teachers)**, and **Students**, each with features tailored to their specific needs.

---

## ✨ Key Features

| Role | Available Features |
| :--- | :--- |
| 👤 **HOD (Admin)** | <ul><li>**Full System Control:** Manage (CRUD) all staff, students, courses, and subjects.</li><li>**Academic Oversight:** Create and manage academic sessions (e.g., "2024-2025").</li><li>**Leave Management:** View, approve, and reject leave applications from staff and students.</li><li>**Central Feedback Hub:** Read and reply to feedback from all users.</li><li>**Broadcast Notifications:** Send Firebase push notifications to staff and students.</li><li>**Analytics Dashboard:** Get a high-level statistical overview of the institution.</li></ul> |
| 👨‍🏫 **Staff (Teacher)** | <ul><li>**Attendance Tracking:** Easily take and update student attendance for assigned subjects.</li><li>**Gradebook Management:** Upload and edit student academic results (test & exam marks).</li><li>**Personal Portal:** Apply for leave, view application status, and send feedback to the HOD.</li><li>**Profile Management:** Manage their own user profile.</li></ul> |
| 👩‍🎓 **Student** | <ul><li>**Academic Dashboard:** View personal attendance records, filterable by subject and date.</li><li>**Results Portal:** Check academic results and scores as soon as they are published.</li><li>**Self-Service:** Apply for leave, check its status, and send feedback to the HOD.</li><li>**Personal Profile:** View and manage their own profile information.</li></ul> |

---

## 💻 Technology Stack

* **Backend:** Django 3.1.1
* **Frontend:** AdminLTE 3 (Bootstrap 4, jQuery)
* **Database:**
    * Development: `SQLite3`
    * Production-Ready: `PostgreSQL` (configured with `dj_database_url` and `psycopg2-binary`)
* **Deployment:** `Gunicorn` (WSGI server), `Whitenoise` (for efficient static file serving)
* **Core Libraries:**
    * `Pillow`: For image (profile picture) uploads
    * `requests`: For sending push notifications to Firebase

---

## 🚀 Get Started: Local Setup

### 1. Prerequisites
* [Python 3.8+](https://www.python.org/downloads/)
* [Git](https://git-scm.com/downloads/)
* A Python virtual environment tool (like `venv`)

### 2. Create a `.gitignore`
**This is essential.** Before your first commit, create a file named `.gitignore` in the root of your project and add the following to ignore generated files, local databases, and uploaded media: Python
pycache/ *.pyc

Database
db.sqlite3

Environment
.env venv/

Uploaded Media
/media/

Static files (if collected)
/static/

### 3. Installation
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPOSITORY_NAME.git)
    cd YOUR_REPOSITORY_NAME
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    # On macOS/Linux
    python3 -m venv venv
    source venv/bin/activate
    
    # On Windows
    python -m venv venv
    .\venv\Scripts\activate
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Set Environment Variables (Recommended):**
    Create a file named `.env` in the project root. Add your new, secure `SECRET_KEY`:
    ```
    # Generate a new key from: [https://djecrety.ir/](https://djecrety.ir/)
    SECRET_KEY=your_new_strong_secret_key
    DEBUG=True
    
    # Optional: For email functionality
    EMAIL_ADDRESS=your-gmail-address@gmail.com
    EMAIL_PASSWORD=your-gmail-app-password
    ```
    *(Make sure to modify `settings.py` as shown in the security section to read these variables).*

5.  **Run database migrations:**
    This will create the `db.sqlite3` file and set up your database schema.
    ```bash
    python manage.py migrate
    ```

6.  **Create a Superuser (HOD Account):**
    This will be your first HOD account.
    ```bash
    python manage.py createsuperuser
    ```
    Follow the prompts to create an email and password.

7.  **Run the development server:**
    ```bash
    python manage.py runserver
    ```
    The project will be available at `http://127.0.0.1:8000/`.

---

## 🔑 How to Use (Initial Admin Setup)

To use the system, you must first configure your superuser as an HOD. This is a crucial step.

1.  Run the server and go to the admin panel: `http://127.0.0.1:8000/admin/`
2.  Log in with the superuser credentials you just created.
3.  On the Admin Dashboard, find **"MAIN_APP"** > **"Custom Users"**.
4.  Click on the email address of the superuser you created.
5.  In the user's profile, change the **"User type"** from "Staff" (default) to **"HOD"**.
6.  Click **Save**.
7.  Now, log out from the admin panel (`/admin/`).
8.  Go to the main login page (`http://127.0.0.1:8000/`) and log in with the same superuser credentials.

You will now be redirected to the HOD dashboard, where you can begin adding Courses, Sessions, Staff, and Students.

