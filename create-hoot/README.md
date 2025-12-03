<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Create Hoot</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to implement and test a POST route using FastAPI, allowing authenticated users to securely add new blog posts to the database with automatic validation and documentation.

## Overview

In this lesson, we'll create our first protected endpoint that allows authenticated users to create new hoots. This demonstrates several key FastAPI concepts:

- 🔐 **Authentication** with dependency injection
- ✅ **Automatic validation** with Pydantic
- 💾 **Database operations** with SQLAlchemy
- 📚 **Automatic documentation** in Swagger UI
- 🎯 **Proper HTTP status codes**

We will be following these specs:

- **CRUD Action**: CREATE
- **Method**: `POST`
- **Path**: `/api/hoots`
- **Authentication**: Required (JWT token)
- **Request Body**: JSON with `title`, `text`, `category`
- **Response**: JSON with created hoot data
- **Success Status Code**: `201` Created
- **Error Status Codes**:
  - `400` Bad Request (validation errors)
  - `401` Unauthorized (missing/invalid token)
  - `500` Internal Server Error

## Comparison: Flask vs FastAPI

**Flask (Old Way with Raw SQL):**
```python
@hoots_blueprint.route('/hoots', methods=['POST'])
@token_required
def create_hoot():
    try:
        new_hoot = request.json
        new_hoot["author"] = g.user["id"]
        connection = get_db_connection()
        cursor = connection.cursor()
        cursor.execute("""
            INSERT INTO hoots (author, title, text, category)
            VALUES (%s, %s, %s, %s)
            RETURNING *
        """, (new_hoot['author'], new_hoot['title'], new_hoot['text'], new_hoot['category']))
        created_hoot = cursor.fetchone()
        connection.commit()
        connection.close()
        return jsonify(created_hoot), 201
    except Exception as err:
        return jsonify({"error": str(err)}), 500
```

**FastAPI (New Way with ORM):**
```python
@router.post('/hoots', response_model=HootSchema, status_code=201)
def create_hoot(
    hoot: HootCreate,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    new_hoot = HootModel(
        title=hoot.title,
        text=hoot.text,
        category=hoot.category,
        user_id=current_user.id
    )
    db.add(new_hoot)
    db.commit()
    db.refresh(new_hoot)
    return new_hoot
```

> 💡 **Look at that difference!** FastAPI handles:
> - Authentication automatically via `Depends(get_current_user)`
> - Validation automatically via `hoot: HootCreate`
> - Database session automatically via `Depends(get_db)`
> - No manual SQL, no connection management, no error handling boilerplate!

## Step 1: Understand the Pydantic Schema

Recall the `HootCreate` schema we defined in the previous lesson:

```python
# serializers/hoot.py
class HootCreate(BaseModel):
    title: str = Field(..., min_length=1, max_length=255)
    text: str = Field(..., min_length=1)
    category: str = Field(..., min_length=1, max_length=50)

    class Config:
        schema_extra = {
            "example": {
                "title": "My First Hoot!",
                "text": "This is an amazing post about Python and FastAPI.",
                "category": "tech"
            }
        }
```

This schema will:
- ✅ Validate that all fields are present
- ✅ Validate string lengths
- ✅ Provide example data in Swagger UI
- ✅ Convert JSON to Python objects automatically
- ❌ Reject invalid requests with helpful error messages

## Step 2: Add the Create Route

Open `controllers/hoots.py` and add the create endpoint:

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from typing import List

from models.hoot import HootModel
from models.user import UserModel
from serializers.hoot import HootCreate, HootUpdate, HootSchema
from database import get_db
from dependencies.get_current_user import get_current_user

router = APIRouter()

