
# Backend Routes
## HTML
``GET / StaticPagesController#root``
## API Endpoints
### **users**

``GET /api/users - returns the user information``
``POST /api/users - sign up``

### session
`POST /api/session - log in`

`DELETE /api/session - log out`

### servers
``GET /api/servers - returns server information (subscribed server index)``

``POST /api/servers/ - creates a server``

``PATCH /api/servers/:id - edit server name``

``DELETE /api/servers/:id - remove a server``


### channels
`POST /api/servers/:server_id/channels/ - create new channel`

`PATCH /api/channels/:channel_id - edit channel name`

`DELETE /api/channels/:channel_id - delete channel`

`GET /api/:server_id/channels - list server channels`


### messages
`POST /api/messages - create new message`

`DELETE /api/messages/:message_id - delete messages`

`GET /api/channels/:channel_id/messages - get channel messages`

`PATCH /api/messages/:message_id - edit message`

### direct message

