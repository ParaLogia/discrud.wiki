# Backend Routes

## HTML
 + `GET / StaticPagesController#root`

## API Endpoints
### `users`
 + `GET /api/servers/:server_id/users` - gets all members of a server, with just basic data (e.g. username)
 + `GET /api/users/:id` - gets more specific data for a given user
 + `POST /api/users/` - register

### `session`
 + `POST /api/session/` - login
 + `DELETE /api/session/` - logout

### `servers`
 + `GET /api/servers` - gets all servers that the current user is a member of
 + `GET /api/servers/:id` - gets a specific server, including channels
 + `POST /api/servers` - create a new server
 + `PATCH /api/servers/:id` - edit a server
 + `DELETE /api/server/:id` - delete a server
 + `GET /api/servers/search?query=QUERY_STRING` - searches all servers with a given query string
 
### `channels`
 + `GET /api/servers/:server_id/channels` - gets all channels of a given server
 + `GET /api/channels/:id` - gets a specific channel, including messages
 + `POST /api/servers/:server_id/channels` - create a new channel
 + `PATCH /api/channels/:id` - edit a channel
 + `DELETE /api/channels/:id` - delete a channel

### `messages`
 + `GET /api/channels/:channel_id/messages` - gets all messages of a given channel (Bonus: limit to a time range)
 + `POST /api/channels/:channel_id/messages` - post a message to the given channel
 + `PATCH /api/messages/:id` - edit a message
 + `DELETE /api/messages/:id` - delete a message

### `memberships`
 + `POST /api/servers/:server_id/memberships` - joins a given server as the current user
 + `DELETE /api/memberships/:id` - leaves a given server as the current user