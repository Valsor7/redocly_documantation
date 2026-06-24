# NestJS User Management API - Usage Guide

This guide describes how to run the API, make HTTP requests to each endpoint using `curl`, and link requests to their formal definitions.

---

## Getting Started

To spin up the NestJS backend, run these commands inside the `../nest_test` directory:

1. **Install dependencies**:
   ```bash
   npm install
   ```
2. **Start the development server**:
   ```bash
   npm run start:dev
   ```
   The application will start by default on port `3000`. You should see terminal logs indicating the routes have been registered successfully.

---

## API Endpoints & Request Examples

Below is a detailed walkthrough of each endpoint. The headers point to their exact path specification inside the [openapi.yaml](openapi.yaml) file.

### 1. Root Hello Endpoint
* **API Specification Link**: [openapi.yaml#/paths/~1/get](openapi.yaml#/paths/~1/get)
* **Description**: Returns a simple greeting message from the API.
* **Request**:
  ```bash
  curl -X GET http://localhost:3000/
  ```
* **Response (200 OK)**: The API returns a JSON object.
  ```json
  {
    "message": "Hello from NestJS!"
  }
  ```

---

### 2. Create a User
* **API Specification Link**: [openapi.yaml#/paths/~1users/post](openapi.yaml#/paths/~1users/post)
* **Description**: Creates and registers a new user in the system. A unique `id` and `createdAt` timestamp are automatically generated.
* **Request Body (`createUserDto`)**: The request body should contain the user's details.
  ```bash
  curl -X POST http://localhost:3000/users \
    -H "Content-Type: application/json" \
    -d '{
      "username": "alicejones",
      "email": "alice.jones@example.com",
      "firstName": "Alice",
      "lastName": "Jones",
      "age": 28,
      "role": "user"
    }'
  ```
* **Response (201 Created)**: The newly created user object, including its unique ID and creation timestamp.
  ```json
  {
    "id": "7a35fe6b-07b1-4f99-a1b7-d3eb4706be87",
    "username": "alicejones",
    "email": "alice.jones@example.com",
    "firstName": "Alice",
    "lastName": "Jones",
    "age": 28,
    "role": "user",
    "isActive": true,
    "createdAt": "2026-06-24T07:51:30.123Z"
  }
  ```

---

### 3. Get All Users (with Query Filters)
* **API Specification Link**: [openapi.yaml#/paths/~1users/get](openapi.yaml#/paths/~1users/get)
* **Description**: Retrieves a list of all registered users. Supports optional filtering by user `role` and active `status`.
    *   **Query Parameter `role`**: Filters users by their assigned role. Accepts `admin` or `user`.
    *   **Query Parameter `isActive`**: Filters users by their active status. Accepts `true` or `false`.
* **Request (Get All Users)**:
  ```bash
  curl -X GET http://localhost:3000/users
  ```
* **Request (Filter by Admin role & Active status)**:
  ```bash
  curl -X GET "http://localhost:3000/users?role=admin&isActive=true"
  ```
* **Response (200 OK)**: An array of user objects matching the query criteria.
  ```json
  [
    {
      "id": "e2079bb1-e328-4ef6-81cf-22c60824ff6a",
      "username": "johndoe",
      "email": "john.doe@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "age": 30,
      "role": "admin",
      "isActive": true,
      "createdAt": "2026-01-01T00:00:00.000Z"
    }
  ]
  ```

---

### 4. Get User by ID
* **API Specification Link**: [openapi.yaml#/paths/~1users~1{id}/get](openapi.yaml#/paths/~1users~1{id}/get)
* **Description**: Retrieves detailed information for a specific user identified by their unique ID.
    *   **Path Parameter `id`**: The unique identifier of the user to retrieve.
* **Request**:
  ```bash
  curl -X GET http://localhost:3000/users/e2079bb1-e328-4ef6-81cf-22c60824ff6a
  ```
* **Response (200 OK)**: The user object corresponding to the provided ID.
  ```json
  {
    "id": "e2079bb1-e328-4ef6-81cf-22c60824ff6a",
    "username": "johndoe",
    "email": "john.doe@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "age": 30,
    "role": "admin",
    "isActive": true,
    "createdAt": "2026-01-01T00:00:00.000Z"
  }
  ```
* **Response (404 Not Found)**: Indicates that no user was found with the specified ID.

---

### 5. Update a User
* **API Specification Link**: [openapi.yaml#/paths/~1users~1{id}/put](openapi.yaml#/paths/~1users~1{id}/put)
* **Description**: Updates one or more fields for an existing user. Only provided fields will be modified; immutable fields like `id` and `createdAt` cannot be changed.
    *   **Path Parameter `id`**: The unique identifier of the user to update.
    *   **Request Body (`updateUserDto`)**: An object containing the fields to update.
* **Request**:
  ```bash
  curl -X PUT http://localhost:3000/users/e2079bb1-e328-4ef6-81cf-22c60824ff6a \
    -H "Content-Type: application/json" \
    -d '{
      "age": 31,
      "isActive": false
    }'
  ```
* **Response (200 OK)**: The updated user object.
  ```json
  {
    "id": "e2079bb1-e328-4ef6-81cf-22c60824ff6a",
    "username": "johndoe",
    "email": "john.doe@example.com",
    "firstName": "John",
    "lastName": "Doe",
    "age": 31,
    "role": "admin",
    "isActive": false,
    "createdAt": "2026-01-01T00:00:00.000Z"
  }
  ```
* **Response (404 Not Found)**: Indicates that no user was found with the specified ID.

---

### 6. Delete a User
* **API Specification Link**: [openapi.yaml#/paths/~1users~1{id}/delete](openapi.yaml#/paths/~1users~1{id}/delete)
* **Description**: Deletes a user from the system based on their unique ID.
    *   **Path Parameter `id`**: The unique identifier of the user to delete.
* **Request**:
  ```bash
  curl -X DELETE http://localhost:3000/users/8cb3897b-4022-4467-8898-bf8eb300c01a
  ```
* **Response (200 OK)**: A confirmation message and the details of the user that was successfully deleted.
  ```json
  {
    "message": "User with ID \"8cb3897b-4022-4467-8898-bf8eb300c01a\" successfully deleted",
    "deletedUser": {
      "id": "8cb3897b-4022-4467-8898-bf8eb300c01a",
      "username": "janesmith",
      "email": "jane.smith@example.com",
      "firstName": "Jane",
      "lastName": "Smith",
      "age": 25,
      "role": "user",
      "isActive": false,
      "createdAt": "2026-02-15T00:00:00.000Z"
    }
  }
  ```
* **Response (404 Not Found)**: Indicates that no user was found with the specified ID.