# Flask to FastAPI Conversion Guide

This guide helps you complete the remaining lesson conversions from Flask to FastAPI.

## Progress Summary

### ✅ Completed Lessons
1. **Main README.md** - Updated with FastAPI, SQLAlchemy, Pydantic, Alembic references
2. **Setup** - Updated with FastAPI installation, Uvicorn, dotenv, project structure
3. **Setting the Stage** - Updated with FastAPI architecture, ORM benefits, route comparisons
4. **Starting with Auth Boilerplate** - Complete rewrite explaining FastAPI architecture

### 📝 Remaining Lessons to Update

## Key Conversion Patterns

### 1. Replace Flask Blueprints with FastAPI Routers

**Flask (Old):**
```python
from flask import Blueprint

hoot_blueprint = Blueprint('hoots', __name__)

@hoot_blueprint.route('/hoots', methods=['POST'])
def create_hoot():
    pass
```

**FastAPI (New):**
```python
from fastapi import APIRouter

router = APIRouter()

@router.post('/hoots')
def create_hoot():
    pass
```

### 2. Replace Raw SQL with SQLAlchemy ORM

**Flask (Old):**
```python
cursor.execute("SELECT * FROM hoots WHERE id = %s", (hoot_id,))
hoot = cursor.fetchone()
```

**FastAPI (New):**
```python
hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
```

### 3. Use Pydantic for Validation

**FastAPI:**
```python
from pydantic import BaseModel

class HootCreate(BaseModel):
    title: str
    text: str
    category: str

@router.post('/hoots')
def create_hoot(hoot: HootCreate, db: Session = Depends(get_db)):
    # hoot is automatically validated!
    pass
```

### 4. Use Dependency Injection for Auth

**FastAPI:**
```python
from dependencies.get_current_user import get_current_user

@router.post('/hoots')
def create_hoot(
    hoot: HootCreate,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    # current_user is automatically authenticated!
    pass
```

## Lesson-by-Lesson Conversion Guide

### Lesson: Setting Up SQL Database

**Key Changes:**
- Instead of creating tables with raw SQL, create SQLAlchemy models
- Introduce Alembic for migrations
- Show how to define relationships with `relationship()` and `ForeignKey`

**Structure:**
1. Create Hoot model (`models/hoot.py`)
2. Create Comment model (`models/comment.py`)
3. Initialize Alembic: `alembic init alembic`
4. Configure Alembic's `env.py` to import models
5. Generate migration: `alembic revision --autogenerate -m "Create hoots and comments tables"`
6. Run migration: `alembic upgrade head`

**Sample Hoot Model:**
```python
from sqlalchemy import Column, Integer, String, Text, ForeignKey
from sqlalchemy.orm import relationship
from .base import BaseModel

class HootModel(BaseModel):
    __tablename__ = "hoots"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(100), nullable=False)
    text = Column(Text, nullable=False)
    category = Column(String(50), nullable=False)
    user_id = Column(Integer, ForeignKey('users.id', ondelete='CASCADE'))

    # Relationships
    user = relationship('UserModel', back_populates='hoots')
    comments = relationship('CommentModel', back_populates='hoot', cascade='all, delete-orphan')
```

**Sample Comment Model:**
```python
from sqlalchemy import Column, Integer, Text, ForeignKey
from sqlalchemy.orm import relationship
from .base import BaseModel

class CommentModel(BaseModel):
    __tablename__ = "comments"

    id = Column(Integer, primary_key=True, index=True)
    text = Column(Text, nullable=False)
    user_id = Column(Integer, ForeignKey('users.id', ondelete='CASCADE'))
    hoot_id = Column(Integer, ForeignKey('hoots.id', ondelete='CASCADE'))

    # Relationships
    user = relationship('UserModel', back_populates='comments')
    hoot = relationship('HootModel', back_populates='comments')
```

### Lesson: Hoot Router (replaces "Hoot Blueprint")

**Key Changes:**
- Create `controllers/hoots.py` with APIRouter
- Register router in `main.py`
- No routes yet, just the structure

**File: controllers/hoots.py:**
```python
from fastapi import APIRouter

router = APIRouter()

# Routes will be added in subsequent lessons
```

**Update main.py:**
```python
from fastapi import FastAPI
from controllers.users import router as UsersRouter
from controllers.hoots import router as HootsRouter  # NEW

app = FastAPI()

app.include_router(UsersRouter, prefix="/api")
app.include_router(HootsRouter, prefix="/api")  # NEW
```

