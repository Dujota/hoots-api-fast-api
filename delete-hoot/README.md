<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Delete Hoot</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to implement a DELETE route with cascade deletion, ensuring related comments are automatically deleted.

## Overview

This demonstrates:

- 🗑️ **Delete operations**
- 🔐 **Authentication & authorization**
- ⚡ **Cascade deletion** (comments deleted automatically!)
- ✅ **Proper REST responses**

**Specifications:**
- **CRUD Action**: DELETE
- **Method**: `DELETE`
- **Path**: `/api/hoots/{hoot_id}`
- **Authentication**: Required
- **Authorization**: Only the author
- **Success Status Code**: `200` OK
- **Error Status Codes**: `401`, `403`, `404`

## Add the Delete Route

Open `controllers/hoots.py` and add:

```python
@router.delete('/hoots/{hoot_id}')
def delete_hoot(
    hoot_id: int,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    """
    Delete a hoot.
    
    Only the author can delete their hoot.
    All associated comments will be deleted automatically (CASCADE).
    """
    db_hoot = db.query(HootModel).filter(HootModel.id == hoot_id).first()
    
    if not db_hoot:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail=f"Hoot with id {hoot_id} not found"
        )
    
    # Authorization check
    if db_hoot.user_id != current_user.id:
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Not authorized to delete this hoot"
        )
    
    db.delete(db_hoot)
    db.commit()
    
    return {"message": f"Hoot with id {hoot_id} has been deleted successfully"}
```

> 💡 **CASCADE**: Remember we set `cascade='all, delete-orphan'` in our model? All comments on this hoot are automatically deleted!

## Test Cascade Deletion

1. Create a hoot
2. Add comments to it
3. Delete the hoot
4. Check that comments are gone too!

SQLAlchemy handles the CASCADE automatically - no manual cleanup needed!

## Summary

- ✅ Simple delete with `db.delete()`
- ✅ CASCADE deletes related comments automatically
- ✅ Authorization protects resources
- ✅ Clean JSON response message

Complete CRUD operations for Hoots! Next: Comments Router!
