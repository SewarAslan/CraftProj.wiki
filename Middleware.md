This Node.js module manages JSON Web Token (JWT) authentication .It ensures secure access to routes by verifying the validity of JWTs. Integrate this module into Express.js applications to enforce secure access control based on JWT authentication. By applying the `authenticateJWT` middleware to relevant routes, only authenticated users with valid JWTs can access protected resources.


- **Features**:
  - Validates the presence of a JWT in the request headers.
  - Verifies the JWT's authenticity using a predefined secret key.
  - Checks the database to confirm the token's validity and expiration status.
  - Grants access to protected resources if the JWT is valid and present in the database.

- **Exports**:
  - `authenticateJWT`: Middleware function for JWT authentication.
  - `JWT_SECRET_KEY`: Secret key used for JWT verification.