### Lesson: Create Hoot

**Pydantic Schema (serializers/hoot.py):**
```python
from pydantic import BaseModel
from typing import Optional, List
from .user import UserSchema
from .comment import CommentSchema

class HootCreate(BaseModel):
    title: str
    text: str
    category: str

class HootSchema(BaseModel):
    id: int
    title: str
    text: str
    category: str
    user: UserSchema
    comments: List[CommentSchema] = []

    class Config:
        orm_mode = True
```

**Controller (controllers/hoots.py):**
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

### Lesson: Index Hoots

**Controller:**
```python
@router.get('/hoots', response_model=List[HootSchema])
def get_hoots(db: Session = Depends(get_db)):
    hoots = db.query(HootModel).all()
    return hoots
```

**Key Teaching Point:**
- No complex JOINs needed!
- SQLAlchemy automatically loads relationships when you access `hoot.user` or `hoot.comments`
- This is called "lazy loading" (default) or can be "eager loading" with `.options(joinedload())`

### Lesson: Show Hoot

**Controller:**
```python
@router.get('/hoots/{hoot_id}', response_model=HootSchema)
def get_single_hoot(hoot_id: int, db: Session = Depends(get_db)):
    hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
    if not hoot:
        raise HTTPException(status_code=404, detail="Hoot not found")
    return hoot
```

### Lesson: Update Hoot

**Controller:**
```python
@router.put('/hoots/{hoot_id}', response_model=HootSchema)
def update_hoot(
    hoot_id: int,
    hoot_update: HootCreate,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    db_hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
    if not db_hoot:
        raise HTTPException(status_code=404, detail="Hoot not found")

    # Authorization: only owner can update
    if db_hoot.user_id != current_user.id:
        raise HTTPException(status_code=403, detail="Not authorized to update this hoot")

    # Update fields
    update_data = hoot_update.dict(exclude_unset=True)
    for key, value in update_data.items():
        setattr(db_hoot, key, value)

    db.commit()
    db.refresh(db_hoot)
    return db_hoot
```

### Lesson: Delete Hoot

**Controller:**
```python
@router.delete('/hoots/{hoot_id}')
def delete_hoot(
    hoot_id: int,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    db_hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
    if not db_hoot:
        raise HTTPException(status_code=404, detail="Hoot not found")

    # Authorization: only owner can delete
    if db_hoot.user_id != current_user.id:
        raise HTTPException(status_code=403, detail="Not authorized to delete this hoot")

    db.delete(db_hoot)
    db.commit()
    return {"message": f"Hoot {hoot_id} deleted successfully"}
```

### Lesson: Comment Router

**File: controllers/comments.py:**
```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from models.comment import CommentModel
from models.hoot import HootModel
from models.user import UserModel
from serializers.comment import CommentCreate, CommentSchema
from database import get_db
from dependencies.get_current_user import get_current_user

router = APIRouter()
```

**Update main.py:**
```python
from controllers.comments import router as CommentsRouter

app.include_router(CommentsRouter, prefix="/api")
```

### Lesson: Create Comment

**Pydantic Schema (serializers/comment.py):**
```python
from pydantic import BaseModel
from typing import Optional
from .user import UserSchema

class CommentCreate(BaseModel):
    text: str

class CommentSchema(BaseModel):
    id: int
    text: str
    user: UserSchema

    class Config:
        orm_mode = True
```

**Controller:**
```python
@router.post('/hoots/{hoot_id}/comments', response_model=CommentSchema, status_code=201)
def create_comment(
    hoot_id: int,
    comment: CommentCreate,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    # Verify hoot exists
    hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
    if not hoot:
        raise HTTPException(status_code=404, detail="Hoot not found")

    new_comment = CommentModel(
        text=comment.text,
        user_id=current_user.id,
        hoot_id=hoot_id
    )
    db.add(new_comment)
    db.commit()
    db.refresh(new_comment)
    return new_comment
```

### Lesson: Update Comment

**Controller:**
```python
@router.put('/comments/{comment_id}', response_model=CommentSchema)
def update_comment(
    comment_id: int,
    comment_update: CommentCreate,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    db_comment = db.query(CommentModel).filter(CommentModel.id == comment_id).first()
    if not db_comment:
        raise HTTPException(status_code=404, detail="Comment not found")

    # Authorization
    if db_comment.user_id != current_user.id:
        raise HTTPException(status_code=403, detail="Not authorized")

    db_comment.text = comment_update.text
    db.commit()
    db.refresh(db_comment)
    return db_comment
```

