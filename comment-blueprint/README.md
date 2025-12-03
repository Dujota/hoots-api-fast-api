<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Comment Router</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create a router for comment resources following the same MVC pattern as hoots.

## Create Comment Schemas

Create `serializers/comment.py`:

```bash
touch serializers/comment.py
```

Add:

```python
from pydantic import BaseModel, Field
from typing import Optional
from datetime import datetime
from .user import UserSchema

class CommentCreate(BaseModel):
    """Schema for creating a comment"""
    text: str = Field(..., min_length=1, description="Comment text")
    
    class Config:
        schema_extra = {
            "example": {
                "text": "Great post! Very informative."
            }
        }

class CommentUpdate(BaseModel):
    """Schema for updating a comment"""
    text: str = Field(..., min_length=1)

class CommentSchema(BaseModel):
    """Schema for returning comment data"""
    id: int
    text: str
    created_at: datetime
    user: UserSchema
    
    class Config:
        orm_mode = True
```

## Create Comments Router

Create `controllers/comments.py`:

```bash
touch controllers/comments.py
```

Add:

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session
from typing import List

from models.comment import CommentModel
from models.hoot import HootModel
from models.user import UserModel
from serializers.comment import CommentCreate, CommentUpdate, CommentSchema
from database import get_db
from dependencies.get_current_user import get_current_user

router = APIRouter()

# Routes will be added in next lessons
```

## Register Router in main.py

Update `main.py`:

```python
from controllers.comments import router as CommentsRouter

app.include_router(CommentsRouter, prefix="/api", tags=["Comments"])
```

Ready for comment CRUD operations!
