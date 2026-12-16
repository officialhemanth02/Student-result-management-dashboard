# Student Result & Management Dashboard

A full-stack, real-world **Student Result & Management System** built with **Python, FastAPI, SQLite, and vanilla SVG/JS charts**.

## Features (Every Module Works End-to-End)
- **Authentication:** Token-based login with PBKDF2-HMAC password hashing.
- **Overview Dashboard:** Academic Year & Term filters, 5 live KPI cards, Result Summary donut chart, Average Score by Subject bar chart, Top Performing Students leaderboard, Pass Rate by Class chart, and Class Performance Overview table.
- **Students, Subjects, Classes & Teachers:** Full management with relational SQLite foreign keys and validation.
- **Results:** Record and update exam scores per student, subject, academic year, and term—overview analytics recalculate automatically.
- **Attendance:** Daily roll call (`Present`, `Absent`, `Late`) filtered by class and date.
- **Reports:** Downloadable CSV export + Print/PDF support.
- **Settings:** Customize institution name, grading thresholds, and admin password.

## Quick Start (Local)
```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```
Open `http://127.0.0.1:8000` (default login: `admin` / `admin123`).

## Run Tests
```bash
python -m unittest discover -s tests -v
```

## Real-World Deployment
- **Docker:** `docker build -t student-dashboard . && docker run -p 8000:8000 student-dashboard`
- **Render:** Push to GitHub and connect using the included `render.yaml`.

## Screenshots

[Screenshot%20(411].png)
[Screenshot%20(412].png)
[Screenshot%20(413].png)
[Screenshot%20(414].png)
[Screenshot%20(415].png)
[Screenshot%20(416].png)
[Screenshot%20(417].png)
[Screenshot%20(418].png)
[Screenshot%20(419].png)
