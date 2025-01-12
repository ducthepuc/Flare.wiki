## Overview

Flare's backend provides multiple endpoints to interact with user accounts, profiles, and courses. Below is a summary of the available API endpoints:

## Authentication Endpoints

1. User Login

**Endpoint:** `/api/uauth:def`

**Method:** POST

**Description:** Authenticates a user using their email and password.

**Request Body:**
```python
{
  "email": "user@example.com",
  "password": "yourpassword"
}
```

**Response:**
```python
{
  "result": true,
  "reason": "Cuz you put everything in correctly!",
  "data": {
    "username": "JohnDoe",
    "token": "abc123",
    "id": 1
  }
}
```

2. User Registration

**Endpoint:** `/api/user_make:def`

**Method:** POST

**Description:** Registers a new user.

**Request Body:**
```python
{
  "name": "JohnDoe",
  "email": "user@example.com",
  "password": "yourpassword",
  "confirm_password": "yourpassword"
}
```
Response:
```python
{
  "result": true,
  "reason": "All info is right!"
}
```

## User Profile Endpoints

1. Get User by Token

**Endpoint:** `/api/get_user_by_token`

**Method:** GET

**Description:** Retrieves a user profile using their authorization token.

**Headers:**
```python
Authorization: Bearer <token>
```
**Response:**
```python
{
  "username": "JohnDoe",
  "id": 1
}
```
Get User Profile

Endpoint: /api/me

Method: GET

Description: Retrieves detailed information about the logged-in user.

Headers:

Authorization: Bearer <token>

Response:

{
  "username": "JohnDoe",
  "bio": "Hello World!",
  "streak": 10,
  "profilePicture": "http://localhost:5000/cdn/pfp/1",
  "id": 1
}

Update Profile

Endpoint: /api/v1/configure

Method: PUT

Description: Updates user details such as username or bio.

Request Body:

{
  "username": "NewName",
  "bio": "Updated bio"
}

Response:

{
  "response": true
}