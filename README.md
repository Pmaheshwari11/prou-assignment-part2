# SWMS Backend – Node.js & MongoDB

This is the backend service for the **Smart Workforce Management System (SWMS)** built using **Node.js, Express, and MongoDB**. It provides RESTful APIs for managing employees and tasks.

This backend was developed as part of the **ProU Technology Online Assessment – Track 2 (Backend)**.

---

## Features

- Employee CRUD APIs
- Task CRUD APIs
- MongoDB database integration
- Search and filter APIs for tasks
- Input validation and error handling
- Clean MVC project structure

---

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- Dotenv
- CORS

---

## Setup Instructions

### 1. Clone the Repository

git clone https://github.com/Pmaheshwari11/prou-assignment-part2.git
cd prou-assignment-part2

### 2. Install Dependencies

npm install

### 3. Environment Variables

Create a .env file and add:

PORT=5000
MONGO_URI=your_mongodb_connection_string

### 4. Run Server

npm run dev

## API Endpoints

### Employees

GET /api/employees

POST /api/employees

PUT /api/employees/:id

DELETE /api/employees/:id

### Tasks

GET /api/tasks

POST /api/tasks

PUT /api/tasks/:id

DELETE /api/tasks/:id

### Task Filters

GET /api/tasks?search=dashboard

GET /api/tasks?status=Pending

GET /api/tasks?priority=high
