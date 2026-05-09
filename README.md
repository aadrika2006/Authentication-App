# Full-Stack Authorization App

A complete full-stack authorization system built with **Node.js**, **Express**, **SQLite**, and **React**.  
This project demonstrates secure user authentication using **JWT access tokens**, **refresh tokens**, **HttpOnly cookies**, password hashing, token rotation, protected routes, and local database storage.

---

## Overview

This repository provides a working authorization system using:

- **Backend:** Node.js, Express.js, SQLite
- **Frontend:** React with Vite
- **Database:** SQLite using `better-sqlite3`
- **Authentication:** JWT Access Tokens and Refresh Tokens
- **Security:** Bcrypt password hashing, HttpOnly cookies, token rotation, CORS protection

The application allows users to register, log in, stay authenticated using refresh tokens, access protected routes, and log out securely.

---

## Features

- Register new users using email and password
- Login with valid credentials
- Generate JWT access tokens
- Store refresh tokens securely in HttpOnly cookies
- Refresh expired access tokens
- Rotate refresh tokens for better security
- Logout and revoke refresh tokens
- Access protected backend routes
- Store user data in SQLite database
- Backend API connected with React frontend
- CORS protection for safe frontend-backend communication
- Local development setup using Vite and Express

---

## Project Structure

```bash
Full-Stack-Authorization-App/
│
├── backend/
│   ├── database/
│   │   ├── db.js
│   │   └── migrations.js
│   │
│   ├── middleware/
│   │   └── authMiddleware.js
│   │
│   ├── routes/
│   │   ├── authRoutes.js
│   │   └── protectedRoutes.js
│   │
│   ├── controllers/
│   │   └── authController.js
│   │
│   ├── utils/
│   │   ├── generateTokens.js
│   │   └── hashPassword.js
│   │
│   ├── .env
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   │   └── authApi.js
│   │   │
│   │   ├── components/
│   │   │   └── Navbar.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   └── Home.jsx
│   │   │
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   │
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── package.json
│   └── vite.config.js
│
├── README.md
└── .gitignore

Technology Stack
Backend
Technology	Purpose
Node.js	Runtime environment
Express.js	Backend API framework
SQLite	Local database
better-sqlite3	SQLite database driver
bcrypt	Password hashing
jsonwebtoken	JWT access token generation
cookie-parser	Reading cookies
cors	Frontend-backend communication security
dotenv	Environment variable management
Frontend
Technology	Purpose
React	Frontend UI library
Vite	Fast development build tool
React Router	Page routing
Axios	API requests
CSS	Styling
Authentication Flow
1. User Registration

The user enters an email and password.
The password is hashed using bcrypt before being stored in the SQLite database.

2. User Login

The user logs in using valid credentials.
The backend verifies the password and generates:

Access Token
Refresh Token

The access token is sent to the frontend, while the refresh token is stored in an HttpOnly cookie.

3. Protected Route Access

The frontend sends the access token with API requests.
The backend verifies the token before allowing access to protected data.

4. Token Refresh

When the access token expires, the frontend can request a new access token using the refresh token stored in the cookie.

5. Logout

On logout, the refresh token is revoked and removed from the cookie.

API Endpoints
Authentication Routes
Method	Endpoint	Description
POST	/api/auth/register	Register a new user
POST	/api/auth/login	Login user
POST	/api/auth/refresh	Generate new access token
POST	/api/auth/logout	Logout user
Protected Routes
Method	Endpoint	Description
GET	/api/protected/dashboard	Access protected dashboard data
Environment Variables

Create a .env file inside the backend folder.

PORT=5000
ACCESS_TOKEN_SECRET=your_access_token_secret
REFRESH_TOKEN_SECRET=your_refresh_token_secret
CLIENT_URL=http://localhost:5173
Installation and Setup
1. Clone the Repository
git clone https://github.com/your-username/full-stack-authorization-app.git
cd full-stack-authorization-app
Backend Setup
2. Move into Backend Folder
cd backend
3. Install Backend Dependencies
npm install
4. Start Backend Server
npm run dev

The backend will run on:

http://localhost:5000
Frontend Setup

Open a new terminal.

5. Move into Frontend Folder
cd frontend
6. Install Frontend Dependencies
npm install
7. Start Frontend Server
npm run dev

The frontend will run on:

http://localhost:5173
Security Features
Password Hashing

User passwords are hashed using bcrypt before being stored in the database.
This ensures that plain-text passwords are never saved.

JWT Access Tokens

Access tokens are used to verify authenticated requests.
They are short-lived to reduce security risk.

Refresh Tokens

Refresh tokens are stored in HttpOnly cookies.
This protects them from JavaScript access and helps prevent token theft through XSS attacks.

Token Rotation

Whenever a refresh token is used, a new refresh token is issued.
The old refresh token is revoked to improve security.

CORS Protection

CORS is configured to allow requests only from the frontend URL.

Example Request Body
Register
{
  "email": "user@example.com",
  "password": "password123"
}
Login
{
  "email": "user@example.com",
  "password": "password123"
}
Example Protected Response
{
  "message": "Welcome to the protected dashboard",
  "user": {
    "id": 1,
    "email": "user@example.com"
  }
}
Database

The project uses SQLite as a lightweight local database.

Typical tables include:

users
refresh_tokens
Users Table

Stores registered user information.

Field	Description
id	Unique user ID
email	User email
password	Hashed password
created_at	Account creation date
Refresh Tokens Table

Stores refresh tokens for session management.

Field	Description
id	Unique token ID
user_id	User ID linked to token
token	Refresh token
revoked	Token status
created_at	Token creation date
Scripts
Backend Scripts
npm run dev

Starts the backend development server.

npm start

Starts the backend server.

Frontend Scripts
npm run dev

Starts the Vite development server.

npm run build

Builds the frontend for production.

npm run preview

Previews the production build.

Recommended Folder Naming
full-stack-authorization-app

or

node-react-sqlite-auth-app
Future Improvements
Add email verification
Add password reset functionality
Add user profile page
Add role-based authorization
Add admin dashboard
Add rate limiting
Add input validation with Joi or Zod
Add unit and integration tests
Add deployment instructions
Add Docker support
Learning Outcomes

Through this project, you will understand:

How full-stack authentication works
How JWT access tokens are generated and verified
How refresh tokens are stored securely
How HttpOnly cookies improve security
How to protect backend routes
How to connect React with an Express backend
How to use SQLite in a Node.js project
How token rotation improves authentication security
Author

Aadrika Awasthi

GitHub: your-github-username

License

This project is licensed under the MIT License.

Conclusion

The Full-Stack Authorization App provides a secure and practical authentication system using Node.js, React, and SQLite. It is suitable for learning full-stack authentication concepts and can be extended into larger applications such as dashboards, admin panels, e-commerce systems, and SaaS platforms.
