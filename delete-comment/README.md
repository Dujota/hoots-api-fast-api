<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Delete Comment</span>
</h1>

**Learning objective:** Delete comments with authorization.

## Add Delete Comment Route

Open `controllers/comments.py`:

```python
@router.delete('/comments/{comment_id}')
def delete_comment(
    comment_id: int,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    """Delete a comment. Only the author can delete."""
    db_comment = db.query(CommentModel).filter(CommentModel.id == comment_id).first()
    
    if not db_comment:
        raise HTTPException(status_code=404, detail="Comment not found")
    
    if db_comment.user_id != current_user.id:
        raise HTTPException(status_code=403, detail="Not authorized")
    
    db.delete(db_comment)
    db.commit()
    return {"message": f"Comment {comment_id} deleted successfully"}
```

Complete CRUD for Comments! Test everything in Swagger UI at `/docs`!
