---

# Project Management System Wiki

## Introduction
Welcome to the Project Management System Wiki! This documentation provides an overview of the project management system built using Node.js and Express.js. The system facilitates various project management tasks such as adding, updating, and deleting projects, changing project statuses, and retrieving project details.

## Project Routes Overview
The project routes include the following endpoints:

1. **POST /project**
   - Calls the `addproject` function from the project controller to add a new project.


2. **DELETE /project**
   - Calls the `deleteproject` function from the project controller to delete a project using ID project.


3. **PATCH /project**
   - Calls the `updateproject` function from the project controller to update a project.


4. **GET /project**
   - Calls the `getproject` function from the project controller to retrieve project details.


5. **PATCH /ProjStatus**
   - Calls the `changeProjStatus` function from the project controller to change the status of a project.


## Middleware Used
The routes utilize the following middleware:
- **authenticateJWT**: Middleware function for authenticating JSON Web Tokens (JWT). Imported from the `middleware.js` file.
-  authentication : **admin** can manage any project  , **organizer** manage a project he organize it 
## Project Controller Overview
The project controller (`project.controller.js`) contains functions for managing projects, including adding, updating, deleting, and changing project statuses, (`project.js`)  contain end point for each functionality

## Usage
The project management system provides RESTful API endpoints for managing projects. Each endpoint requires authentication using JWT.

## Libraries Used
The project management system utilizes the following libraries:
- Express.js: Web application framework for Node.js.
- Multer: Middleware for handling file uploads.
- MySQL: Node.js driver for MySQL databases.
- Path: Module for working with file and directory paths.
- Joi: Data validation library for JavaScript.

## Conclusion
The Project Management System offers a comprehensive set of API endpoints for efficient project management. Refer to this documentation for detailed usage instructions.

---