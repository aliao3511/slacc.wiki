# MVP List

Slacc, a Slack clone, is a messaging application primarily used for communication within a workplace. It allows for messaging across persistent channels organized by topic and private group as well as direct messaging.

0. Hosting on Heroku (7/29/2019, 1 day)

1. New account creation, login, guest/demo login (7/31/2019, 2 days)
* Users can sign up, sign in, and log out
* Users can use a demo login
* Most features, e.g. creating channels, sending messages, are disabled without a log in

2. Live chat (8/2/2019, 2 days)
* Users can create, read, update, and delete messages
* Users can read messages in their channels
* Messages in channels update in real time
* Messages in channels persist

3. Channels (8/4/2019, 2 days)
* Users can create, join, or delete channels
* Users can join multiple channels
* Users must be part of that channel to create, read, update, and delete messages
* Channels can be made private or public
* Channels can be deleted only by the owner of that channel
* Messages belong to specific channels and are only accessible from those channels

4. Direct messaging (8/6/2019, 2 days)
* Users can message other users directly
* Users can invite others to join an existing group message
* Users cannot invite others to join an existing one-to-one message
* Group messages are limited to 8 people at max
* Messages persist
* Direct messages are only visible to users that are part of that message

5. Team/Multiperson direct messaging (8/8/2019, 2 days)
* Users can create a workspace
* A workspace can host multiple channels and users
* Joining a workspace will automatically join user to certain channels
* Workspaces are hosted at custom paths, e.g. /app-academy
* Users must be invited to join a workspace

6. Search messages (8/10/2019, 2 days)
* Users can search through both direct messages and messages posted in channels

7. Notifications (8/12/2019, 2 days)
* Users receive notifications for new direct messages, and messages in channels, and teams