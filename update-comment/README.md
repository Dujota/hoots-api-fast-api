<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Update Comment</span>
</h1>

**Learning objective:** Update comments with authorization.

## Add Update Comment Route

Open `controllers/comments.py`:

```python
@router.put('/comments/{comment_id}', response_model=CommentSchema)
def update_comment(
    comment_id: int,
    comment_update: CommentUpdate,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    """Update a comment. Only the author can update."""
    db_comment = db.query(CommentModel).filter(CommentModel.id == comment_id).first()
    
    if not db_comment:
        raise HTTPException(status_code=404, detail="Comment not found")
    
    if db_comment.user_id != current_user.id:
        raise HTTPException(status_code=403, detail="Not authorized")
    
    db_comment.text = comment_update.text
    db.commit()
    db.refresh(db_comment)
    return db_comment
```

Test in Swagger UI!
