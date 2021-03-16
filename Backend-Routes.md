## `HTML`
* `GET/` `StaticPagesController#root`

## API Endpoints
## `session`
* `POST /api/session` - Login Session
* `DELETE /api/session` - Logout Session
* `POST /api/signup` - Signup USer

## `dashboard`
* `GET /api/servers` - Returns server list
* `POST /api/servers/:id` - Allows user to create a server

## `server`
* `GET /api/servers` - Returns server list
* `GET /api/servers/:id` - Returns the server with the matched id
* `CREATE /api/servers` - Allows user to create a server
* `UPDATE /api/servers/:id` - Allows user to update server description
* `DESTROY /api/servers/serverid/:id` - Allows the server owner to delete the server


## `channel`
* `GET /api/servers/serverid/:id` - Returns the selected channel inside the server
* `CREATE /api/servers/serverid` - Allows user to create a channel
* `UPDATE /api/servers/serverid/:id` - Allows user to update channel description
* `DESTROY /api/servers/serverid/:id` - Allows the server owner to delete a channel



