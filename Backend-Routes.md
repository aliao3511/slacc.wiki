# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `POST /api/users`- UsersController#create, sign up
* `PATCH /api/users/:id`- UsersController#update, edit
* `POST /api/users`- UsersController#destroy, delete account

## `session`
* `POST /api/session`- SessionsController#create, sign in
* `DELETE /api/session`- SessionsController#destroy, sign out

## `messages`
* `GET /api/messages/:id`- MessagesController#show, get message
* `POST /api/messages`- MessagesController#create, send message
* `PATCH /api/messages/:id`- MessagesController#update, edit message
* `DELETE /api/messages/:id`- MessagesController#destroy, delete message
* considering nesting message resource under channels

## `channels`
* `GET /api/channels/:id`- ChannelsController#show, get channel
* `POST /api/channels`- ChannelsController#create, create channel
* `DELETE /api/channels/:id`- ChannelsController#destroy, delete channel
* considering nesting channels resource under workspaces

## `workspaces`
* `GET /api/workspaces/:id`- ChannelsController#show, get workspace
* `POST /api/workspaces`- ChannelsController#create, create workspace






