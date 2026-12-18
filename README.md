# Flask To-Do Web App

A simple web-based **To-Do List** application built with Flask, SQLAlchemy, and SQLite, supporting full CRUD operations (create, read, update, and delete tasks).

## Features
- **Add Tasks:** Submit new tasks via the main form (`POST /`).
- **View Tasks:** Lists all tasks ordered by publication date (`pub_date`) using `templates/index.html`.
- **Update Tasks:** Edit an existing task's content (`/update/<int:id>`).
- **Delete Tasks:** Remove tasks by ID (`/delete/<int:id>`).
- **SQLite Persistence:** Stores tasks (`id`, `content`, `completed`, `pub_date`) in `sqlite:///test.db`.

## Requirements
- Python 3.x
- `Flask`
- `Flask-SQLAlchemy`

Install dependencies with:
```bash
pip install flask flask-sqlalchemy
