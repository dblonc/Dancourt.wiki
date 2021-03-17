## `HTML`
* `GET/` `StaticPagesController#root`

## API Endpoints
## `session`
* `POST /api/session` - Login Session
* `DELETE /api/session` - Logout Session

## `server`
* `GET /api/servers` - Returns server list
* `GET /api/servers/:id` - Returns the server with the matched id with channels and messages in that channel
* `CREATE /api/servers` - Allows user to create a server
* `UPDATE /api/servers/:id` - Allows user to update server description
* `DELETE /api/servers/:id` - Allows the server owner to delete the server


## `channel`
* `CREATE /api/channel/:id` - Allows user to create a channel
* `UPDATE /api/channel/:id` - Allows user to update channel description
* `DELETE /api/channel/:id` - Allows the server owner to delete a channel

## `users`
* `POST /api/users` - Signup User

## `messages`
* `UPDATE /api/channel/:id` - Allows a user to edit their own message
* `DELETE /api/channel/:id` - Allows a user to delete their own message


