<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Update Hoot</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to implement a PUT route with authentication and authorization, allowing only the author to update their own hoots.

## Overview

This lesson demonstrates:

- ✏️ **Update operations** with PUT
- 🔐 **Authentication required**
- 🔒 **Authorization** (only author can update)
- ✅ **Partial updates** with Pydantic

**Specifications:**
- **CRUD Action**: UPDATE
- **Method**: `PUT`
- **Path**: `/api/hoots/{hoot_id}`
- **Authentication**: Required
- **Authorization**: Only the author
- **Success Status Code**: `200` OK
- **Error Status Codes**: `401` Unauthorized, `403` Forbidden, `404` Not Found

## Add the Update Route

Open `controllers/hoots.py` and add:

```python
@router.put('/hoots/{hoot_id}', response_model=HootSchema)
def update_hoot(
    hoot_id: int,
    hoot_update: HootUpdate,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    """
    Update a hoot.
    
    Only the author can update their hoot.
    All fields are optional - only provided fields will be updated.
    """
    # Find the hoot
    db_hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
    
    if not db_hoot:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Hoot with id {hoot_id} not found"
        )
    
    # Authorization check: only author can update
    if db_hoot.user_id != current_user.id:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Not authorized to update this hoot"
        )
    
    # Update only provided fields
    update_data = hoot_update.dict(exclude_unset=True)
    for key, value in update_data.items():
        setattr(db_hoot, key, value)
    
    db.commit()
    db.refresh(db_hoot)
    return db_hoot
```

> 💡 **Authorization**: We check if `db_hoot.user_id == current_user.id` before allowing updates!

## Test in Swagger UI

1. **Authorize first** (use your JWT token)
2. Find `PUT /api/hoots/{hoot_id}`
3. Enter hoot ID
4. Update some fields:
```json
{
  "title": "Updated Title",
  "text": "Updated content"
}
```
5. Click "Execute"

**Try updating someone else's hoot** - you'll get 403 Forbidden!

## Summary

- ✅ Authentication with `Depends(get_current_user)`
- ✅ Authorization by checking `user_id`
- ✅ Partial updates with `exclude_unset=True`
- ✅ Proper error codes (401, 403, 404)

Next: Delete Hoot!
