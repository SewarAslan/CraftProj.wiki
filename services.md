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

The `notification` function manages the retrieval of collaboration requests based on user roles (Organizer , Admin ,crafter).

## Functionality Role-based Access
### **Admin**
* **Crafter Join Requests**: Displays any join requests from crafters across all projects, irrespective of the organizer.
### **Organizer** 
* **Crafter Join Requests**: Shows join requests specifically for the organizer's projects, ensuring they only see requests relevant to their projects.
### **Crafter**
* **Project Status**: Displays the status (accepted or rejected) of projects the crafter has requested to join.
* **Tasks Information**: Provides details about tasks added by the organizer to the projects the crafter has joined.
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

# Email Sender Endpoint (email.js)

The `email.js` file defines an Express application with endpoints for sending emails and comparing verification codes.

## Functionality

- **send-email Endpoint**: Handles POST requests to send emails containing password recovery codes to the specified email address.
  - Utilizes the `sendMail` function from `emailcontroller.js` to send the email.
  - Generates a random code using the `generateRandomString` function.
  - Sends an email containing the generated code to the provided email address.
  - Returns a success message if the email is sent successfully.

- **compare-codes Endpoint**: Handles POST requests to compare provided verification codes with the code sent via email.
  - Compares the provided code with the code stored in the server.
  - Returns a success message if the codes match, or a failure message if they do not.




# Email Controller (emailcontroller.js)
This controller provides functionalities for sending recovery codes via email and comparing them for verification purposes, enhancing the security and usability of the password recovery process.

## Functionality

- **sendMaill Function**: Sends an email containing a randomly generated recovery code to the specified email address using Nodemailer.
- **compareCodes Function**: Compares the verification code sent via email with the code provided by the user.

## Dependencies

- **nodemailer**: Used to send emails.
- **generateRandomString Function**: Generates a random string of characters used as the recovery code.


# Job Information Endpoint (companies.js)
This endpoint facilitates the storage and retrieval of job information, enhancing the functionality of the application by providing a platform for managing job postings.

## Functionality

- **save-info Endpoint**: Handles POST requests to save job information to the database.
  - Validates the presence of required fields in the request body (`company_name`, `job_title`, `description`, `skillsneeded`, `company_email`).
  - Inserts the job information into the database table named `jobs`.
  - Returns a success message if the information is saved successfully.

- **get-info Endpoint**: Handles GET requests to retrieve job information from the database.
  - Executes a SELECT query to fetch all job information from the `jobs` table.
  - Returns the fetched job information as a JSON response.


## Dependencies

- **express**: Framework for building web applications in Node.js.
- **connection**: Connection to the database used to execute SQL queries.

