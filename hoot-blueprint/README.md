<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Hoot Router</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create a FastAPI router for Hoots and understand how to organize RESTful routes with proper MVC structure.

## Understanding FastAPI Routers

In Flask, we used Blueprints to organize routes. FastAPI uses **APIRouter**, which is similar but more powerful! Routers help us:

- 📁 **Organize code** by resource (users, hoots, comments)
- 🔄 **Reuse dependencies** (auth, database sessions)
- 📚 **Group documentation** in Swagger UI
- 🎯 **Apply prefixes** and tags to related endpoints

### Comparison: Flask Blueprint vs FastAPI Router

**Flask Blueprint (Old):**
```python
from flask import Blueprint

hoots_blueprint = Blueprint('hoots', __name__)

@hoots_blueprint.route('/hoots', methods=['GET'])
def hoots_index():
    return jsonify({"message": "hoots index lives here"})
```

**FastAPI Router (New):**
```python
from fastapi import APIRouter

router = APIRouter()

@router.get('/hoots')
def get_hoots():
    return {"message": "hoots index lives here"}
```

> 💡 **Notice**: No need for `methods=['GET']` - the decorator name (`@router.get`) defines the HTTP method!

## Step 1: Create Pydantic Schemas for Hoots

Before creating routes, we need to define Pydantic schemas for data validation. These schemas ensure that incoming data is valid and define the shape of our API responses.

Create `serializers/hoot.py`:

```bash
touch serializers/hoot.py
```

Add the following code to `serializers/hoot.py`:

```python
from pydantic import BaseModel, Field
from typing import Optional, List
from datetime import datetime
from .user import UserSchema

class HootCreate(BaseModel):
    """Schema for creating a new hoot"""
    title: str = Field(..., min_length=1, max_length=255, description="Title of the hoot")
    text: str = Field(..., min_length=1, description="Content of the hoot")
    category: str = Field(..., min_length=1, max_length=50, description="Category (e.g., news, sports, tech)")

    class Config:
        schema_extra = {
            "example": {
                "title": "My First Hoot!",
                "text": "This is an amazing post about Python and FastAPI.",
                "category": "tech"
            }
        }

class HootUpdate(BaseModel):
    """Schema for updating a hoot (all fields optional)"""
    title: Optional[str] = Field(None, min_length=1, max_length=255)
    text: Optional[str] = Field(None, min_length=1)
    category: Optional[str] = Field(None, min_length=1, max_length=50)

class CommentSchema(BaseModel):
    """Basic comment schema for nested display"""
    id: int
    text: str
    user: UserSchema
    created_at: datetime

    class Config:
        orm_mode = True

class HootSchema(BaseModel):
    """Schema for returning hoot data"""
    id: int
    title: str
    text: str
    category: str
    created_at: datetime
    user: UserSchema
    comments: List[CommentSchema] = []

    class Config:
        orm_mode = True
```

> 💡 **Pydantic Magic**: These schemas automatically:
> - Validate incoming data (length, types, required fields)
> - Generate Swagger UI examples
> - Convert SQLAlchemy models to JSON
> - Provide IDE autocomplete

## Step 2: Create the Hoots Router

Now let's create the router file. This will hold all hoot-related endpoints.

Create `controllers/hoots.py`:

```bash
touch controllers/hoots.py
```

Add the following code to `controllers/hoots.py`:

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from typing import List

from models.hoot import HootModel
from models.user import UserModel
from serializers.hoot import HootCreate, HootUpdate, HootSchema
from database import get_db
from dependencies.get_current_user import get_current_user

# Create the router
router = APIRouter()

# We'll add routes here in the next lessons!

# Placeholder route to test the router
@router.get('/hoots/test')
def test_hoots_router():
    """Test endpoint to verify the hoots router is working"""
    return {"message": "Hoots router is working! Ready for CRUD operations."}
