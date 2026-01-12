# Task 4: Trending Posts (Ranking System)

## Overview
Create a "Best/Trending" section to highlight posts that have garnered the most empathy and engagement.

## Requirements

### 1. Ranking Algorithm
- **Score Formula**:
  `Score = (Like * 3) + (Comment * 2) + (View * 0.5) - (Dislike * 5)`
- **Exclusion**:
  - Posts with status `DELETED` or `BLIND` must representatively be excluded.

### 2. Filtering (Tabs)
- **Daily**: Rankings based on data from `Today 00:00` to `Now`.
- **Weekly**: Rankings from `This Monday` to `Now`.
- **Monthly**: Rankings from `1st of Month` to `Now`.

### 3. UI/UX
- **Placement**: Main Home Top area or separate 'Best' tab.
- **Display**: Highlighting ranking badges (1st, 2nd, 3rd) is recommended.

## Deliverables
- Backend Query logic for complex sorting/ranking.
- Frontend "Best Posts" container with Tab filters.
