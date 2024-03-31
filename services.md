# Project Filter(filter.js)
The `filter` function is responsible for retrieving projects from the database based on specified filter criteria. These criteria include skills, materials, size, and level.
- Constructs a SQL query dynamically based on provided filter parameters.
- Filters projects based on skills and materials using `FIND_IN_SET` function.
- Sorts projects by level in ascending or descending order.
## Request Parameters
- **Skills**: Comma-separated list of skills.
- **Materials**: Required materials for the project.
- **Size**: Size of the project.
- **Level**: Difficulty level of the project (e.g., beginner, advanced).


## URL Structure
- Filter criteria passed as query parameters in the URL.
- Example: `/projects/filter?skills=JavaScript,HTML&materials=Wood&size=Large&level=beginner`


# Notification Handler (notification.js)

The `notification` function manages the retrieval of collaboration requests based on user roles, delivering customized responses accordingly.

## Functionality
- Retrieves collaboration requests based on user roles (organizer or others).
- Constructs SQL queries dynamically to fetch pending collaboration requests.
- Returns JSON responses containing the requested notifications or appropriate error messages.
- Handles role verification and error handling to ensure proper functionality and response delivery.

## Role-based Access
- **Organizer**: Retrieves pending collaboration requests associated with projects managed by the organizer.
- **Others**: Retrieves all pending collaboration requests.

## Response
- If there are pending collaboration requests, the function returns a JSON object containing the notifications.
- If there are no pending requests, it returns a JSON object with a message indicating no pending requests.
- If the user is unauthorized (e.g., a crafter), it returns a JSON object with an error message indicating lack of access.

# Status Selection Handler (chooseStatus.js)

The `chooseStatus` function manages the selection of collaboration request statuses, updating the database accordingly based on user roles and provided parameters.

## Functionality
- Updates the status of collaboration requests in the database.
- Handles different status selections such as accept or reject.
- Modifies project-related data in response to status changes, such as updating the number of members or project process flow.
- Provides appropriate JSON responses indicating the success or failure of status updates.

## Request Parameters
- **user_email**: Email of the user associated with the collaboration request.
- **project_title**: Title of the project related to the collaboration request.
- **status**: Selected status for the collaboration request (e.g., accept, reject).

## Role-based Access
- **Crafter**: Unauthorized to access this functionality, receives a 401 status with an error message.
- **Organizer and others**: Permitted to update collaboration request statuses.

# Password Reset Endpoint (password.js)

The `password.js` file defines an Express route for resetting user passwords. It provides functionality to handle POST requests to reset a user's password based on their email address.

## Functionality
- Parses JSON request bodies to extract email and new password.
- Validates the new password to ensure it contains both letters and numbers.
- Calls the `updateUserPasswordByEmail` function from `passwordcontroller.js` to update the user's password in the database.
- Returns appropriate HTTP status codes and messages based on the outcome of the password update operation.


## Request Parameters
- **email**: Email address of the user requesting the password reset.
- **newPassword**: New password to set for the user's account.

## Validation
- Validates that the new password contains both letters and numbers.

# Password Controller (passwordcontroller.js)

The `passwordcontroller.js` file contains the `updateUserPasswordByEmail` function responsible for updating a user's password in the database.

## Functionality
- Updates the password for a user identified by their email address in the database.

## Function
- **updateUserPasswordByEmail**: Updates the user's password in the database based on their email address.

## Request Parameters
- **email**: Email address of the user whose password needs to be updated.
- **newPassword**: New password to set for the user's account.

## Database Interaction
- Executes an SQL query to update the user's password in the `users` table of the database.

## Error Handling
- Logs errors encountered during the password update process.
- Passes any encountered errors to the callback function.

