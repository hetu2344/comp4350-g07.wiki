# Ideas

### About

This page will have list of ideas that members will present for the project

## Idea 1

**Proposed By**: Het Patel

**Website for splitting group and personal expenses (similar to splitwise)**### ### 
### Features
- User account
- Groups
- Expense splitting (This can be a huge feature, e.g. Split in group, personal expense, split equally, split in shares, expense settle-up)
- Analysis (Displaying charts, mean expense amount and more analysis stuff. This can also become a huge feature.)
- Notifications
### Architecture
We can use 3 Tier architecture as everyone is familiar and used it in COMP 3350. However, can we split our code in micro services, e.g., separate Docker container for backend, frontend, database. If we decide to implement analysis feature, then we can also implement a seprate container for it as it might consume time in performing data analysis.
### Framework
- Backend: **SpringBoot** (Java)
- Frontend: **ReactJs** (JavaScript)
- Database: **MySql**
Note: This is my preference. If everyone decide to use a different famework I'm fine with that too