# NestJS User Management API - Frequently Asked Questions (FAQ)

Here are the most common questions regarding the operation, constraints, and configuration of the User Management API.

---

### Q1: Is user data persisted across server restarts?
**A**: No. The application uses a simple, in-memory array (`private users: User[]`) in the `UsersService`. When the server is restarted or crashes, all created or updated user data is reset to the default two seed users:
* John Doe (`admin`, active)
* Jane Smith (`user`, inactive)

If database persistence is needed in the future, a repository layer using an ORM like TypeORM or Prisma should be integrated.

---

### Q2: Why did my POST/PUT request fail with validation errors?
**A**: The application uses NestJS `ValidationPipe` combined with `class-validator` decorators. Input properties must satisfy the following constraints:
* `username`: Must be a non-empty string.
* `email`: Must be a valid email format (e.g. `user@example.com`).
* `firstName` / `lastName`: Must be non-empty strings.
* `age`: Must be a number and greater than or equal to `0`.
* `role`: Must be exactly `'admin'` or `'user'`.
* `isActive` (optional): Must be a boolean (`true`/`false`).

Any invalid payloads result in a `400 Bad Request` containing an array of specific validation error messages.

---

### Q3: Why are extra fields in my request body ignored by the server?
**A**: In `main.ts`, the global validation pipe has `whitelist: true` enabled. This automatically strips out any property from the input JSON object that is not explicitly declared with a validator decorator in the `CreateUserDto` or `UpdateUserDto`. This is a security measure to prevent parameter injection.

---

### Q4: Can I change a user's ID or creation date using the Update endpoint?
**A**: No. The service layer is designed to explicitly safeguard system-controlled values:
```typescript
const updatedUser: User = {
  ...existingUser,
  ...cleanUpdates,
  id: existingUser.id,        // Retains original ID
  createdAt: existingUser.createdAt, // Retains original timestamp
};
```
Any `id` or `createdAt` fields supplied in the request body will be safely ignored.

---

### Q5: How do I change the port that the application runs on?
**A**: The application uses the `PORT` environment variable if available, defaulting to `3000`. You can start the server on a different port (for example, `4000`) by setting the variable in your terminal:
```bash
PORT=4000 npm run start:dev
```

---

### Q6: How do the query filters on `GET /users` work?
**A**: You can filter users by their role and status. 
* To filter by role, use `role=admin` or `role=user`.
* To filter by status, use `isActive=true` or `isActive=false`.

These filters can be combined, for example: `GET /users?role=admin&isActive=true`. The controller automatically converts the string query value for `isActive` into a proper boolean for the service.
