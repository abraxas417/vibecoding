# Task 3: Reactions (Like/Dislike)

## Overview
Implement a "Reaction" system enabling empathy (Like) and self-regulation (Dislike) without full anonymity abuse.

## Requirements

### 1. Functional Logic
- **Vote Constraints**:
  - **1 Vote per User per Post**: A user can only choose **Like** OR **Dislike**.
  - **Toggle**: Clicking the same reaction again cancels it. Clicking the opposite reaction switches the vote.
  - **Self-Vote**: Authors CANNOT vote on their own posts.
- **Blind Policy (Auto-Moderation)**:
  - If `dislike_count` >= 20 (and/or is significantly higher than likes), automatically update `Posts.status` to `BLIND`.

### 2. UI/UX
- **Naming**:
  - Like -> "공감해요" / "힘내세요" (Heart icon ♥ / Hug icon)
  - Dislike -> "글쎄요" / "불편해요" (Broken Heart icon / Frown icon)
- **Visuals**:
  - Active state should be clearly visible.
  - Updating counts should be optimistic (immediate UI update).

## Deliverables
- Backend API for toggling reactions.
- Logic to update aggregate counts on the Post model.
- Blind middleware/logic hook.
- Reaction Button Component.
