<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Setting the Stage</span>
</h1>

**Learning objective:** By the end of this lesson, students will understand the architecture and functional requirements of building a secure FastAPI application for a blogging platform, including user authentication, CRUD operations with an ORM, and automatic API documentation.

## Overview

In this module, we'll build an API back-end for a full-stack blogging application called **Hoot** using FastAPI, PostgreSQL, SQLAlchemy, and JWT authentication.

Within our FastAPI application, we'll implement full CRUD functionality on a blog post resource called `hoots`, as well as full CRUD on a `comments` resource.

Our FastAPI application will build upon a JWT Auth Template that provides:
- **User authentication** with JWT tokens
- **SQLAlchemy ORM** for database operations (no raw SQL!)
- **Pydantic schemas** for data validation and serialization
- **Alembic** for database migrations
- **Automatic API documentation** with Swagger UI
- **Environment-based configuration** with python-dotenv

## Why FastAPI?

If you're coming from MERN stack development, FastAPI will feel familiar! Here's how it compares:

| Concept | Express (MERN) | FastAPI (Python) |
|---------|---------------|-----------------|
| Framework | Express.js | FastAPI |
| Data Validation | Manual/Joi | Pydantic (automatic) |
| API Docs | Manual/Swagger setup | Automatic |
| ORM | Mongoose | SQLAlchemy |
| Migrations | Manual | Alembic |
| Type Safety | TypeScript (optional) | Python type hints (built-in) |
| Async Support | Yes | Yes |

FastAPI is one of the fastest Python web frameworks and is built on modern Python standards!

## User stories

Our FastAPI application will account for the following user stories:

- As a guest, I should be able to create an account.
- As a guest with an account, I should be able to log in to my account.
- AAU, I should be able to create a hoot post.
- AAU, I should be able to read a list of all hoots.
- AAU, I should be able to view information about a single hoot post along with its associated comments.
- AAU, I should be able to add a comment to a specific hoot.
- As the author of a hoot, I should be able to update that hoot.
- As the author of a hoot, I should be able to delete that hoot.
- As the author of a comment, I should be able to update my comment.
- As the author of a comment, I should be able to delete my comment.

## Entity-relationship diagram

Take a look at the ERD below to get a sense of the data we'll be working with:

![ERD](./assets/erd.png)

After reviewing the diagram above, consider some of the decisions that must be made when these particular data structures are applied to a relational database. For example, what should happen to child records when the parent is deleted? Should a user's posts be deleted along with the user, or should they remain?

Different applications handle this differently, but for our application, we'll use SQLAlchemy's `CASCADE` option to handle deletions:
- When a **user** is deleted, all their **hoots** are deleted
- When a **hoot** is deleted, all its **comments** are deleted

> 😎 No posts by `[deleted]` in our app!

SQLAlchemy will handle these relationships elegantly through our model definitions, which we'll explore in upcoming lessons.

## FastAPI Routes & Swagger Documentation

Below you can see a chart outlining the RESTful routes required for this application:

| HTTP Method | Controller Function | Response | URI                         | Use Case           |
| ----------- | ------------------- | -------- | --------------------------- | ------------------ |
| POST        | `create_hoot`       | 201      | `/api/hoots`                | Create a hoot      |
| GET         | `get_hoots`         | 200      | `/api/hoots`                | List all hoots     |
| GET         | `get_single_hoot`   | 200      | `/api/hoots/{hoot_id}`      | Get a single hoot  |
| PUT         | `update_hoot`       | 200      | `/api/hoots/{hoot_id}`      | Update a hoot      |
| DELETE      | `delete_hoot`       | 200      | `/api/hoots/{hoot_id}`      | Delete a hoot      |
| POST        | `create_comment`    | 201      | `/api/hoots/{hoot_id}/comments` | Create a comment   |
| PUT         | `update_comment`    | 200      | `/api/comments/{comment_id}` | Update a comment  |
| DELETE      | `delete_comment`    | 200      | `/api/comments/{comment_id}` | Delete a comment  |

> 💡 Notice we're using `/api` prefix for all routes - this is a common FastAPI pattern to distinguish API endpoints from other routes.

> 💡 FastAPI automatically generates interactive documentation at `/docs` where you can test all these endpoints without Postman!

## SQLAlchemy ORM vs Raw SQL

Unlike the Flask version where we write raw SQL queries, we'll use SQLAlchemy ORM to interact with our database. This provides several benefits:

- **Type safety**: Models define our data structure
- **Relationships**: Easy to navigate between related data
- **Migrations**: Alembic tracks database changes
- **No SQL injection**: ORM handles escaping automatically
- **Pythonic code**: Work with Python objects instead of SQL strings

For example, instead of:
```python
# Raw SQL (Flask approach)
cursor.execute("SELECT * FROM hoots WHERE id = %s", (hoot_id,))
```

We'll write:
```python
# SQLAlchemy ORM (FastAPI approach)
db.query(HootModel).filter(HootModel.id == hoot_id).first()
```

Much cleaner and safer!

## Understanding SQLAlchemy Queries

While you won't need to write raw SQL queries (SQLAlchemy handles that!), it's helpful to understand what's happening under the hood. Here are examples of SQLAlchemy ORM queries we'll use:

### Create hoot

```python
# SQLAlchemy ORM
new_hoot = HootModel(
    title="My First Hoot",
    text="This is the content",
    category="news",
    user_id=current_user.id
)
db.add(new_hoot)
db.commit()
db.refresh(new_hoot)
```

### Index hoots (with relationships)

```python
# SQLAlchemy automatically handles JOINs through relationships!
hoots = db.query(HootModel).all()
# Access related data: hoot.user.username, hoot.comments
```

> 💡 **Magic of SQLAlchemy**: We don't need complex JOIN queries! SQLAlchemy automatically loads related data through the relationships we define in our models.

### Show single hoot

```python
hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
if not hoot:
    raise HTTPException(status_code=404, detail="Hoot not found")
```

### Update hoot

```python
db_hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
hoot_data = hoot.dict(exclude_unset=True)
for key, value in hoot_data.items():
    setattr(db_hoot, key, value)
db.commit()
db.refresh(db_hoot)
```

### Delete hoot

```python
db_hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
db.delete(db_hoot)
db.commit()
```

### Create comment

```python
new_comment = CommentModel(
    text="Great post!",
    user_id=current_user.id,
    hoot_id=hoot_id
)
db.add(new_comment)
db.commit()
```

> 💡 Notice how much cleaner this is compared to raw SQL! No need to worry about SQL injection, complex JOIN syntax, or manual aliasing.