### Lesson: Delete Comment

**Controller:**
```python
@router.delete('/comments/{comment_id}')
def delete_comment(
    comment_id: int,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    db_comment = db.query(CommentModel).filter(CommentModel.id == comment_id).first()
    if not db_comment:
        raise HTTPException(status_code=404, detail="Comment not found")

    # Authorization
    if db_comment.user_id != current_user.id:
        raise HTTPException(status_code=403, detail="Not authorized")

    db.delete(db_comment)
    db.commit()
    return {"message": f"Comment {comment_id} deleted successfully"}
```

## References Documentation

Update the references to include:

### FastAPI Resources
- [Official FastAPI Documentation](https://fastapi.tiangolo.com/)
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/)
- [Pydantic Documentation](https://docs.pydantic.dev/)

### SQLAlchemy Resources
- [SQLAlchemy ORM Tutorial](https://docs.sqlalchemy.org/en/20/tutorial/)
- [SQLAlchemy Relationships](https://docs.sqlalchemy.org/en/20/orm/basic_relationships.html)

### Alembic Resources
- [Alembic Tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html)
- [Auto Generating Migrations](https://alembic.sqlalchemy.org/en/latest/autogenerate.html)

### Python Resources
- [Python Type Hints](https://docs.python.org/3/library/typing.html)
- [Python dotenv](https://pypi.org/project/python-dotenv/)

## Common Teaching Points

### 1. Emphasize No Raw SQL
- Students coming from Flask will appreciate not writing SQL
- Show how relationships make data access natural: `hoot.user.username`

### 2. Highlight Automatic Documentation
- Always remind students to check `/docs` after each endpoint
- Show how Pydantic schemas automatically generate request/response examples

### 3. Type Safety Benefits
- Explain how Python type hints help IDEs provide autocomplete
- Show how FastAPI uses type hints for validation

### 4. Dependency Injection Power
- Emphasize how `Depends()` makes code reusable and testable
- Show how authentication is "free" once set up

### 5. Comparison to MERN
Since students know MERN:
- FastAPI ≈ Express.js (but with automatic validation)
- SQLAlchemy ≈ Mongoose
- Pydantic ≈ Joi/Zod (but automatic)
- Alembic ≈ database migration tools
- Swagger UI ≈ Better than manually setting up Swagger in Express

## Instructor Guide Updates

Add these sections to the instructor guide:

### Common Student Questions

**Q: "Why use an ORM instead of raw SQL?"**
A: Type safety, no SQL injection, relationships, migrations, and Pythonic code

**Q: "What's the difference between a model and a serializer?"**
A: Models define database schema (SQLAlchemy), serializers define API data shape (Pydantic)

**Q: "Do I need to write migrations manually?"**
A: No! Alembic can auto-generate them from model changes

**Q: "How do I test protected routes in Swagger?"**
A: Click "Authorize" button, paste JWT token with "Bearer " prefix

### Common Pitfalls

1. **Forgetting `orm_mode = True`** in Pydantic schemas when returning ORM objects
2. **Not running migrations** after model changes
3. **Circular imports** between models - solved with forward references: `'ModelName'`
4. **Not calling `db.commit()`** after database changes
5. **Forgetting `Depends(get_current_user)`** on protected routes

### Demo Flow Suggestions

1. Start with auth endpoints in Swagger UI
2. Show creating a hoot (authenticated)
3. Show viewing hoots (show nested user data)
4. Show updating own hoot vs someone else's (authorization)
5. Show cascade delete: delete hoot, show comments also deleted

## Testing Checklist

For each endpoint, test:
- ✅ Happy path works
- ✅ Shows in Swagger UI with correct schema
- ✅ Validation errors return helpful messages
- ✅ Authorization works (403 for non-owners)
- ✅ 404 for non-existent resources
- ✅ Relationships load correctly (no N+1 queries if using joinedload)

## Final Notes

The conversion maintains the progressive learning flow while introducing modern Python web development practices. Students will appreciate:

1. **Less boilerplate** than Flask
2. **Automatic documentation**
3. **Type safety** and IDE support
4. **No SQL injection worries**
5. **Similar patterns** to Express.js they already know

The FastAPI approach is more "batteries included" and production-ready, preparing students for modern Python backend development.
