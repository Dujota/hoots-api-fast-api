<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Index Hoots</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to implement a GET route that retrieves all hoots from the database with their related user and comment data using SQLAlchemy relationships.

## Overview

In this lesson, we'll create an endpoint to retrieve all hoots from the database. This is a public endpoint (no authentication required) that demonstrates:

- 📋 **Listing resources** with GET
- 🔗 **SQLAlchemy relationships** (no manual JOINs!)
- ⚡ **Efficient data loading** strategies
- 🎯 **Read-only operations**

**Specifications:**
- **CRUD Action**: READ (all)
- **Method**: `GET`
- **Path**: `/api/hoots`
- **Authentication**: Not required (public endpoint)
- **Response**: JSON array of all hoots
- **Success Status Code**: `200` OK

## Comparison: Flask vs FastAPI

**Flask (Old Way with JOIN queries):**
```python
@hoots_blueprint.route('/hoots', methods=['GET'])
def hoots_index():
    connection = get_db_connection()
    cursor = connection.cursor(cursor_factory=psycopg2.extras.RealDictCursor)
    cursor.execute("""
        SELECT h.id, h.author AS hoot_author_id, h.title, h.text,
               h.category, u_hoot.username AS author_username,
               c.id AS comment_id, c.text AS comment_text,
               u_comment.username AS comment_author_username
        FROM hoots h
        INNER JOIN users u_hoot ON h.author = u_hoot.id
        LEFT JOIN comments c ON h.id = c.hoot
        LEFT JOIN users u_comment ON c.author = u_comment.id;
    """)
    hoots = cursor.fetchall()
    connection.close()
    return jsonify(hoots), 200
```

**FastAPI (New Way with ORM):**
```python
@router.get('/hoots', response_model=List[HootSchema])
def get_hoots(db: Session = Depends(get_db)):
    hoots = db.query(HootModel).all()
    return hoots
```

> 💡 **That's it!** SQLAlchemy automatically handles all the JOIN queries through relationships. FastAPI and Pydantic handle the JSON serialization.

## Step 1: Add the Index Route

Open `controllers/hoots.py` and add the index endpoint:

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

# ... create_hoot route from previous lesson ...

@router.get('/hoots', response_model=List[HootSchema])
def get_hoots(db: Session = Depends(get_db)):
    """
    Get all hoots.

    Returns a list of all hoots in the database with their associated
    user (author) and comments data.

    This is a public endpoint - no authentication required.
    """
    hoots = db.query(HootModel).all()
    return hoots
```

> 💡 **Code Breakdown**:
> - `@router.get('/hoots')` - Defines a GET endpoint
> - `response_model=List[HootSchema]` - Returns an array of hoots
> - No `current_user` dependency - this is a public endpoint!
> - `db.query(HootModel).all()` - Gets all hoots from database
> - SQLAlchemy automatically loads `user` and `comments` relationships

## Step 2: Understanding the Magic

When you return `hoots`, FastAPI and SQLAlchemy work together:

1. **SQLAlchemy loads the hoots**
   ```python
   hoots = db.query(HootModel).all()
   ```
   This queries the `hoots` table

2. **Pydantic schema requests related data**
   ```python
   class HootSchema(BaseModel):
       user: UserSchema        # Pydantic needs this
       comments: List[CommentSchema]  # And this
   ```

3. **SQLAlchemy lazy-loads relationships**
   - When FastAPI tries to serialize `hoot.user`, SQLAlchemy runs:
     ```sql
     SELECT * FROM users WHERE id = ?
     ```
   - When FastAPI tries to serialize `hoot.comments`, SQLAlchemy runs:
     ```sql
     SELECT * FROM comments WHERE hoot_id = ?
     ```

4. **FastAPI converts everything to JSON**
   - Converts SQLAlchemy models to Pydantic schemas
   - Serializes nested relationships automatically
   - Returns proper JSON response

No manual JOIN queries, no manual JSON building!

## Step 3: Test with Swagger UI

Start your server if it's not running:

```bash
pipenv run uvicorn main:app --reload
```

### Testing the Endpoint

1. **Open Swagger UI**: `http://127.0.0.1:8000/docs`

2. **Find GET /api/hoots** under the "Hoots" section

3. **Click "Try it out"** then **"Execute"**

4. **Check the Response**:
   ```json
   [
     {
       "id": 1,
       "title": "My First Hoot!",
       "text": "This is an amazing post about Python and FastAPI.",
       "category": "tech",
       "created_at": "2025-12-03T12:34:56.789Z",
       "user": {
         "id": 1,
         "username": "alice",
         "email": "alice@example.com"
       },
       "comments": []
     },
     {
       "id": 2,
       "title": "Another Great Post",
       "text": "FastAPI makes backend development so much easier!",
       "category": "tech",
       "created_at": "2025-12-03T13:45:00.000Z",
       "user": {
         "id": 2,
         "username": "bob",
         "email": "bob@example.com"
       },
       "comments": []
     }
   ]
   ```

