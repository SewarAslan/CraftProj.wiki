## Collaborative Chat API

The Collaborative Chat API is designed to facilitate real-time messaging within collaborative projects. It allows authorized users to send, fetch, and clear messages in group chats associated with specific projects.

### Functionality

1. **Send Message to Group Chat**
   - Description: Adds a message to the group chat of the specified project.
   - Authorization: Requires JWT authentication with roles ['crafter', 'organizer', 'admin'].
   - Parameters:
     - `projectName`: Name of the project.
     - `content`: Content of the message.
   - Response: Returns a success message upon successfully sending the message.

2. **Fetch Messages from Group Chat**
   - Description: Retrieves messages from the group chat of the specified project.
   - Authorization: Requires JWT authentication with roles ['crafter', 'organizer', 'admin'].
   - Parameters:
     - `projectName`: Name of the project.
   - Response: Returns an array of messages from the group chat.

3. **Clear Group Chat**
   - Description: Clears all messages from the group chat of the specified project.
   - Authorization: Requires JWT authentication as the project organizer.
   - Parameters:
     - `projectName`: Name of the project.
   - Response: Returns a success message upon successfully clearing the chat.


