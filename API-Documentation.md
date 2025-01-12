## Overview

Flare's backend provides multiple endpoints to interact with user accounts, profiles, and courses. Below is a summary of the available API endpoints:

## Authentication Endpoints

1. **User Login**

   - **Endpoint:** `/api/uauth:def`

   - **Method:** POST

   - **Description:** Authenticates a user using their email and password.

   - **Request Body:**
     ```json
     {
       "email": "user@example.com",
       "password": "yourpassword"
     }
     ```

   - **Response:**
     ```json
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

2. **User Registration**

   - **Endpoint:** `/api/user_make:def`

   - **Method:** POST

   - **Description:** Registers a new user.

   - **Request Body:**
     ```json
     {
      "name": "JohnDoe",
      "email": "user@example.com",
      "password": "yourpassword",
      "confirm_password": "yourpassword"
     }
     ```
    - **Response:**
      ```json
      {
       "result": true,
       "reason": "All info is right!"
      }
      ```

## User Profile Endpoints

1. **Get User by Token**

   - **Endpoint:** `/api/get_user_by_token`

   - **Method:** GET

   - **Description:** Retrieves a user profile using their authorization token.

   - **Headers:**
     ```json
     Authorization: Bearer <token>
     ```
   - **Response:**
     ```json
     {
      "username": "JohnDoe",
      "id": 1
     }
     ```

3. **Get User Profile**

   - **Endpoint:** `/api/me`

   - **Method:** GET

   - **Description:** Retrieves detailed information about the logged-in user.

   - **Headers:**
     ```json
     Authorization: Bearer <token>
     ```
   - **Response:**
     ```json
     {
      "username": "JohnDoe",
      "bio": "Hello World!",
      "streak": 10,
      "profilePicture": 
      "http://localhost:5000/cdn/pfp/1",
      "id": 1
     }
     ```

4. **Update Profile**

   - **Endpoint:** `/api/v1/configure`

   - **Method:** PUT

   - **Description:** Updates user details such as username or bio.

   - **Request Body:**
     ```json
     {
      "username": "NewName",
      "bio": "Updated bio"
     }
     ```
   - **Response:**
     ```json
     {
      "response": true
     }
     ```

## Course Management Endpoints

1. **Get All Courses**
   - **Endpoint**: `/api/courses`
   - **Method**: GET
   - **Description**: Fetches a list of all courses available in the system.
   - **Response**:
     ```json
     [
       {
         "id": "course1",
         "title": "Intro to Python",
         "creator": "JohnDoe",
         "tags": ["programming", "python"]
       }
     ]
     ```

2. **Get Specific Course**
   - **Endpoint**: `/api/course/<course_id>`
   - **Method**: GET
   - **Description**: Retrieves details of a specific course using its ID.
   - **Response**:
     ```json
     {
       "id": "course1",
       "title": "Intro to Python",
       "creator": "JohnDoe",
       "tags": ["programming", "python"]
     }
     ```

3. **Update Course Progress**
   - **Endpoint**: `/api/course_progress`
   - **Method**: POST
   - **Description**: Updates the progress of a user in a specific course.
   - **Request Body**:
     ```json
     {
       "user_id": 1,
       "course_title": "Intro to Python",
       "progress": 50,
       "current_step": 5
     }
     ```
   - **Response**:
     ```json
     {
       "result": true
     }
     ```

[Back to Home](https://github.com/ducthepuc/Flare/wiki/Home)