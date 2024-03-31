---

# Authentication and Authorization System Wiki

## Introduction
Welcome to the Authentication and Authorization System Wiki! This documentation provides an overview of the authentication and authorization system implemented in the project. The system handles user authentication, user signup, and user logout functionalities using JSON Web Tokens (JWT).

## Authentication Routes (auth.js)
The authentication routes include the following endpoints:

1. **POST /login**
   - Endpoint for user login.
   - Calls the `login` function from the auth controller to authenticate users.
   - Requires email and password in the request body.

2. **POST /signup**
   - Endpoint for user signup.
   - Calls the `signup` function from the auth controller to register new users.
   - Requires user details like username, email, password, role, skills, interests, and materials in the request body.

3. **DELETE /logout**
   - Endpoint for user logout.
   - Calls the `logout` function from the auth controller to invalidate the user's token and log them out.
   - Requires authentication using JWT.

## Middleware Used (middleware.js)
The middleware includes the following functions:

- **authenticateJWT**: Middleware function for authenticating JSON Web Tokens (JWT).
- **generateAccessToken**: Function to generate access tokens for authenticated users.

## Auth Controller (auth.controller.js)
The auth controller contains functions for handling user authentication, user signup, and user logout:

- **login**: Function to authenticate users based on email and password.
- **signup**: Function to register new users with hashed passwords.
- **logout**: Function to invalidate user tokens and log them out.

## Validation Schemas (auth.validation.js)
The validation schemas define the structure and constraints for user input validation using Joi:

- **loginSchema**: Schema for validating login request body.
- **signupSchema**: Schema for validating signup request body.
- **addCrafterSchema**: Schema for validating crafter signup request body.
- **addProjectSchema**: Schema for validating project creation request body.
- **updateProjectSchema**: Schema for validating project update request body.
- **createEventSchema**: Schema for validating event creation request body.
- **joineventSchema**: Schema for validating event join request body.

## Conclusion
The Authentication and Authorization System offers a secure way to manage user authentication and authorization within the project. Refer to this documentation for detailed usage instructions.

---