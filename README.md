# Task 1: Student Management System API

A RESTful API built with Node.js, Express, and MongoDB to manage university student records.

## Technologies Used
- Node.js
- Express.js
- MongoDB
- Mongoose
- Dotenv

## Setup Instructions
1. Clone the repository
2. Run: npm install
3. Create .env file and add: MONGO_URI=mongodb://localhost:27017/studentDB and PORT=3000
4. Run: node server.js

## API Endpoints
| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/students | Add a new student |
| GET | /api/students | Get all students |
| GET | /api/students/:id | Get student by ID |
| GET | /api/students/search?name= | Search by name |
| PUT | /api/students/:id | Update all fields |
| PATCH | /api/students/:id | Partial update |
| DELETE | /api/students/:id | Delete student |
| PATCH | /api/students/:id/deactivate | Deactivate student |

## Sample Request Body
{"rollNumber": "21-CS-105", "name": "Ali Hassan", "email": "ali.hassan@university.edu", "department": "Computer Science", "cgpa": 3.78, "enrollmentYear": 2021}

## Author
Fatima Nasir - BS Computer Science 6E - CS4032 Web Programming Spring 2026 - National University of Computer and Emerging Sciences
