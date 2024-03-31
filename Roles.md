# **Admin**
## (admin.js)
Contain Routes for each function
## (admin.controller.js)
- Functions
### `addCrafter `:
* Adds a new crafter user to the system.
* Validates the input data and ensures the user executing the action is an admin.
* Hashes the password using **bcrypt **before storing it.

### `getCrafter`:
* Retrieves information about crafters or project collaborators from the database.
* Differentiates behavior based on the role of the user executing the action.

### `deactivateUser`:
* Deactivates a user account, restricting access to the system.
* Requires the executing user to be an admin.
* Verifies user existence and status before deactivating.
* Provides clear error messages for various conditions.

### `selectfeatured`:

* Marks a project as featured based on completion status and admin authorization.
* Retrieves project details and updates its rating in the database.
* Ensures only admins can perform this action and handles errors appropriately.

### `createEvent`:
* Creates a new event in the system.
* Validates input data against predefined schemas.
* Ensures only admins can create events.
* Handles database interactions and provides informative responses.

#  **Organizer**
## (Organizer.js)
Contain Routes for each function
## (organizer.controller.js)

### `joinevent` Function:
* Ensures only organizers can access this function.
* Allows organizers to join events associated with their finished projects.
* Verifies request body and project ownership.

### `addtasks`
*  Enables organizers to add tasks to their projects.
*  Validates project ownership before adding tasks and Inserts tasks if they don't already exist in the database.

### ` showTask `
* Displays tasks associated with projects organized by the user.
* Fetches projects associated with the organizer and Retrieves tasks corresponding to each project.

#  **Crafter**
## (user.js)
Contain Routes for each function
## (user.controller.js)

### ` updateuser `
*  Allows crafters to update their user information based on provided data..
* Restricts access to organizers .

### ` join`
*  Enables crafters to request joining a project.
* Validates skills match between crafter and project.
*  Checks if project has available place.

### ` match` 
* Returns list of matching crafters based on skills or interests..

### `informations ` 
* Retrieves others crafter informations based on provided email like his skills and intrests and can not access to his personal information.

### `LendCenter` 
* Allows crafters to lend materials to a project after checks that crafter is part of the project..
* Adds material to project's inventory.
* Provides success message upon successful material lending.

### `LendMaterial ` 
*   Returns list of lent materials . 

### `chooseMaterial `
* Enables crafters to borrow materials from other crafters.
* Checks if material is not already owned.
* Updates crafter's materials and material quantity.
* Provides success message upon successful material borrowing.

### `statusTask ` 
* updates task completion status.
* Verifies valid task status.
* Increases the count of completed tasks.
