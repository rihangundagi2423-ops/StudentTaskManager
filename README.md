# Student Task Manager – Full-Stack Web App

A beginner-friendly full-stack application built with Python, Flask, SQLAlchemy, HTML and CSS.
It includes user registration/login, a database, task management and REST API endpoints.

## Features
- Register, log in and log out.
- Each account sees only its own tasks.
- Add tasks, mark them Pending/Completed, and delete them.
- REST API endpoints to list, create, update and delete tasks.
- SQLite database locally; PostgreSQL can be used in deployment.
- Health-check route: `/health`.

## Requirements
- Python 3.13 recommended (the project can also run on compatible newer Python versions).
- Internet connection for installing packages.

## Run on Windows (local)

Open Command Prompt in this folder, then run:

```bat
python -m venv venv
venv\\Scripts\\activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` in your browser.
Create an account using your own email and a password of at least 8 characters.
The local SQLite database file is created automatically.

## REST API
The API uses the logged-in browser session. Log in first in the same browser.

- `GET /api/tasks` – list your tasks.
- `POST /api/tasks` – create a task. JSON body: `{"title":"Study Python","description":"Practice Flask"}`
- `PUT /api/tasks/1` – update a task. Example JSON: `{"status":"Completed"}`
- `DELETE /api/tasks/1` – delete a task.
- `GET /health` – public health check.

## Deploy online (Render + PostgreSQL)

1. Create a GitHub repository and push this complete project folder.
2. Create a PostgreSQL database with a provider such as Neon. Copy its pooled or standard connection string.
3. In Render, choose **New + → Web Service**, connect your GitHub repository.
4. Set Build Command to `pip install -r requirements.txt`.
5. Set Start Command to `gunicorn app:app`.
6. In Render Environment Variables, add:
   - `SECRET_KEY`: a long random secret value.
   - `DATABASE_URL`: your PostgreSQL connection string.
7. Deploy. Wait until Render reports the service is live.
8. Open the public `https://your-service-name.onrender.com` URL and test registration, login and task creation.
9. Your live link is that public Render URL. Add it to the workshop portal's **Live or demo link** field.

Do not publish your `.env` file, passwords, database connection strings or secret keys on GitHub.
The `render.yaml` file is included as a deployment reference; set the database URL securely in Render.

## Workshop portal submission
- Project title: Student Task Manager – Full-Stack Web Application
- GitHub link: your repository URL
- Live/demo link: your deployed Render URL (only after deployment succeeds)
- Short description: A full-stack student task management web application built with Python Flask. It provides user registration and login, stores user accounts and tasks in a database, and offers REST API endpoints to create, read, update and delete tasks. Users can add, complete and delete their own tasks through a simple web dashboard.

## Important
Test the app locally and online before submitting. Do not submit a made-up live URL; use the actual URL Render gives after successful deployment.
