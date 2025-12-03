<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">References</span>
</h1>

## FastAPI Resources

### Official Documentation
- [FastAPI Official Documentation](https://fastapi.tiangolo.com/) - Comprehensive guide and tutorials
- [FastAPI Tutorial](https://fastapi.tiangolo.com/tutorial/) - Step-by-step learning path
- [FastAPI Advanced User Guide](https://fastapi.tiangolo.com/advanced/) - Advanced features and patterns

### Key Concepts
- [Path Parameters](https://fastapi.tiangolo.com/tutorial/path-params/) - Dynamic routes with parameters
- [Query Parameters](https://fastapi.tiangolo.com/tutorial/query-params/) - URL query strings
- [Request Body](https://fastapi.tiangolo.com/tutorial/body/) - POST/PUT request handling
- [Dependency Injection](https://fastapi.tiangolo.com/tutorial/dependencies/) - Reusable components
- [Security](https://fastapi.tiangolo.com/tutorial/security/) - Authentication and authorization

## Pydantic Resources

### Documentation
- [Pydantic Official Documentation](https://docs.pydantic.dev/) - Data validation and settings management
- [Pydantic Models](https://docs.pydantic.dev/latest/concepts/models/) - Creating validation schemas
- [Pydantic Field Types](https://docs.pydantic.dev/latest/concepts/fields/) - Field validation options

### Key Features
- Automatic data validation
- JSON schema generation
- IDE autocomplete support
- Type conversion and coercion

## SQLAlchemy Resources

### Documentation
- [SQLAlchemy 2.0 Documentation](https://docs.sqlalchemy.org/en/20/) - Modern ORM guide
- [SQLAlchemy ORM Tutorial](https://docs.sqlalchemy.org/en/20/tutorial/) - Complete ORM walkthrough
- [SQLAlchemy Relationships](https://docs.sqlalchemy.org/en/20/orm/basic_relationships.html) - Defining model relationships

### Key Concepts
- [Declarative Base](https://docs.sqlalchemy.org/en/20/orm/declarative_styles.html) - Model definitions
- [Querying](https://docs.sqlalchemy.org/en/20/orm/queryguide/) - Database queries
- [Sessions](https://docs.sqlalchemy.org/en/20/orm/session_basics.html) - Transaction management
- [Eager Loading](https://docs.sqlalchemy.org/en/20/orm/loading_relationships.html) - Performance optimization

## Alembic Resources

### Documentation
- [Alembic Documentation](https://alembic.sqlalchemy.org/) - Database migration tool
- [Alembic Tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html) - Getting started guide
- [Auto Generating Migrations](https://alembic.sqlalchemy.org/en/latest/autogenerate.html) - Automatic migration creation

### Common Commands
```bash
# Initialize Alembic
alembic init alembic

# Generate migration
alembic revision --autogenerate -m "description"

# Apply migrations
alembic upgrade head

# Rollback
alembic downgrade -1

# View history
alembic history
```

## Python Resources

### Type Hints
- [Python Type Hints](https://docs.python.org/3/library/typing.html) - Official typing documentation
- [mypy](https://mypy.readthedocs.io/) - Static type checker

### Environment Management
- [python-dotenv](https://pypi.org/project/python-dotenv/) - Load environment variables from `.env`
- [Pipenv Documentation](https://pipenv.pypa.io/) - Virtual environment and dependency management

## PostgreSQL Resources

### Documentation
- [PostgreSQL Official Documentation](https://www.postgresql.org/docs/) - Complete database reference
- [PostgreSQL Tutorial](https://www.postgresqltutorial.com/) - Learning PostgreSQL

### Common Commands
```sql
-- Database operations
\l                  -- List databases
\c database_name    -- Connect to database
\dt                 -- List tables
\d table_name       -- Describe table
\q                  -- Quit psql

-- Useful queries
SELECT * FROM table_name;
SELECT * FROM table_name WHERE condition;
DELETE FROM table_name WHERE condition;
```

## JWT Authentication Resources

### Libraries
- [python-jose](https://python-jose.readthedocs.io/) - JWT implementation for Python
- [passlib](https://passlib.readthedocs.io/) - Password hashing library

### Concepts
- [JWT.io](https://jwt.io/) - JWT debugger and introduction
- [OAuth 2.0](https://oauth.net/2/) - Authorization framework

## API Design Resources

### REST API Best Practices
- [RESTful API Design](https://restfulapi.net/) - REST principles and guidelines
- [HTTP Status Codes](https://httpstatuses.com/) - Complete list with explanations
- [API Security Checklist](https://github.com/shieldfy/API-Security-Checklist) - Security best practices

### Documentation
- [Swagger/OpenAPI](https://swagger.io/specification/) - API documentation standard
- FastAPI generates Swagger UI automatically at `/docs`!

## Testing Resources

### Testing Tools
- [pytest](https://docs.pytest.org/) - Python testing framework
- [HTTPie](https://httpie.io/) - Command-line HTTP client
- [Postman](https://www.postman.com/) - API testing platform

### Testing FastAPI
- [FastAPI Testing](https://fastapi.tiangolo.com/tutorial/testing/) - Official testing guide
- [TestClient](https://fastapi.tiangolo.com/reference/testclient/) - Built-in testing client

## Additional Learning

### Video Tutorials
- [FastAPI Crash Course](https://www.youtube.com/results?search_query=fastapi+crash+course) - YouTube tutorials
- [SQLAlchemy Tutorial](https://www.youtube.com/results?search_query=sqlalchemy+tutorial) - ORM video guides

### Articles & Blogs
- [Real Python - FastAPI](https://realpython.com/fastapi-python-web-apis/) - Comprehensive tutorials
- [TestDriven.io - FastAPI](https://testdriven.io/blog/topics/fastapi/) - Advanced patterns

### Books
- "FastAPI Modern Python Web Development" by Bill Lubanovic
- "SQLAlchemy: The Database Toolkit for Python" - Official documentation

## Comparison Resources

### FastAPI vs Flask
- [FastAPI vs Flask](https://fastapi.tiangolo.com/alternatives/) - Official comparison
- Faster performance, automatic documentation, built-in validation

### ORM vs Raw SQL
- When to use each approach
- Performance considerations
- Development speed vs control

## Cheat Sheets

### FastAPI Quick Reference
```python
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float

@app.get("/")
def read_root():
    return {"Hello": "World"}

@app.get("/items/{item_id}")
def read_item(item_id: int):
    return {"item_id": item_id}

@app.post("/items", response_model=Item)
def create_item(item: Item):
    return item
```

### SQLAlchemy Quick Reference
```python
from sqlalchemy.orm import Session

# Query all
items = db.query(Model).all()

# Filter
item = db.query(Model).filter(Model.id == 1).first()

# Create
new_item = Model(name="test")
db.add(new_item)
db.commit()

# Update
item.name = "updated"
db.commit()

# Delete
db.delete(item)
db.commit()
```

### Pydantic Quick Reference
```python
from pydantic import BaseModel, Field

class Item(BaseModel):
    name: str = Field(..., min_length=1, max_length=50)
    price: float = Field(..., gt=0)
    is_available: bool = True

    class Config:
        orm_mode = True
```

## Community & Support

### Forums & Discussion
- [FastAPI GitHub Discussions](https://github.com/tiangolo/fastapi/discussions)
- [Stack Overflow - FastAPI](https://stackoverflow.com/questions/tagged/fastapi)
- [Reddit - r/FastAPI](https://www.reddit.com/r/FastAPI/)

### Keep Learning
- Practice building different APIs
- Contribute to open source
- Read other developers' code
- Build your own projects!

## Key Takeaways

### Why FastAPI?
- ⚡ **Fast**: High performance, on par with NodeJS and Go
- 🚀 **Fast to code**: Increase development speed by 200-300%
- 🐛 **Fewer bugs**: Reduce human-induced errors by 40%
- 📚 **Automatic docs**: Interactive API documentation
- ✅ **Standards-based**: Based on OpenAPI and JSON Schema
- 🎯 **Type hints**: Full Python type hints support

### Modern Python Stack
- **FastAPI**: Web framework
- **SQLAlchemy**: ORM for database operations
- **Alembic**: Database migrations
- **Pydantic**: Data validation
- **python-dotenv**: Environment variables
- **Uvicorn**: ASGI server

This stack represents modern best practices in Python web development!
