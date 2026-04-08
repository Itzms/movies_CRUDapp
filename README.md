# movies_CRUDapp
Simple Movies List CRUD app based MERN Stack. It Add data to MongoDB and Retrieves, Node JS and Express JS working as Backend Server and React Frontend to Host app And it's components. 


# Overview

this is a Full Stack Movies CRUD application built Using MERN stack.
it allows users to perform Complete CRUD operations Like adding new Movies, Fetching And displaying them, Updating details and Deleting movies.

The Project Focuses on building a Real World Full Stack flow where Frontend interacts with backend APIs and data Is stored in MongoDB.

---

# Features

- Add new Movies with Details 
- Fetch and display All Movies dynamically
- update movie Information 
- Delete movies
- REST API based architecture
- clean separation of frontend and Backend 

---

# Tech Stack

Frontend:

- React - (vite)
- CSS

Backend:

- Node.js
- Express.js

Database:

- MongoDB

---

# 📂 Project structure

movies_CRUDapp/
│
├── client/   // frontend (react UI)
├── server/      // Backend (API + DB Logic)
├── README.md

---
#  🔗 API Endpoints

the backend follows REST API structure:

- GET "/api/movies" → fetch all movies
- GET "/api/movies/:id" → fetch single movie
- POST "/api/movies" → add new movie
- PUT "/api/movies/:id" → update movie
- DELETE "/api/movies/:id" → delete movie

extra:

- filtering supported → "/api/movies?genre=action"

---
# the Setup

Clone repository

git clone https://github.com/Itzms/movies_CRUDapp.git
cd movies_CRUDapp

---

# install dependencies

Frontend:

cd client
npm install

Backend:

cd server
npm install

---

# Run application

Start backend Server:

cd server
npm start

Start Frontend:

cd client
npm run dev

---

# Environment variables

create a ".env" file inside server folder

MONGO_URI=your_mongodb_connection_string
PORT=5000

---

# Key Learnings

- Built end To end CRUD System using MERN stack
- Understood How frontend communicates with Backend APIs
- implemented RESTful routes & controllers
- Handled database Operations using MongoDB
- Structured a scalable full Stack Project

---

# improvements (next steps)

- ADD Authentication (JWT based)
- Implement search And filtering
- Add pagination for Large Data 
- Improve UI/UX design

---

# Summary

This Project Demonstrates Strong Understanding Of Full Stack development Using MERN stack, including API design, Database Handling and frontend Integration.
