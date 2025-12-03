<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Setting up the SQL Database with SQLAlchemy & Alembic</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create SQLAlchemy models for Hoots and Comments, define relationships, and use Alembic to manage database migrations.

## Overview

In Flask, we manually created tables using raw SQL commands in `psql`. With FastAPI and SQLAlchemy, we take a more modern approach:

1. **Define models** in Python code (SQLAlchemy)
2. **Generate migrations** automatically (Alembic)
3. **Apply migrations** to the database

This approach provides:
- ✅ **Version control** for database schema
- ✅ **Automatic migration generation** from model changes
- ✅ **Type safety** and IDE autocomplete
- ✅ **No manual SQL** writing
- ✅ **Easy rollback** if something goes wrong

## Understanding SQLAlchemy Models

SQLAlchemy models are Python classes that represent database tables. Each class attribute becomes a column, and SQLAlchemy handles all the SQL behind the scenes.

### Comparison: SQL vs SQLAlchemy

**Flask/Raw SQL (Old Way):**
```sql
CREATE TABLE hoots (
    id SERIAL PRIMARY KEY,
    author INTEGER REFERENCES users(id) ON DELETE CASCADE,
    title VARCHAR(255),
    text VARCHAR(280),
    category VARCHAR(50)
);
```

**FastAPI/SQLAlchemy (New Way):**
```python
class HootModel(BaseModel):
    __tablename__ = "hoots"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(255), nullable=False)
    text = Column(String(280), nullable=False)
    category = Column(String(50), nullable=False)
    user_id = Column(Integer, ForeignKey('users.id', ondelete='CASCADE'))

    # Relationships make it easy to access related data!
    user = relationship('UserModel', back_populates='hoots')
```

Much more Pythonic! And we get autocomplete in our IDE.

## Step 1: Update the User Model

First, we need to add relationships to the existing User model so it knows about Hoots and Comments.

Open `models/user.py` and add the relationships:

```python
from sqlalchemy import Column, Integer, String
from .base import BaseModel
from passlib.context import CryptContext
from datetime import datetime, timezone, timedelta
import jwt
from config.environment import secret
from sqlalchemy.orm import relationship  # Make sure this is imported

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

class UserModel(BaseModel):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    username = Column(String, nullable=False, unique=True)
    email = Column(String, nullable=False, unique=True)
    password_hash = Column(String, nullable=True)

    # NEW: Add relationships to hoots and comments
    hoots = relationship('HootModel', back_populates='user', cascade='all, delete-orphan')
    comments = relationship('CommentModel', back_populates='user', cascade='all, delete-orphan')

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

> 💡 **cascade='all, delete-orphan'** means when a user is deleted, all their hoots and comments are also deleted automatically!

## Step 2: Create the Hoot Model

Create a new file `models/hoot.py`:

```bash
touch models/hoot.py
```

Add the following code to `models/hoot.py`:

```python
from sqlalchemy import Column, Integer, String, Text, ForeignKey, DateTime
from sqlalchemy.orm import relationship
from datetime import datetime, timezone
from .base import BaseModel

class HootModel(BaseModel):
    __tablename__ = "hoots"

    id = Column(Integer, primary_key=True, index=True)
    title = Column(String(255), nullable=False)
    text = Column(Text, nullable=False)  # Text allows longer content than String
    category = Column(String(50), nullable=False)
    created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))

    # Foreign key linking to users table
    user_id = Column(Integer, ForeignKey('users.id', ondelete='CASCADE'), nullable=False)

    # Relationships - these let us access related data easily!
    user = relationship('UserModel', back_populates='hoots')
    comments = relationship('CommentModel', back_populates='hoot', cascade='all, delete-orphan')
```

> 💡 **Why Text instead of String(280)?** Text columns can store unlimited text, making our app more flexible. PostgreSQL handles it efficiently!

> 💡 **Relationships Explained:**
> - `user` - Access the hoot's author: `hoot.user.username`
> - `comments` - Access all comments: `hoot.comments`
> - `cascade='all, delete-orphan'` - When a hoot is deleted, its comments are too!

## Step 3: Create the Comment Model

Create a new file `models/comment.py`:

```bash
touch models/comment.py
```

Add the following code to `models/comment.py`:

```python
from sqlalchemy import Column, Integer, Text, ForeignKey, DateTime
from sqlalchemy.orm import relationship
from datetime import datetime, timezone
from .base import BaseModel