Notice how each hoot includes:
- ✅ All hoot fields
- ✅ Nested `user` object with author info
- ✅ Array of `comments` (empty for now, we'll add comments later)
- ✅ Proper timestamps in ISO format

### Test with Empty Database

If you have no hoots yet:
- The endpoint returns an empty array `[]`
- Status code is still `200 OK`
- This is the correct REST behavior!

## Step 4: Performance Optimization (Optional)

The lazy loading approach above works, but can cause the "N+1 query problem" with many hoots:
- 1 query to get all hoots
- N queries to get each hoot's user
- N queries to get each hoot's comments

For better performance, use **eager loading**:

```python
from sqlalchemy.orm import joinedload

@router.get('/hoots', response_model=List[HootSchema])
def get_hoots(db: Session = Depends(get_db)):
    """Get all hoots with eager loading for better performance."""
    hoots = db.query(HootModel).\
        options(
            joinedload(HootModel.user),
            joinedload(HootModel.comments).joinedload(CommentModel.user)
        ).all()
    return hoots
```

This generates a single query with JOINs instead of N+1 queries!

> 💡 **When to use eager loading:**
> - Large datasets (>100 records)
> - When you know you'll access relationships
> - Production environments
>
> **When lazy loading is fine:**
> - Small datasets
> - Development/learning
> - When you might not access relationships

## Step 5: Test with Browser

You can also test this endpoint directly in your browser!

Open: `http://127.0.0.1:8000/api/hoots`

You'll see the JSON response rendered in the browser. This works because it's a GET request with no authentication required.

## Testing with Postman

**Request:**
- **Method**: `GET`
- **URL**: `http://127.0.0.1:8000/api/hoots`
- **Headers**: None required (public endpoint)

**Expected Response:**
- Status: `200 OK`
- Body: Array of hoots with nested user and comments data

## Understanding the Response Structure

Each hoot in the array has this structure:

```json
{
  "id": 1,                    // Auto-generated by database
  "title": "string",          // From HootModel
  "text": "string",           // From HootModel
  "category": "string",       // From HootModel
  "created_at": "datetime",   // Auto-generated timestamp
  "user": {                   // Loaded via relationship
    "id": 1,
    "username": "string",
    "email": "string"
  },
  "comments": [               // Loaded via relationship
    {
      "id": 1,
      "text": "string",
      "user": { ... },
      "created_at": "datetime"
    }
  ]
}
```

This structure is defined by your `HootSchema` Pydantic model!

## Comparison with Flask's Complex JOIN

Remember the Flask version? It required:
- Complex SQL with multiple JOINs
- Aliasing tables (`u_hoot`, `u_comment`)
- Manual column selection
- Explicit relationship mapping

```sql
SELECT h.id, h.author AS hoot_author_id, h.title, h.text, h.category,
       u_hoot.username AS author_username,
       c.id AS comment_id, c.text AS comment_text,
       u_comment.username AS comment_author_username
FROM hoots h
INNER JOIN users u_hoot ON h.author = u_hoot.id
LEFT JOIN comments c ON h.id = c.hoot
LEFT JOIN users u_comment ON c.author = u_comment.id;
```

With FastAPI + SQLAlchemy:
```python
hoots = db.query(HootModel).all()
```

That's the power of an ORM! 🚀

## Adding Filters (Optional Advanced)

You can easily add query parameters for filtering:

```python
from typing import Optional

@router.get('/hoots', response_model=List[HootSchema])
def get_hoots(
    category: Optional[str] = None,
    db: Session = Depends(get_db)
):
    """
    Get all hoots, optionally filtered by category.

    - **category**: Filter hoots by category (optional)
    """
    query = db.query(HootModel)

    if category:
        query = query.filter(HootModel.category == category)

    hoots = query.all()
    return hoots
```

Now you can:
- Get all hoots: `GET /api/hoots`
- Filter by category: `GET /api/hoots?category=tech`

Swagger UI automatically adds the query parameter!

## Common Student Questions

**Q: Why don't we need authentication for this endpoint?**
A: Index/list endpoints are typically public so anyone can browse content. Create/update/delete require auth.

**Q: What if there are thousands of hoots?**
A: Add pagination! Use query parameters like `skip` and `limit`:
```python
def get_hoots(skip: int = 0, limit: int = 100, db: Session = Depends(get_db)):
    hoots = db.query(HootModel).offset(skip).limit(limit).all()
    return hoots
```

**Q: How does SQLAlchemy know to load `user` and `comments`?**
A: The relationships are defined in the model, and Pydantic's `HootSchema` requests them during serialization.

**Q: Is lazy loading slower than the Flask JOIN?**
A: It can be for large datasets. Use eager loading (joinedload) for better performance in production.

## Summary

You now understand:
- ✅ How to create a GET endpoint for listing resources
- ✅ How SQLAlchemy relationships eliminate manual JOINs
- ✅ The difference between lazy and eager loading
- ✅ How Pydantic automatically serializes nested relationships
- ✅ When to make endpoints public vs protected
- ✅ How to add optional query parameters for filtering
- ✅ The massive simplification over Flask's SQL approach

In the next lesson, we'll implement the **Show Hoot** endpoint to retrieve a single hoot by its ID!
