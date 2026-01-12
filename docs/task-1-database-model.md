# Task 1: Database Model Implementation

## Overview
Implement the database schema changes required for the "Consultation Community Board Enhancement". This serves as the foundation for all subsequent features.

## Requirements

### 1. Posts Table (Update/Create)
- **Table Name**: `Posts`
- **Fields**:
  - `id`: PK, Unique Identifier
  - `user_id`: Writer ID (Handle anonymous logic if needed later)
  - `title`: String, Title of the worry
  - `content`: Text, Content of the worry
  - `category`: Enum/String (e.g., Relationship, Career, Family, Social)
  - `status`: Enum (NORMAL, DELETED, BLIND) - **Crucial for Soft Delete & Blind logic**
  - `view_count`: Integer, default 0
  - `like_count`: Integer, default 0 (Optimization for ranking)
  - `dislike_count`: Integer, default 0 (Optimization for ranking)
  - `created_at`: Timestamp

### 2. Post_Reactions Table (New)
- **Table Name**: `Post_Reactions`
- **Purpose**: Log every user reaction to prevent duplicate voting.
- **Fields**:
  - `id`: PK
  - `post_id`: FK to Posts
  - `user_id`: FK to Users
  - `reaction_type`: Enum (LIKE, DISLIKE)
  - `created_at`: Timestamp

## Deliverables
- Prisma Schema or SQL migration file reflecting the above structure.
- Types/Interfaces definitions in the project.
