---

# Authentication Middleware Wiki

## Introduction
This wiki provides documentation for the authentication middleware used in the project management system. The middleware verifies JSON Web Tokens (JWT) passed in request headers to ensure user authenticity.

## Overview
The authentication middleware includes:
1. **JWT Module**: Utilizes `jsonwebtoken` for token generation and verification.
2. **JWT Secret Key**: A key (`JWT_SECRET_KEY`) ensures token integrity.
3. **Database Connection**: Interacts with the database to validate tokens.
4. **Middleware Function**: `authenticateJWT` function authenticates tokens.

## Middleware Functionality
- Extracts JWT token from request headers.
- Verifies token using secret key.
- Queries database to check token existence.
- Attaches decoded user info to `req.user`.
- Returns appropriate error responses.

## Usage
Apply the middleware to routes requiring authentication.

## Conclusion
This wiki outlines the authentication middleware's role in verifying JWTs for user authentication. Use it for understanding and applying authentication in the project management system.

---