class CommentModel(BaseModel):
    __tablename__ = "comments"

    id = Column(Integer, primary_key=True, index=True)
    text = Column(Text, nullable=False)
    created_at = Column(DateTime, default=lambda: datetime.now(timezone.utc))

    # Foreign keys
    user_id = Column(Integer, ForeignKey('users.id', ondelete='CASCADE'), nullable=False)
    hoot_id = Column(Integer, ForeignKey('hoots.id', ondelete='CASCADE'), nullable=False)

    # Relationships
    user = relationship('UserModel', back_populates='comments')
    hoot = relationship('HootModel', back_populates='comments')
```

> 💡 **Comments belong to both a user and a hoot**, so they have two foreign keys!

## Step 4: Initialize Alembic

Alembic is a database migration tool for SQLAlchemy. It tracks changes to your models and generates migration files automatically.

Initialize Alembic in your project:

```bash
alembic init alembic
```

This creates an `alembic/` directory and an `alembic.ini` configuration file.

## Step 5: Configure Alembic

We need to tell Alembic where our database is and where our models are.

### Update `alembic.ini`

Open `alembic.ini` and find this line:

```ini
sqlalchemy.url = driver://user:pass@localhost/dbname
```

Comment it out (we'll use our environment variable instead):

```ini
# sqlalchemy.url = driver://user:pass@localhost/dbname
```

### Update `alembic/env.py`

Open `alembic/env.py` and make these changes:

1. At the top of the file, add imports:

```python
from logging.config import fileConfig
from sqlalchemy import engine_from_config, pool
from alembic import context

# NEW: Import your configuration and models
import sys
import os
sys.path.append(os.path.dirname(os.path.dirname(__file__)))

from config.environment import db_URI
from models.base import Base
# Import ALL models so Alembic can detect them
from models.user import UserModel
from models.hoot import HootModel
from models.comment import CommentModel
```

2. Find the line that says:

```python
target_metadata = None
```

Change it to:

```python
target_metadata = Base.metadata
```

3. Find the `run_migrations_offline()` function and update it to use your database URL:

```python
def run_migrations_offline() -> None:
    """Run migrations in 'offline' mode."""
    url = db_URI  # Use our environment variable
    context.configure(
        url=url,
        target_metadata=target_metadata,
        literal_binds=True,
        dialect_opts={"paramstyle": "named"},
    )

    with context.begin_transaction():
        context.run_migrations()
```

4. Find the `run_migrations_online()` function and update the configuration:

```python
def run_migrations_online() -> None:
    """Run migrations in 'online' mode."""
    configuration = config.get_section(config.config_ini_section)
    configuration["sqlalchemy.url"] = db_URI  # Use our environment variable
    connectable = engine_from_config(
        configuration,
        prefix="sqlalchemy.",
        poolclass=pool.NullPool,
    )

    with connectable.connect() as connection:
        context.configure(
            connection=connection,
            target_metadata=target_metadata
        )

        with context.begin_transaction():
            context.run_migrations()
```

> 💡 **What did we just do?** We configured Alembic to:
> - Use our database URL from `.env`
> - Know about all our models
> - Generate migrations based on model changes

## Step 6: Generate Your First Migration

Now comes the magic! Alembic can look at your models and automatically generate a migration file:

```bash
alembic revision --autogenerate -m "Create hoots and comments tables"
```

You should see output like:

```
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.autogenerate.compare] Detected added table 'hoots'
INFO  [alembic.autogenerate.compare] Detected added table 'comments'
  Generating /path/to/alembic/versions/xxxx_create_hoots_and_comments_tables.py ...  done
```

> 💡 **Alembic detected our new tables automatically!** Open the generated file in `alembic/versions/` to see the migration code.

## Step 7: Apply the Migration

Apply the migration to create the tables in your database:

```bash
alembic upgrade head
```

You should see:

```
INFO  [alembic.runtime.migration] Running upgrade  -> xxxx, Create hoots and comments tables
```

That's it! Your database now has `hoots` and `comments` tables with proper foreign keys and CASCADE behavior!

## Step 8: Verify with psql

Let's check our work using `psql`:

```bash
psql hoot_db
```

List all tables:

```sql
\dt
```

You should see:

```
             List of relations
 Schema |      Name       | Type  |  Owner
--------+-----------------+-------+----------
 public | alembic_version | table | your_user
 public | comments        | table | your_user
 public | hoots           | table | your_user
 public | users           | table | your_user
