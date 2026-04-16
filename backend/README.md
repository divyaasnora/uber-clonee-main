# User Registration API Documentation

## Overview
This document provides detailed information about the User Registration endpoint.

---

## Endpoint: Register User

### Description
This endpoint allows new users to register an account in the Uber Clone application. It validates user input, hashes the password using bcrypt, creates a new user record in the database, and returns an authentication token.

### Request Details

**HTTP Method:** `POST`

**Route:** `/users/register`

**Base URL:** `http://localhost:<PORT>`

---

## Request Body

The request body must be sent as JSON with the following fields:

| Field | Type | Required | Validation Rules | Description |
|-------|------|----------|------------------|-------------|
| `email` | String | Yes | Must be a valid email format | User's email address (must be unique) |
| `fullname.firstName` | String | Yes | Minimum 3 characters | User's first name |
| `fullname.lastName` | String | No | Minimum 3 characters | User's last name |
| `password` | String | Yes | Minimum 6 characters | User's password (will be hashed with bcrypt) |

### Example Request

```json
{
  "email": "user@example.com",
  "fullname": {
    "firstName": "John",
    "lastName": "Doe"
  },
  "password": "securePassword123"
}
```

---

## Response

### Success Response (201 Created)

**Status Code:** `201`

**Response Body:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "_id": "507f1f77bcf86cd799439011",
    "fullname": {
      "firstName": "John",
      "lastName": "Doe"
    },
    "email": "user@example.com",
    "socketId": null,
    "__v": 0
  }
}
```

### Error Response (400 Bad Request)

**Status Code:** `400`

**Response Body:**
```json
{
  "errors": [
    {
      "msg": "Invalid Email",
      "param": "email",
      "location": "body"
    }
  ]
}
```

---

## Status Codes

| Code | Description |
|------|-------------|
| `201` | User successfully registered. Returns authentication token and user object. |
| `400` | Bad Request - Validation error(s). Check request body for invalid fields. |
| `500` | Internal Server Error - Database or server error. |

---

## Validation Rules Summary

- ✅ **Email:** Must be a valid email format (e.g., `user@example.com`)
- ✅ **First Name:** Minimum 3 characters required
- ✅ **Password:** Minimum 6 characters required
- ✅ **Email Uniqueness:** Each email can only be registered once in the system

---

## Security Notes

- Passwords are hashed using bcrypt with a salt round of 10
- Authentication tokens are generated using JWT and signed with `JWT_SECRET` from environment variables
- Never send passwords in plain text; always use HTTPS in production
- The password field is not returned in the response for security

---

## Example Usage

### Using cURL

```bash
curl -X POST http://localhost:5000/users/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "fullname": {
      "firstName": "John",
      "lastName": "Doe"
    },
    "password": "securePassword123"
  }'
```

### Using JavaScript (Fetch API)

```javascript
fetch('http://localhost:5000/users/register', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    email: 'user@example.com',
    fullname: {
      firstName: 'John',
      lastName: 'Doe'
    },
    password: 'securePassword123'
  })
})
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.error('Error:', error));
```

