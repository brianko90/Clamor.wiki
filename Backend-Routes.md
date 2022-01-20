## HTML

* `GET` `StaticPagesController#root`

## API Endpoints

### `users`

* `GET` `/api/users/:user_id` - Can get a user by their id
* `POST` `/api/users` - Creates a new user
* `PATCH` `/api/users/:user_id` - Updates user information
* `DELETE` `/api/users/:user_id` - Deletes a user

### `session` 

* `POST` `/api/session` - User logs in, creates a new session
* `DELETE` `/api/session` - User logs out, deletes a session

### `servers`

* `GET` `/api/servers` - Grabs all existing servers
* `GET` `/api/servers/:server_id` - Grabs a specific server by its id
* `POST` `/api/servers` - Creates a new server
* `DELETE` `/api/servers/:server_id` - Deletes an existing server
* `PATCH` `/api/servers/:server_id` - Updates an existing server

### `channels`

* `GET` `/api/channels` - Grabs all channels
* `POST` `/api/channels` - Creates a new channel
* `DELETE` `/api/channels/:channel_id` - Deletes a channel
* `PATCH` `/api/channels/:channel_id` - Updates an existing channel
* `GET` `/api/channels/:channel_id/messages` - Gets all messages to this specific channel

### `messages`

* `POST` `/api/messages` - Creates a new message
* `DELETE` `/api/messages/:message_id` - Deletes a message
* `PATCH` `/api/messages/:message_id` - Updates a message
* `GET` `/api/channels/:channel_id/messages` - Gets all messages to a specific channel

### `serverMemberships` 

* `POST` `/api/memberships` - Adds a user to a server
* `DELETE` `/api/memberships/:server_id` - Removes a user from the server

### `dmMemberships`

* `POST` `/api/dmMemberships` - Adds a user to a direct message conversation
* `DELETE` `/api/dmMemberships/:dm_id` - Removes a user from a direct message conversation

