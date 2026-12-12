# FastAPI ToDo API

**A clean REST API for managing todos, built with FastAPI and PostgreSQL.**
Full CRUD, validated requests, and interactive API docs.

---

## Features

- Create, list, get, update and delete todos
- PostgreSQL storage with SQLAlchemy models
- Request/response validation with Pydantic schemas
- Auto-generated, interactive Swagger docs at `/docs`
- Config through environment variables, deployed on Render

## Endpoints

| Method | Path | Description |
| --- | --- | --- |
| `POST` | `/todos` | Create a todo |
| `GET` | `/todos` | List all todos |
| `GET` | `/todos/{id}` | Get one todo |
| `PUT` | `/todos/{id}` | Update a todo |
| `DELETE` | `/todos/{id}` | Delete a todo |

## Tech stack

FastAPI · PostgreSQL · SQLAlchemy · Pydantic · Uvicorn · Render

## Run locally

```bash
cd fastapi-todo-app
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file (never commit this):
```
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/fastapi_todo
```

Start the server:
```bash
uvicorn main:app --reload
```
Open http://127.0.0.1:8000/docs to try every endpoint in the browser.

## Project structure

```
fastapi-todo-app/
  main.py          # routes
  database.py      # DB connection and session
  models.py        # SQLAlchemy table
  schemas.py       # Pydantic schemas
  requirements.txt
```

## What I'd do next

- Add user accounts with JWT so each person sees only their own todos
- Add pytest tests for every endpoint
- Add filtering (done / not done) and pagination
