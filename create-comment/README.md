<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Create Comment</span>
</h1>

**Learning objective:** Create comments on hoots with nested resource routing.

## Add Create Comment Route

Open `controllers/comments.py`:

```python
@router.post('/hoots/{hoot_id}/comments', response_model=CommentSchema, status_code=status.HTTP_201_CREATED)
def create_comment(
    hoot_id: int,
    comment: CommentCreate,
    db: Session = Depends(get_db),
    current_user: UserModel = Depends(get_current_user)
):
    """Create a comment on a hoot."""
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

> 💡 **Nested Route**: `/hoots/{hoot_id}/comments` shows comment belongs to a hoot!

Test in Swagger UI at `/docs`!