```

> 💡 Notice the `alembic_version` table - Alembic uses this to track which migrations have been applied!

Describe the hoots table:

```sql
\d hoots
```

You should see the columns, foreign key, and CASCADE behavior!

Exit psql:

```sql
\q
```

## Understanding Relationships

The real power of SQLAlchemy is in relationships. Let's see how they work:

### Accessing Related Data

Once we have data in our database, we can access related records easily:

```python
# Get a hoot
hoot = db.query(HootModel).first()

# Access the author's username - no JOIN needed!
print(hoot.user.username)

# Access all comments on this hoot
for comment in hoot.comments:
    print(f"{comment.user.username}: {comment.text}")
```

> 💡 **SQLAlchemy handles the JOINs for us!** We just access attributes like regular Python objects.

### Relationship Types

We've defined several relationships:

**One-to-Many:**
- One user has many hoots: `user.hoots`
- One user has many comments: `user.comments`
- One hoot has many comments: `hoot.comments`

**Many-to-One:**
- Many hoots belong to one user: `hoot.user`
- Many comments belong to one user: `comment.user`
- Many comments belong to one hoot: `comment.hoot`

### CASCADE Behavior

We set up CASCADE on our relationships:

```python
# In UserModel:
hoots = relationship('HootModel', back_populates='user', cascade='all, delete-orphan')

# In HootModel:
user_id = Column(Integer, ForeignKey('users.id', ondelete='CASCADE'))
```

This means:
- ❌ Delete a user → all their hoots and comments are deleted
- ❌ Delete a hoot → all its comments are deleted
- ✅ This prevents orphaned records in the database!

## Testing CASCADE with Python (Optional)

You can test CASCADE behavior using Python in the terminal:

```bash
pipenv run python
```

Then in the Python shell:

```python
from database import SessionLocal
from models.user import UserModel
from models.hoot import HootModel
from models.comment import CommentModel

db = SessionLocal()

# Create a test user
user = UserModel(username="testuser", email="test@test.com")
user.set_password("password123")
db.add(user)
db.commit()
db.refresh(user)

# Create a hoot for this user
hoot = HootModel(
    title="Test Hoot",
    text="This is a test",
    category="test",
    user_id=user.id
)
db.add(hoot)
db.commit()
db.refresh(hoot)

# Create a comment on the hoot
comment = CommentModel(
    text="Great post!",
    user_id=user.id,
    hoot_id=hoot.id
)
db.add(comment)
db.commit()

# Check the data
print(f"User: {user.username}")
print(f"Hoots: {len(user.hoots)}")
print(f"Comments on hoot: {len(hoot.comments)}")

# Test CASCADE - delete the user
db.delete(user)
db.commit()

# Check if hoot and comment were deleted
remaining_hoots = db.query(HootModel).filter(HootModel.id == hoot.id).first()
remaining_comments = db.query(CommentModel).filter(CommentModel.id == comment.id).first()

print(f"Hoot still exists: {remaining_hoots is not None}")  # Should be False
print(f"Comment still exists: {remaining_comments is not None}")  # Should be False

db.close()
```

## Key Advantages Over Raw SQL

Let's compare what we just did with the Flask approach:

| Task | Flask (Raw SQL) | FastAPI (SQLAlchemy) |
|------|----------------|----------------------|
| Create table | Write SQL manually | Define Python class |
| Foreign keys | Write SQL syntax | Use `ForeignKey()` |
| CASCADE | Remember SQL syntax | Use `cascade=` parameter |
| Migrations | Manual or third-party tool | Alembic built-in |
| Access related data | Write JOIN queries | Just use dot notation |
| Type safety | None | Full IDE autocomplete |
| SQL injection | Must be careful | Automatic protection |

## Common Alembic Commands

Here are commands you'll use frequently:

```bash
# Generate a new migration after model changes
alembic revision --autogenerate -m "description of changes"

# Apply migrations
alembic upgrade head

# Rollback one migration
alembic downgrade -1

# See current migration
alembic current

# See migration history
alembic history
```

## What's Next?

Now that our models and database are set up, we can:
1. Create Pydantic schemas for request/response validation
2. Build routers for Hoots and Comments
3. Implement CRUD operations using our models
4. Test everything in Swagger UI!

The heavy lifting is done - SQLAlchemy and Alembic handle all the database complexity for us!

## Summary

You now understand:
- ✅ How to define SQLAlchemy models with columns and types
- ✅ How to create relationships between models
- ✅ How CASCADE delete behavior works
- ✅ How to configure and use Alembic for migrations
- ✅ How to generate and apply migrations automatically
- ✅ The advantages of ORM over raw SQL
- ✅ How to access related data without writing JOIN queries

This is the foundation of modern Python backend development! The rest of our application will build on these models.
