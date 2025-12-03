<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Starting with Auth Boilerplate</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to bootstrap FastAPI applications with JWT authentication starter code and understand the FastAPI project structure including routers, models, serializers, and dependencies.

## Overview

Take a moment to review the starter code included in your FastAPI JWT Auth Template. This template provides a solid foundation for building secure APIs with:

- **JWT Authentication** - User sign-up and sign-in with token generation
- **SQLAlchemy Models** - Object-relational mapping for database operations
- **Pydantic Serializers** - Automatic request/response validation
- **Dependency Injection** - Reusable authentication and database session management
- **Environment Configuration** - Secure handling of secrets with python-dotenv

In this lesson, we'll explore this architecture and understand how to extend it for our Hoot application.

## Understanding FastAPI's Architecture

FastAPI uses a different architectural pattern than Flask. Instead of Flask's "Blueprints", FastAPI uses **Routers** to organize code. Let's compare:

### Flask Blueprint Pattern (Old Way)

```python
# Flask uses Blueprints
from flask import Blueprint

auth_blueprint = Blueprint('auth', __name__)

@auth_blueprint.route('/sign-up', methods=['POST'])
def sign_up():
    # ...
```

### FastAPI Router Pattern (New Way)

```python
# FastAPI uses APIRouter
from fastapi import APIRouter

router = APIRouter()

@router.post('/sign-up')
def sign_up():
    # ...
```

> 💡 **Key Difference**: FastAPI routers are more powerful! They support automatic validation, documentation generation, and dependency injection out of the box.

## The FastAPI Project Structure

Let's walk through each component of our starter template:

### 1. `main.py` - Application Entry Point

This is where our FastAPI application is created and all routers are registered:

```python
from fastapi import FastAPI
from controllers.users import router as UsersRouter

app = FastAPI()

# Include routers (similar to registering Flask blueprints)
app.include_router(UsersRouter, prefix="/api")

@app.get('/')
def home():
    return 'Hello World!'
```

> 💡 The `/api` prefix means all routes in the UsersRouter will start with `/api`.

### 2. `models/` - SQLAlchemy Database Models

Models define our database schema. Let's look at the User model:

```python
# models/user.py
from sqlalchemy import Column, Integer, String
from .base import BaseModel
from passlib.context import CryptContext
import jwt
from config.environment import secret

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

class UserModel(BaseModel):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    username = Column(String, nullable=False, unique=True)
    email = Column(String, nullable=False, unique=True)
    password_hash = Column(String, nullable=True)

    def set_password(self, password: str):
        self.password_hash = pwd_context.hash(password)

    def verify_password(self, password: str) -> bool:
        return pwd_context.verify(password, self.password_hash)

    def generate_token(self):
        payload = {
            "exp": datetime.now(timezone.utc) + timedelta(days=1),
            "iat": datetime.now(timezone.utc),
            "sub": self.id,
        }
        return jwt.encode(payload, secret, algorithm="HS256")
```

> 💡 **No Raw SQL!** SQLAlchemy handles all database operations for us. The model includes methods for password hashing and JWT token generation.

### 3. `serializers/` - Pydantic Schemas

Serializers (schemas) define the shape of data for requests and responses:

```python
# serializers/user.py
from pydantic import BaseModel, EmailStr
from typing import Optional

class UserSignUp(BaseModel):
    username: str
    email: EmailStr
    password: str

class UserSignIn(BaseModel):
    email: EmailStr
    password: str

class UserSchema(BaseModel):
    id: int
    username: str
    email: EmailStr

    class Config:
        orm_mode = True  # Allows Pydantic to work with SQLAlchemy models
```

> 💡 **Automatic Validation**: Pydantic automatically validates incoming data! If someone sends invalid data, FastAPI returns a helpful error message.

### 4. `controllers/` - Route Handlers

Controllers contain our endpoint logic (like Express.js controllers):

