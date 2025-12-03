<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Show Hoot</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to implement a GET route that retrieves a single hoot by ID with all related data, including proper error handling for non-existent resources.

## Overview

In this lesson, we'll create an endpoint to retrieve a single specific hoot. This demonstrates:

- 🎯 **Path parameters** for resource IDs
- ❌ **404 error handling** for not found resources
- 🔗 **Automatic relationship loading**
- 📚 **Detailed resource views**

**Specifications:**
- **CRUD Action**: READ (one)
- **Method**: `GET`
- **Path**: `/api/hoots/{hoot_id}`
- **Authentication**: Not required (public endpoint)
- **Success Status Code**: `200` OK
- **Error Status Code**: `404` Not Found

## Add the Show Route

Open `controllers/hoots.py` and add:

```python
@router.get('/hoots/{hoot_id}', response_model=HootSchema)
def get_single_hoot(hoot_id: int, db: Session = Depends(get_db)):
    """
    Get a single hoot by ID.
    
    Returns the hoot with all associated user and comments data.
    """
    hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
    
    if not hoot:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Hoot with id {hoot_id} not found"
        )
    
    return hoot
```

> 💡 **Path Parameter**: `{hoot_id}` in the route automatically becomes a function parameter!

## Test in Swagger UI

1. Open `http://127.0.0.1:8000/docs`
2. Find `GET /api/hoots/{hoot_id}`
3. Click "Try it out"
4. Enter a hoot ID (e.g., `1`)
5. Click "Execute"

**Success Response (200):**
```json
{
  "id": 1,
  "title": "My First Hoot!",
  "text": "This is an amazing post.",
  "category": "tech",
  "created_at": "2025-12-03T12:34:56.789Z",
  "user": {
    "id": 1,
    "username": "alice",
    "email": "alice@example.com"
  },
  "comments": []
}
```

**Error Response (404):**
```json
{
  "detail": "Hoot with id 999 not found"
}
```

## Summary

- ✅ Path parameters are automatic in FastAPI
- ✅ `HTTPException` provides clean error responses
- ✅ Same relationship loading as index endpoint
- ✅ Proper REST status codes (200, 404)

Next: Update Hoot!
