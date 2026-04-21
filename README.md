# User Management System

A beautiful full-stack user management system with RESTful API, MongoDB, JWT authentication, and React frontend.

## Features

- User registration and login
- CRUD operations for users
- Role-based access (user/admin)
- Pagination and search
- Soft delete
- Beautiful UI with gradients and animations
- Responsive design

## Backend Setup

1. Navigate to the backend directory: `cd backend`
2. Install dependencies: `npm install`
3. Create a `.env` file with your MongoDB URI and JWT secret
4. Start the server: `npm run dev`

## Frontend Setup

1. Navigate to the frontend directory: `cd frontend`
2. Install dependencies: `npm install`
3. Start the development server: `npm run dev`

## API Endpoints

- POST /api/auth/register - Register a new user
- POST /api/auth/login - Login user
- GET /api/users - Get all users (paginated, searchable)
- GET /api/users/:id - Get user by ID
- PUT /api/users/:id - Update user
- DELETE /api/users/:id - Soft delete user

## Testing with Postman

Import the Postman collection from `postman_collection.json` or create requests manually.

Example requests:

1. Register: POST http://localhost:5000/api/auth/register
   Body: { "name": "John Doe", "email": "john@example.com", "password": "password123" }

2. Login: POST http://localhost:5000/api/auth/login
   Body: { "email": "john@example.com", "password": "password123" }
   Save the token from response.

3. Get Users: GET http://localhost:5000/api/users
   Header: x-auth-token: <token>

4. Update User: PUT http://localhost:5000/api/users/<id>
   Header: x-auth-token: <token>
   Body: { "name": "Updated Name" }

5. Delete User: DELETE http://localhost:5000/api/users/<id>
   Header: x-auth-token: <token>

## Technologies Used

- Backend: Node.js, Express, MongoDB, Mongoose, JWT, bcrypt
- Frontend: React, Vite, Tailwind CSS, Framer Motion, Axios

## Notes

- Ensure MongoDB is running locally or update MONGO_URI in .env
- The frontend assumes the backend is running on port 5000
- For production, update CORS and other settings