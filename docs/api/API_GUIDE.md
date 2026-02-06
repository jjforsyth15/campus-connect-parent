This document lists all the backend routes for **Campus Connect**, including authentication and user account management. It will be updated as new features are added.
All endpoints share the same base URL:

**Base URL** (development): `http://localhost:8000/api/v1`

---
## Routes

| Method | Endpoint | Description | Access |
|-|-|-|-|
| POST | `/users/register` | Register a new user (CSUN emails only) | Public |
| POST | `/users/login` | Authenticate user and return JWT token | Public |
| GET  | `/users/me` | Retrieve current authenticated user info | Protected |
| GET  | `/users` | List all users (development only) | Public (available only in development) |

## **Auth / User Routes**

### **POST /users/register**
**Purpose:** Register a new user. Only `@csun.edu` emails are accepted.  
**Access:** Public  

**Headers:**
- `Content-Type: application/json`

**Request Example:**
```json
{
  "email": "student@csun.edu",
  "password": "Password123",
  "firstName": "Jane",
  "lastName": "Doe"
}
```
**Validation Rules:**
- `email`: Must be a valid email ending with @csun.edu
- `password`: Minimum 8 characters
- `firstName`/`lastName`: 2-20 characters

**Successful Response (201 Created):**
```json
{
    "message": "User registered successfully",
    "user": {
        "id": "uuid",
        "email": "student@csun.edu",
        "firstName": "Jane",
        "lastName": "Doe",
        "isVerified": false,
        "profilePicture": null,
        "bio": null,
        "userType": "student",
        "city": null,
        "websites": [],
        "createdAt": "2025-10-14T00:00:00.000Z"
    }
}
```
**Error Responses**
| Status | Example | Description | 
|-|-|-|
| 400 | `{ "error": "Only @csun.edu email addresses are allowed" }` | Email domain is invalid. Only CSUN accounts accepted.
| 400 | `{ "error": "Password must be at least 8 characters" }` | Password validation failed. |
| 409  | `{ "error": "Email already in use" }` | A user with this email already exists. |
| 500  | `{ "error": "Something went wrong on the server" }` | Unexpected internal error. |

### **POST /users/login**
**Purpose:** Authenticate a user and return a JWT token for accessing protected endpoints.
**Access:** Public  

**Headers:**
- `Content-Type: application/json`

**Request Example:**
```json
{
  "email": "student@csun.edu",
  "password": "Password123"
}
```
**Successful Response (200 OK):**
```json
{
    "message": "Login successful",
    "token": "<JWT_TOKEN>",
    "user": {
        "id": "uuid",
        "email": "student@csun.edu",
        "firstName": "Jane",
        "lastName": "Doe",
        "isVerified": false,
        "profilePicture": null,
        "bio": null,
        "userType": "student",
        "city": null,
        "websites": [],
        "createdAt": "2025-10-14T00:00:00.000Z"
    }
}
```
**Error Responses**
| Status | Example | Description | 
|-|-|-|
| 400 | `{ "error": "Email and password are required" }` | Request body validation failed.
| 401 | `{ "error": "Invalid email or password" }` | Provided credentials are incorrect. |
| 429  | `{ "error": "Too many login attempts, try again in 15 minutes." }` | Rate limit exceeded for this endpoint. |
| 500  | `{ "error": "Something went wrong on the server" }` | Unexpected internal error. |

**Middleware Used:**
- `rateLimiter`
- `validateLoginInput`

### **GET /users/me**
**Purpose:** Retrieve the currently authenticated user's profile information.  
**Access:** Protected (requires JWT)  

**Headers:**
- `Authorization: Bearer <JWT_TOKEN>`
- `Content-Type: application/json`

**Successful Response (200 OK):**
```json
{
    "user": {
        "id": "uuid",
        "email": "student@csun.edu",
        "firstName": "Jane",
        "lastName": "Doe",
        "isVerified": false,
        "profilePicture": null,
        "bio": null,
        "userType": "student",
        "createdAt": "2025-10-14T00:00:00.000Z",
        "city": null,
        "websites": []
    }
}
```
**Error Responses**
| Status | Example | Description | 
|-|-|-|
| 401 | `{ "error": "Authentication required", "message": "No token provided" }` | Missing Authorization header.
| 401 | `{ "error": "Authentication failed", "message": "Invalid token" }` | JWT is invalid. |
| 401  | `{ "error": "Authentication failed", "message": "Token expired" }` | JWT has expired and no longer valid. |
| 500  | `{ "error": "Internal server error", "message": "Authentication check failed" }` | Unexpected error during authentication. |

**Middleware Used:**
- `authenticateToken`

### **GET /users** (development only)
**Purpose:** Retrieve a list of all registered users in the database.
**Access:** Public (available only in development environment)

**Headers:**
- `Content-Type: application/json`

**Successful Response (200 OK):**
```json
[
  {
    "id": "uuid",
    "email": "student@csun.edu",
    "firstName": "Jane",
    "lastName": "Doe",
    "isVerified": false,
    "profilePicture": null,
    "bio": null,
    "userType": "student",
    "createdAt": "2025-10-14T00:00:00.000Z",
    "city": null,
    "websites": []
  },
  {
    "id": "uuid2",
    "email": "student2@csun.edu",
    "firstName": "John",
    "lastName": "Doe",
    "isVerified": false,
    "profilePicture": null,
    "bio": null,
    "userType": "student",
    "createdAt": "2025-10-14T00:00:00.000Z",
    "city": null,
    "websites": []
  }
  ...
]
```

**Notes:** 
- This route is only available when `NODE_ENV` is set to `"development"`.
- Each item in the response is a **PublicUser** object (excludes sensitive fields like `passwordHashed`).

## Database Diagram
Campus Connect uses **Prisma ORM** to manage database models and relationships. 
**Prisma ERD:** 

## Error Handling and Status Codes
| Status Code | Meaning | Use Case | 
|-|-|-|
| 400 | Bad Request | Validation failure or invalid input.
| 401 | Unauthorized | Missing, invalid, or expired authentication token. |
| 404  | Not Found | Requested resource does not exist. |
| 409  | Conflict | Duplicate entry or constraint violation |
| 429 | Too Many Requests | Rate limit exceeded (e.g., excessive login attempts) |
| 500 | Internal Server Error | Unexpected server-side issue |