```

> 💡 **Imports Explained**:
> - `APIRouter` - Creates a router for organizing routes
> - `Depends` - Dependency injection for database and auth
> - `HTTPException` - For returning error responses
> - `HootModel` - Our SQLAlchemy model
> - `HootSchema` - Pydantic schemas for validation
> - `get_current_user` - Authentication dependency

## Step 3: Register the Router in main.py

Now we need to register our new router with the FastAPI application.

Open `main.py` and update it:

```python
from fastapi import FastAPI
from controllers.users import router as UsersRouter
from controllers.hoots import router as HootsRouter  # NEW

app = FastAPI(
    title="Hoot API",
    description="A blogging platform API built with FastAPI",
    version="1.0.0"
)

# Register routers
app.include_router(UsersRouter, prefix="/api", tags=["Users"])
app.include_router(HootsRouter, prefix="/api", tags=["Hoots"])  # NEW

@app.get('/')
def home():
    return {'message': 'Welcome to Hoot API! Visit /docs for API documentation.'}
```

> 💡 **Router Registration**:
> - `prefix="/api"` - All routes will start with `/api`
> - `tags=["Hoots"]` - Groups endpoints in Swagger UI
> - The test route will be accessible at `/api/hoots/test`

## Step 4: Test the Router

Start your development server:

```bash
pipenv run uvicorn main:app --reload
```

### Test with Swagger UI

1. Open your browser to `http://127.0.0.1:8000/docs`
2. You should see a new **"Hoots"** section in the documentation
3. Expand the `GET /api/hoots/test` endpoint
4. Click "Try it out"
5. Click "Execute"
6. You should see the response:

```json
{
  "message": "Hoots router is working! Ready for CRUD operations."
}
```

### Test with Browser or Postman

**URL:** `http://127.0.0.1:8000/api/hoots/test`

**Expected Response:**
```json
{
  "message": "Hoots router is working! Ready for CRUD operations."
}
```

## Understanding the Router Structure

Let's review what we've set up:

```
controllers/
├── users.py     # User authentication routes
└── hoots.py     # Hoot CRUD routes (NEW)

serializers/
├── user.py      # User validation schemas
└── hoot.py      # Hoot validation schemas (NEW)

models/
├── user.py      # User database model
└── hoot.py      # Hoot database model
```

This follows the **MVC (Model-View-Controller)** pattern:
- **Models** (`models/`) - Database schema (SQLAlchemy)
- **Views/Serializers** (`serializers/`) - Data validation (Pydantic)
- **Controllers** (`controllers/`) - Business logic and routes (FastAPI)

## Key Differences from Flask

| Flask Blueprints | FastAPI Routers |
|-----------------|-----------------|
| `methods=['GET']` parameter | `@router.get()` decorator |
| `register_blueprint()` | `include_router()` |
| Manual route registration | Routes auto-discovered |
| No built-in validation | Pydantic validation automatic |
| Manual docs setup | Swagger UI automatic |
| `g.user` for auth | `Depends(get_current_user)` |

## What's Next?

Now that our router is set up, we'll add the actual CRUD operations:

1. ✅ Router structure created
2. ✅ Pydantic schemas defined
3. ⏳ **Next**: Create Hoot (POST)
4. ⏳ Index Hoots (GET all)
5. ⏳ Show Hoot (GET one)
6. ⏳ Update Hoot (PUT)
7. ⏳ Delete Hoot (DELETE)

Each endpoint will:
- Use our Pydantic schemas for validation
- Use `Depends(get_db)` for database access
- Use `Depends(get_current_user)` for protected routes
- Automatically appear in Swagger UI
- Return properly formatted JSON

## Summary

You now understand:
- ✅ How to create an APIRouter for organizing routes
- ✅ How to define Pydantic schemas for validation
- ✅ How to register routers with tags and prefixes
- ✅ The MVC structure in FastAPI
- ✅ How routers differ from Flask Blueprints
- ✅ How to test routers in Swagger UI

In the next lesson, we'll implement the **Create Hoot** endpoint, where users can post new hoots to the platform!
