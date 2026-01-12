# Task 2: Post Deletion (Soft Delete)

## Overview
Implement a "Logical Delete" (Soft Delete) feature to allow users to hide their posts without physically removing the data, ensuring the "Right to be Forgotten".

## Requirements

### 1. Functional Logic
- **Soft Delete**:
  - Do NOT `DELETE` row from DB.
  - Update `Posts.status` to `DELETED`.
  - Ensure `DELETED` posts are excluded from general feed queries.
- **Related Data**:
  - When a post is soft-deleted, its Comments should also be treated as hidden/deleted (batch update or query filter).
- **Permissions**:
  - Only the **Author** or **Admin** can delete.

### 2. UI/UX
- **Entry Point**: Logic in "..." menu on Post Detail page -> "Delete" button.
- **Safety**:
  - Show a **Confirmation Modal**: "정말 삭제하시겠습니까?" (Are you sure you want to delete?)
- **Feedback**:
  - On success, show **Toast Message**: "고민이 안전하게 지워졌습니다."
- **Deleted Post View**:
  - If a user accesses a deleted post URL directly, show a placeholder: "작성자가 마음을 정리하여 삭제한 고민입니다."

## Deliverables
- Backend API endpoint for soft-deletion.
- Frontend UI components for Delete Button, Confirmation Modal.
- Integration of Toast notification.
