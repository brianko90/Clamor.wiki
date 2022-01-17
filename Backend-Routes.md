## HTML

* `GET` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET` `/api/users/:id` - Can get a user by their id
* `POST` `/api/users` - Creates a new user
* `PATCH` `/api/users/:id` - Updates user information
* `DELETE` `/api/users/:id` - Deletes a user

### `session` 

* `POST` `/api/session` - User logs in, creates a new session
* `DELETE` `/api/session` - User logs out, deletes a session

### `servers`

* `GET` `/api/servers` - Grabs all existing servers
* `GET` `/api/servers/:id` - Grabs a specific server by its id
* `POST` `/api/servers` - Creates a new server
* `DELETE` `/api/servers/:id` - Deletes an existing server
* `PATCH` `/api/servers/:id` - Updates an existing server

### `channels`

* `GET` `/api/channels` - Grabs all channels
* `POST` `/api/channels` - Creates a new channel
* `DELETE` `/api/channels/:id` - Deletes a channel
* `PATCH` `/api/channels/:id` - Updates an existing channel
* `GET` `/api/channels/:id/messages` - Gets all messages to this specific channel

### `messages`

* `POST` `/api/messages` - Creates a new message
* `DELETE` `/api/messages/:id` - Deletes a message
* `PATCH` `/api/messages/:id` - Updates a message
* `GET` `/api/conversations/:conversation_id/messages` - Gets all messages to a specific conversation
* `GET` `/api/channels/:channel_id/messages` - Gets all messages to a specific channel

### `conversations` 

* `GET` `/api/conversations` - Gets all conversations
* `GET` `/api/conversations/:id` - Gets a specific conversation
* `GET` `/api/conversations/:id/messages` - Gets all messages to a specific conversation
* `POST` `/api/conversations` - Creates a new conversation
* `DELETE` `/api/conversations/:id` - Deletes a conversation
* `PATCH` `/api/conversations/:id` - Updates a conversation