@router.post('/hoots', response_model=HootSchema, status_code=status.HTTP_201_CREATED)
def create_hoot(
    hoot: HootCreate,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    """
    Create a new hoot.

    - **title**: The title of the hoot (1-255 characters)
    - **text**: The content of the hoot
    - **category**: Category tag (1-50 characters)

    Requires authentication. The authenticated user becomes the author.
    """
    # Create new hoot instance
    new_hoot = HootModel(
        title=hoot.title,
        text=hoot.text,
        category=hoot.category,
        user_id=current_user.id  # Authenticated user is the author
    )

    # Add to database
    db.add(new_hoot)
    db.commit()
    db.refresh(new_hoot)  # Refresh to get the generated id and created_at

    return new_hoot
```

> 💡 **Code Breakdown**:
> - `@router.post('/hoots')` - Defines a POST endpoint
> - `response_model=HootSchema` - Automatically converts SQLAlchemy model to JSON
> - `status_code=201` - Returns HTTP 201 Created
> - `hoot: HootCreate` - Pydantic validates the request body
> - `db: Session = Depends(get_db)` - Injects database session
> - `current_user: UserModel = Depends(get_current_user)` - Requires authentication
> - `db.refresh(new_hoot)` - Loads the auto-generated fields from database

## Step 3: Understanding Dependency Injection

FastAPI's dependency injection is powerful! Let's break down what happens:

```python
def create_hoot(
    hoot: HootCreate,                              # 1️⃣ Validates request body
    db: Session = Depends(get_db),                 # 2️⃣ Gets database session
    current_user: UserModel = Depends(get_current_user)  # 3️⃣ Authenticates user
):
```

**What FastAPI does automatically:**

1. **Validates Request Body** (`hoot: HootCreate`)
   - Parses JSON
   - Validates all fields match the schema
   - Returns 422 error if validation fails

2. **Database Session** (`Depends(get_db)`)
   - Opens database connection
   - Provides session to function
   - Closes connection after function completes

3. **Authentication** (`Depends(get_current_user)`)
   - Checks for Authorization header
   - Validates JWT token
   - Loads user from database
   - Returns 401 error if authentication fails

All this happens **before** your function code runs!

## Step 4: Test with Swagger UI

Start your server:

```bash
pipenv run uvicorn main:app --reload
```

### Testing the Endpoint

1. **Open Swagger UI**: `http://127.0.0.1:8000/docs`

2. **First, Sign Up or Sign In**:
   - Use `/api/users/signup` or `/api/users/signin`
   - Copy the JWT token from the response

3. **Authorize Swagger UI**:
   - Click the **"Authorize"** button at the top right
   - Enter: `Bearer <your-token-here>`
   - Click "Authorize" then "Close"

4. **Test Create Hoot**:
   - Find the `POST /api/hoots` endpoint under "Hoots"
   - Click "Try it out"
   - The example request body is already filled in!
   - Click "Execute"

5. **Check the Response**:
   ```json
   {
     "id": 1,
     "title": "My First Hoot!",
     "text": "This is an amazing post about Python and FastAPI.",
     "category": "tech",
     "created_at": "2025-12-03T12:34:56.789Z",
     "user": {
       "id": 1,
       "username": "youruser",
       "email": "your@email.com"
     },
     "comments": []
   }
   ```

   Notice how the response includes:
   - ✅ Auto-generated `id`
   - ✅ Auto-generated `created_at` timestamp
   - ✅ Nested `user` object with author info
   - ✅ Empty `comments` array (no comments yet)

## Step 5: Test Error Scenarios

### Test 1: Missing Authentication

1. Click "Authorize" and click "Logout"
2. Try to create a hoot
3. **Result**: 401 Unauthorized

```json
{
  "detail": "Not authenticated"
}
```

### Test 2: Invalid Data

1. Authorize again
2. Try creating a hoot with empty title:
   ```json
   {
     "title": "",
     "text": "Some text",
     "category": "tech"
   }
   ```
3. **Result**: 422 Validation Error

```json
{
  "detail": [
    {
      "loc": ["body", "title"],
      "msg": "ensure this value has at least 1 characters",
      "type": "value_error.any_str.min_length"
    }
  ]
}
```

> 💡 **Pydantic automatically provides helpful error messages!** No manual validation code needed.

### Test 3: Missing Fields

1. Try creating a hoot without a category:
   ```json
   {
     "title": "Test",
     "text": "Some text"
   }
   ```
2. **Result**: 422 Validation Error indicating "category" is required

## Testing with Postman (Alternative)

If you prefer Postman:

**1. Create Hoot Request:**
- **Method**: `POST`
- **URL**: `http://127.0.0.1:8000/api/hoots`
- **Headers**:
  ```
  Content-Type: application/json
  Authorization: Bearer <your-jwt-token>
  ```
- **Body** (raw JSON):
  ```json
  {
    "title": "My First Hoot!",
    "text": "This is an amazing post about Python and FastAPI.",
    "category": "tech"
  }
  ```

## Verifying in the Database

You can verify the hoot was created in PostgreSQL:

```bash
psql hoot_db
```

```sql
SELECT h.id, h.title, h.category, h.created_at, u.username as author
FROM hoots h
JOIN users u ON h.user_id = u.id;
```

You should see your newly created hoot with the author's username!

```sql
\q
```

## Key Advantages Over Flask

| Feature | Flask | FastAPI |
|---------|-------|---------|
| **Validation** | Manual checking | Automatic with Pydantic |
| **Authentication** | `@token_required` decorator + `g.user` | `Depends(get_current_user)` |
| **Database** | Manual connection management | Auto session management |
| **SQL** | Write raw SQL queries | Use ORM (no SQL) |
| **Errors** | Manual try/except | Automatic error responses |
| **Documentation** | Not included | Automatic in Swagger UI |
| **Type Safety** | None | Full IDE autocomplete |

## What Happens Behind the Scenes?

When a request comes to `POST /api/hoots`:

1. **FastAPI checks authentication**
   - Extracts JWT from Authorization header
   - Validates token signature
   - Loads user from database
   - If invalid: returns 401

2. **FastAPI validates request body**
   - Parses JSON
   - Validates against `HootCreate` schema
   - If invalid: returns 422 with detailed errors

3. **FastAPI provides dependencies**
   - Opens database session
   - Passes validated data and dependencies to your function

4. **Your function executes**
   - Creates `HootModel` instance
   - Adds to database
   - Commits transaction
   - Refreshes to get generated fields

5. **FastAPI serializes response**
   - Converts `HootModel` to `HootSchema`
   - Serializes to JSON
   - Returns with status 201

All of this is handled automatically by the framework!

## Common Student Questions

**Q: Where does `current_user` come from?**
A: The `Depends(get_current_user)` dependency validates the JWT token and loads the user from the database automatically.

**Q: Do I need to handle errors?**
A: Not for common cases! FastAPI automatically returns 401 for auth errors, 422 for validation errors, and 500 for unexpected errors.

**Q: Why `db.refresh(new_hoot)`?**
A: After committing, `refresh` loads auto-generated fields (id, created_at) from the database into the Python object.

**Q: How does SQLAlchemy know to load the `user` relationship?**
A: We defined the relationship in our model. SQLAlchemy automatically loads related data when needed.

## Summary

You now understand:
- ✅ How to create a POST endpoint with authentication
- ✅ How Pydantic automatically validates request data
- ✅ How dependency injection provides database sessions and authentication
- ✅ How SQLAlchemy creates database records without SQL
- ✅ How to test endpoints with Swagger UI
- ✅ How FastAPI handles errors automatically
- ✅ The advantages of FastAPI over Flask for CRUD operations

In the next lesson, we'll implement the **Index Hoots** endpoint to retrieve all hoots from the database!
