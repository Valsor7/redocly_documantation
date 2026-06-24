# NestJS User Management Application - Architecture & How It Works

This document describes the structure, design patterns, and runtime behavior of the NestJS application located in `../nest_test`.

## High-Level Architecture

The application is built on top of [NestJS](https://nestjs.com/), a progressive Node.js framework for building efficient, reliable, and scalable server-side applications. It follows a modular, controller-service-repository (in-memory) pattern to keep concerns separated.

```mermaid
graph TD
    Client[Client / HTTP Requests] -->|Sends Request| main.ts[main.ts: Bootstrap & validation]
    main.ts -->|Pipes Request Data| UsersController[UsersController: Handles routing & params]
    UsersController -->|Calls business logic| UsersService[UsersService: Core logic & data management]
    UsersService -->|Reads/Writes| InMemStore[(In-Memory Database array)]
    UsersService -->|Returns Entity| UsersController
    UsersController -->|Serializes JSON| Client
```

---

## File and Folder Structure

The relevant source files in the `src/` directory are organized as follows:

```text
src/
├── main.ts                     # Application entry point & configuration
├── app.module.ts               # Root module that bundles all features
├── app.controller.ts           # Root controller (provides Hello World endpoint)
├── app.service.ts              # Root service (hello world string provider)
└── users/                      # Users module directory
    ├── dto/                    # Data Transfer Objects for validation
    │   ├── create-user.dto.ts  # Input validation schema for user creation
    │   └── update-user.dto.ts  # Input validation schema for user updates
    ├── entities/               # Data models / entity definitions
    │   └── user.entity.ts      # User TypeScript interface/class
    ├── users.controller.ts     # Maps endpoints to UsersService methods
    ├── users.module.ts         # Registers Users controller and service
    └── users.service.ts        # Business logic & in-memory data store
```

---

## Technical Flow & Core Logic

### 1. Bootstrapping & Validation Pipeline (`main.ts`)
The application starts from `src/main.ts`. It registers a global `ValidationPipe` with the following rules:
- **`whitelist: true`**: Automatically strips any properties from the request body that do not have validation decorators in the DTO. This prevents clients from injecting unexpected fields (e.g., trying to write to the `id` or `createdAt` fields directly).
- **`transform: true`**: Automatically converts request payloads into instances of their corresponding DTO classes and transforms primitive types where needed.

### 2. The Users Controller (`users.controller.ts`)
The `UsersController` acts as the routing layer. It defines 5 HTTP operations:
- `POST /users` - Invokes creation logic using a `CreateUserDto` payload.
- `GET /users` - Retrieves users, supporting optional query parameters: `isActive` (boolean, automatically transformed from 'true'/'false' strings in URL), and `role` (string, accepted values: 'admin' or 'user').
- `GET /users/:id` - Retrieves a user by their UUID.
- `PUT /users/:id` - Modifies a user using an `UpdateUserDto` payload.
- `DELETE /users/:id` - Removes a user and outputs a message alongside the deleted record.

### 3. Business Logic & Persistence (`users.service.ts`)
Since this is a lightweight demonstration, data is stored in-memory using a private class array (`private users: User[]`).

* **In-Memory Store**: Prefilled with two default users:
  1. John Doe (`admin`, active)
  2. Jane Smith (`user`, inactive)
* **User ID Generation**: User IDs are generated as UUID v4 strings dynamically using Node's standard `crypto.randomUUID()`.
* **Creation Defaults**: During user creation, if `isActive` is not provided, it defaults to `true`. The `createdAt` date is automatically generated as `new Date()`.
* **Safe Updating**: The update logic filters out `undefined` fields from `UpdateUserDto` using `Object.fromEntries` to prevent overwriting existing data. It also explicitly preserves system properties (`id` and `createdAt`) from being overridden.
* **Error Handling**: Standard HTTP status exceptions from NestJS are thrown. For example, if a user ID is not found in `findOne`, `update`, or `remove`, the service throws a `NotFoundException` (which compiles to a `404 Not Found` response with a JSON body).