```python
# controllers/users.py
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from database import get_db
from models.user import UserModel
from serializers.user import UserSignUp, UserSignIn

router = APIRouter()

@router.post("/users/signup")
def sign_up(user: UserSignUp, db: Session = Depends(get_db)):
    # Check if user already exists
    existing_user = db.query(UserModel).filter(
        UserModel.email == user.email
    ).first()

    if existing_user:
        raise HTTPException(status_code=400, detail="Email already registered")

    # Create new user
    new_user = UserModel(
        username=user.username,
        email=user.email
    )
    new_user.set_password(user.password)

    db.add(new_user)
    db.commit()
    db.refresh(new_user)

    # Generate JWT token
    token = new_user.generate_token()
    return {"token": token}

@router.post("/users/signin")
def sign_in(credentials: UserSignIn, db: Session = Depends(get_db)):
    # Find user
    user = db.query(UserModel).filter(
        UserModel.email == credentials.email
    ).first()

    if not user or not user.verify_password(credentials.password):
        raise HTTPException(status_code=401, detail="Invalid credentials")

    # Generate JWT token
    token = user.generate_token()
    return {"token": token}
```

> 💡 **Dependency Injection**: `Depends(get_db)` automatically provides a database session to each route!

### 5. `dependencies/` - Reusable Dependencies

Dependencies are reusable pieces of logic. The most important is authentication:

```python
# dependencies/get_current_user.py
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from sqlalchemy.orm import Session
import jwt
from config.environment import secret
from database import get_db
from models.user import UserModel

security = HTTPBearer()

def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db)
):
    token = credentials.credentials

    try:
        payload = jwt.decode(token, secret, algorithms=["HS256"])
        user_id = payload.get("sub")

        if user_id is None:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid authentication credentials"
            )

        user = db.query(UserModel).filter(UserModel.id == user_id).first()

        if user is None:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="User not found"
            )

        return user
    except jwt.ExpiredSignatureError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Token has expired"
        )
    except jwt.InvalidTokenError:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid token"
        )
```

> 💡 **Use in Protected Routes**: Add `current_user: UserModel = Depends(get_current_user)` to any route that requires authentication!

### 6. `database.py` - Database Connection

Manages SQLAlchemy database sessions:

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

### 7. `config/environment.py` - Configuration

Loads environment variables securely:

```python
import os
from dotenv import load_dotenv

load_dotenv()

db_URI = os.getenv('DATABASE_URL')
secret = os.getenv('JWT_SECRET')
```

## Testing the Auth Endpoints

Start your development server:

```bash
pipenv run uvicorn main:app --reload
```

### Using Swagger UI (Recommended!)

1. Open your browser to `http://127.0.0.1:8000/docs`
2. Find the `/api/users/signup` endpoint
3. Click "Try it out"
4. Enter test data:
   ```json
   {
     "username": "testuser",
     "email": "test@example.com",
     "password": "securepassword123"
   }
   ```
5. Click "Execute"
6. You should receive a JWT token in the response!

### Using Postman (Alternative)

**Sign Up:**
- Method: `POST`
- URL: `http://127.0.0.1:8000/api/users/signup`
- Body (JSON):
  ```json
  {
    "username": "testuser",
    "email": "test@example.com",
    "password": "securepassword123"
  }
  ```

**Sign In:**
- Method: `POST`
- URL: `http://127.0.0.1:8000/api/users/signin`
- Body (JSON):
  ```json
  {
    "email": "test@example.com",
    "password": "securepassword123"
  }
  ```

## Key Takeaways: Flask vs FastAPI

| Feature | Flask | FastAPI |
|---------|-------|---------|
| **Organization** | Blueprints | Routers (APIRouter) |
| **Database** | Raw SQL with psycopg2 | SQLAlchemy ORM |
| **Validation** | Manual | Automatic with Pydantic |
| **Docs** | Manual setup | Automatic Swagger UI |
| **Type Hints** | Optional | Central to framework |
| **Dependency Injection** | Manual | Built-in with `Depends()` |
| **Async Support** | Limited | Full support |

## What's Next?

Now that you understand the authentication system, we'll extend this architecture to add:
- **Hoot models** for blog posts
- **Comment models** for post comments
- **Relationships** between users, hoots, and comments
- **Database migrations** with Alembic
- **CRUD operations** for all resources

> 💡 The beauty of this architecture is that we can follow the same pattern for every new resource we add!

## Summary

You now understand:
- ✅ FastAPI's router-based architecture
- ✅ How models define database schema with SQLAlchemy
- ✅ How Pydantic serializers validate data automatically
- ✅ How dependency injection works with `Depends()`
- ✅ How JWT authentication is implemented
- ✅ How to test endpoints with Swagger UI

In the next lesson, we'll set up our database models for Hoots and Comments, then use Alembic to create database migrations!
