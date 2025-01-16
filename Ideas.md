# Ideas

### About

This page will have list of ideas that members will present for the project

## Idea 1

### Website for splitting group and personal expenses

**Proposed By**: Het Patel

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

## Idea 2
### ParkShare: Peer-to-Peer Parking Space Sharing

**Proposed By**: Divy Patel

### Concept 
A platform where users can rent out their unused parking spaces to others.

### Features:
1. Parking Space Listings: Allow users to post available parking spaces with details (location, price, availability).
2. Search and Filter: Search for spaces based on location, time, and price.
3. Reservation System: Book and pay for parking spaces in advance.
4. Ratings and Reviews: Rate parking spots and owners for quality assurance.
5. Dynamic Pricing: Allow owners to adjust prices based on demand (e.g., events or peak hours).
Why It’s Good: Turns unused parking spaces into revenue for owners while solving parking shortages.

### Framework/Library:
**React.js**: For building a dynamic and responsive user interface.
### Styling:
**Tailwind CSS**: For modern and customizable styles.
Alternatives: Material-UI or plain CSS.
**API Calls**:
**Axios**: To make HTTP requests to the backend.
### Maps Integration:
Google Maps API: To show parking spots and locations.
### Frontend Hosting:
**Vercel or Netlify**: For deploying the React app.
### Backend (Python)
**Framework**:
**FastAPI**: For building fast, asynchronous REST APIs.
### Database Integration:
**Motor**: An asynchronous driver for MongoDB in Python.
**Alternatives**: PyMongo for simpler, synchronous operations.
**Authentication**:
FastAPI Security with JWT: For token-based authentication.
**Payment Integration**:
**Stripe API**: For handling payments securely.
### Backend Hosting:
**Render, Heroku, or AWS EC2**: For deploying the Python backend.
### Database (MongoDB)
**Database**:
**MongoDB Atlas**: Cloud-hosted MongoDB for scalability and ease of use.
### ODM (Object-Document Mapper):
Use Python libraries like Pydantic (schema validation) or Motor for seamless MongoDB interaction.
Tools for Development
### API Testing:
**Postman or Swagger UI (built into FastAPI) for API testing.**
### Additional
Caching:
Redis: For faster lookups (e.g., caching frequent parking spot queries).
Real-Time Updates:
WebSockets (built-in FastAPI support) for features like live availability updates.
Analytics:
Google Analytics or Mixpanel to track user behavior.
Summary Tech Stack
Layer	Technology
Frontend	React.js, Tailwind CSS, Google Maps API
Backend	Python (FastAPI), Motor (MongoDB driver), JWT Authentication
Database	MongoDB Atlas
Hosting	Vercel (Frontend), Render/Heroku (Backend), MongoDB Atlas
Tools	GitHub, Postman, Trello