---

# Project Management System Wiki
* **Project.contoller.js**
## Introduction
Welcome to the Project Management System Wiki! This repository contains JavaScript code for a project management system built using Node.js and Express.js. The system facilitates project management tasks such as adding, updating, and deleting projects, changing project statuses, and retrieving project details.

## Usage
The project management system offers RESTful API endpoints for managing projects:

1. **POST /addproject**
   - Add a new project to the database.
   - Requires authentication.
   - Parameters include project details like title, description, level, materials, size, organizer email, skills, and image.

2. **POST /deleteproject**
   - Delete a project from the database.
   - Requires authentication.
   - Parameters include the ID of the project to delete.

3. **POST /updateproject**
   - Update an existing project in the database.
   - Requires authentication.
   - Parameters include the ID of the project to update and updated project details.

4. **POST /changeProjStatus**
   - Change the status of a project.
   - Requires authentication.
   - Parameters include the title of the project to update.

5. **GET /getproject**
   - Retrieve projects from the database.
   - Requires authentication.
   - Returns a list of projects with their details.

## Libraries Used
The project management system utilizes the following libraries:

- Express.js: Web application framework for Node.js.
- Multer: Middleware for handling file uploads.
- MySQL: Node.js driver for MySQL databases.
- Path: Module for working with file and directory paths.
- Joi: Data validation library for JavaScript.

## Conclusion
The Project Management System offers an efficient way to manage projects through a set of RESTful API endpoints.
---
---

* **# Project Routes Wiki**

## Introduction
Welcome to the Project Routes Wiki! This page provides documentation for the routes related to project management in the project management system. These routes handle various CRUD (Create, Read, Update, Delete) operations for projects.

## Routes Overview
The project routes include the following endpoints:

1. **POST /project**
   - Add a new project.
   - Requires authentication using JSON Web Tokens (JWT).
   - Calls the `addproject` function from the project controller.

2. **DELETE /project**
   - Delete a project.
   - Requires authentication using JSON Web Tokens (JWT).
   - Calls the `deleteproject` function from the project controller.

3. **PATCH /project**
   - Update a project.
   - Requires authentication using JSON Web Tokens (JWT).
   - Calls the `updateproject` function from the project controller.

4. **GET /project**
   - Retrieve projects.
   - Requires authentication using JSON Web Tokens (JWT).
   - Calls the `getproject` function from the project controller.

5. **PATCH /ProjStatus**
   - Change the status of a project.
   - Requires authentication using JSON Web Tokens (JWT).
   - Calls the `changeProjStatus` function from the project controller.

## Middleware Used
The routes utilize the following middleware:

- **authenticateJWT**: Middleware function for authenticating JSON Web Tokens (JWT). Imported from the `middleware.js` file.

## Controller Functions
The controller functions associated with each route handle the business logic and database operations related to projects.

## Conclusion
The Project Routes Wiki provides an overview of the available endpoints for managing projects in the project management system. Refer to this documentation for detailed usage instructions.

---