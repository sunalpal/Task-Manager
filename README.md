# Task Manager Application

## Overview

This is a simple full stack Task Manager application built to demonstrate basic CRUD operations using a REST API and a clean frontend interface.

The application allows users to:

* Create tasks
* View all tasks
* Mark tasks as completed
* Delete tasks
* Filter tasks (All / Completed / Pending)

---

## Tech Stack

### Frontend

* HTML
* CSS
* JavaScript (Vanilla JS)

### Backend

* Node.js
* Express.js

### Storage

* In-memory storage (array)

---

## Features

* Add new tasks
* View list of tasks
* Mark tasks as completed
* Delete tasks
* Filter tasks by status
* Basic error handling
* Loading state feedback

---

## API Endpoints

| Method | Endpoint   | Description            |
| ------ | ---------- | ---------------------- |
| GET    | /tasks     | Fetch all tasks        |
| POST   | /tasks     | Create a new task      |
| PATCH  | /tasks/:id | Toggle task completion |
| DELETE | /tasks/:id | Delete a task          |

---

## Project Structure

task-manager/
│
├── backend/
│   ├── server.js
│   └── routes/
│       └── tasks.js
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
└── README.md

---

## Setup Instructions

### 1. Clone the repository

git clone <your-repo-link>
cd task-manager

---

### 2. Setup Backend

cd backend
npm install
node server.js

Server will run on:
http://localhost:5000

---

### 3. Run Frontend

Go to frontend folder and open:

index.html

OR use Live Server in VS Code.

---

## Usage

* Enter a task and click "Add"
* Click on a task to mark it as completed
* Click ❌ to delete a task
* Use filter buttons to view specific tasks

---

## Assumptions & Trade-offs

* Used in-memory storage instead of a database for simplicity and faster implementation
* Focused on core functionality rather than advanced UI design
* No authentication included as it was out of scope
* API kept minimal and clean as per assignment requirements

---

## Future Improvements

* Add edit task feature
* Persist data using a database (MongoDB)
* Add user authentication
* Improve UI/UX with better design
* Add unit and integration tests

---

## Conclusion

This project demonstrates a complete full stack workflow with clean structure, working API integration, and essential features. The focus was on correctness, simplicity, and maintainable code within the given time constraint.
