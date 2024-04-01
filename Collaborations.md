## Collaborative Chat API

The Collaborative Chat API is designed to facilitate real-time messaging within collaborative projects. It allows authorized users to send, fetch, and clear messages in group chats associated with specific projects.

### Endpoints

1. **Send Message to Group Chat**
   - Endpoint: `/sendMsgToGroupChat`
   - Method: POST
   - Description: Adds a message to the group chat of the specified project.
   - Authorization: Requires JWT authentication with roles ['crafter', 'organizer', 'admin'].
   - Parameters:
     - `projectName`: Name of the project.
     - `content`: Content of the message.
   - Response: Returns a success message upon successfully sending the message.

2. **Fetch Messages from Group Chat**
   - Endpoint: `/getChat`
   - Method: POST
   - Description: Retrieves messages from the group chat of the specified project.
   - Authorization: Requires JWT authentication with roles ['crafter', 'organizer', 'admin'].
   - Parameters:
     - `projectName`: Name of the project.
   - Response: Returns an array of messages from the group chat.

3. **Clear Group Chat**
   - Endpoint: `/clearChat`
   - Method: POST
   - Description: Clears all messages from the group chat of the specified project.
   - Authorization: Requires JWT authentication as the project organizer.
   - Parameters:
     - `projectName`: Name of the project.
   - Response: Returns a success message upon successfully clearing the chat.

### Controller Functions

- **sendMsg**: Handles sending messages to the group chat. Checks user roles and project ownership before adding the message to the chat.
- **fetchMsgs**: Retrieves messages from the group chat based on the project name. Checks user roles and project ownership.
- **clearChat**: Clears all messages from the group chat of the specified project. Validates user authorization as the project organizer.

### Technologies Used

- Node.js
- Express.js
- JWT for authentication
- MySQL for database operations

### Usage

The API endpoints can be integrated into collaborative project management systems to enable communication among project members.

### Note

This API is designed for internal use within collaborative projects and should be properly secured and authenticated before deployment to production environments.