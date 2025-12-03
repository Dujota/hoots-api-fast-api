<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Setup</span>
</h1>

## Setup

Open your Terminal application and navigate to your projects directory:

```bash
cd ~/code/projects
```

## Cloning the auth boilerplate

This lesson uses a FastAPI JWT Auth Template as starter code. The template includes code to authenticate users with JWT tokens, SQLAlchemy for database operations, and Pydantic for data validation.

Clone the FastAPI auth template repository to your machine:

```bash
git clone <fastapi-auth-template-url> fastapi-hoot-back-end
```

> 💡 Replace `<fastapi-auth-template-url>` with the actual repository URL provided by your instructor.

Next, `cd` into your project directory:

```bash
cd fastapi-hoot-back-end
```

Remove the existing `.git` information from this template:

```bash
rm -rf .git
```

> 💡 Removing the `.git` info is important as this is just a starter template. You do not need the existing git history for this project.

Open the project's folder in your code editor:

```bash
code .
```

## GitHub setup

To add this project to GitHub, initialize a new Git repository:

```bash
git init
git add .
git commit -m "Initial commit"
```

Make a new repository on [GitHub](https://github.com/) named `fastapi-hoot-back-end`.

Link your local project to your remote GitHub repo:

```bash
git remote add origin https://github.com/<github-username>/fastapi-hoot-back-end.git
git push origin main
```

> 🚨 Do not copy the above command. It will not work. Your GitHub username will replace `<github-username>` (including the `<` and `>`) in the URL above.

## Install dependencies

Next, you will want to install all of the packages listed in the `Pipfile`:

```bash
pipenv install
```

This will install FastAPI, Uvicorn, SQLAlchemy, Alembic, Pydantic, python-jose (for JWT), passlib (for password hashing), python-dotenv, and psycopg2.

Activate the virtual environment:

```bash
pipenv shell
```

## Create your `.env`

FastAPI uses environment variables for configuration. Create a `.env` file in the root of your project:

```bash
touch .env
```

Add the following environment variables to your `.env` file:

```
JWT_SECRET=your-super-secret-jwt-key-change-this
DATABASE_URL=postgresql://your-username@localhost:5432/hoot_db
```

> 💡 The `.env` file should be added to `.gitignore` to keep sensitive data secure. The template should already have this configured.

> 🔐 **Security Note**: Never commit your `.env` file to version control! Always use strong, unique secrets for production.

## Understanding the Project Structure

Before running the application, let's familiarize ourselves with the FastAPI project structure:

```
fastapi-hoot-back-end/
├── config/
│   └── environment.py     # Environment configuration and settings
├── controllers/           # Route handlers (like Express controllers)
│   └── users.py          # User authentication routes
├── models/               # SQLAlchemy database models
│   ├── base.py          # Base model class
│   └── user.py          # User model
├── serializers/          # Pydantic schemas for request/response validation
│   └── user.py          # User schemas
├── dependencies/         # Reusable dependencies (auth, db sessions)
│   └── get_current_user.py
├── database.py          # Database connection and session management
├── main.py              # Application entry point
├── .env                 # Environment variables (not tracked in git)
├── .gitignore
└── Pipfile              # Python dependencies
```

## Run the application

FastAPI applications use Uvicorn as the ASGI server. Start the development server with hot reload:

```bash
pipenv run uvicorn main:app --reload
```

You should see output similar to:

```
INFO:     Uvicorn running on http://127.0.0.1:8000 (Press CTRL+C to quit)
INFO:     Started reloader process
INFO:     Started server process
INFO:     Waiting for application startup.
INFO:     Application startup complete.
```

Open your browser and navigate to `http://127.0.0.1:8000/` to see the welcome message.

## FastAPI's Interactive Documentation

One of FastAPI's best features is automatic API documentation! Open your browser and visit:

- **Swagger UI**: `http://127.0.0.1:8000/docs`
- **ReDoc**: `http://127.0.0.1:8000/redoc`

These interactive docs are automatically generated from your code and allow you to test endpoints directly in the browser!

> 💡 The `--reload` flag enables hot reload during development, automatically restarting the server when you make code changes.

To deactivate the virtual environment when you're done:

```bash
exit
```

## Creating the SQL Database for this project

Let's create our PostgreSQL database for the Hoot application.

Activate the `psql` shell:

```bash
psql
```

Create the database:

```sql
CREATE DATABASE hoot_db;
```

Exit the `psql` shell:

```sql
\q
```

> 😎 You can also use `\q` or `Ctrl+D` to exit psql.

## Database Connection with SQLAlchemy

Unlike Flask which uses raw SQL queries with psycopg2, FastAPI typically uses an ORM (Object-Relational Mapper) like SQLAlchemy. The auth template already has this configured!

The database connection is managed in `database.py`:

```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from config.environment import db_URI

engine = create_engine(db_URI)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

And the database URL is loaded from the `.env` file in `config/environment.py`:

```python
import os
from dotenv import load_dotenv

load_dotenv()

db_URI = os.getenv('DATABASE_URL')
secret = os.getenv('JWT_SECRET')
```

> 💡 **Note**: We don't manually create tables! SQLAlchemy models will define our database schema, and Alembic will handle migrations. We'll cover this in the next lessons.
