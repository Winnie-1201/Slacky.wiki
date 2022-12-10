This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.                     

**All Endpoints Require User Authentication**

# Channels (Full CRUD)
## Get all channels
Return all channels by default or with search query
* Request:
    * Method: GET
    * URL: `/api/channels?q=searchQuery`
    * Body: None

## Get one channel
Return one channel info by id
* Request:
    * Method: GET
    * URL: `/api/channels/:id`
    * Body: None

## Create one channel
Creates and returns a new channel
* Request:
    * Method: POST
    * URL: `/api/channels`
    * Body: 
        ```
        {
            "name": "New Channel",
            "description": "New Channel Description",
            "is_public": True,
        }
        ```

## Edit one channel
Updates and returns an existing channel
Require proper authorization: channel must belong to the current user
* Request:
    * Method: PUT
    * URL: `/api/channels/:id`
    * Body:
        ```
        {
            "name": "Edited Channel",
            "description": "Edited Channel Description",
            "is_public": False
        }
        ```

## Delete one channel
Deletes an existing channel
Require proper authorization: channel must belong to the current user
* Request:
    * Method: DELETE
    * URL: `/api/channels/:id`
    * Body: None


# Channel Messages (Full CRUD)
## Get channel messages
Return all messages from a channel
* Request
    * Method: GET 
    * URL: `/api/messages/channels/:channelId`
    * Body: None

## Create a message from a channel
Return a message from a channel
* Request
    * Method: POST
    * URL: `/api/messages/channels/channelId`
    * Body: 
        ```
        {
            userId: 1
            channelId: 1,
            content: “blablabla”
        }
        ```

## Edit a message from a channel
Return the updated massage from a channel
* Request:
    * Method: PUT
    * URL: `/api/messages/channels/:id` 
    * Body:
        ```
        {
            content: “blablabla”
        }
        ```

## Delete a message from a channel
Return deleted message from a channel
* Request
    * Method: DELETE
    * URL: `/api/messages/channels/:id`
    * Body: None


# Direct Messages - Live Chat
## Get direct messages 
Return all messages from a group
* Request:
  * Method: GET
  * URL: `/api/messages/groups/:groupId`
  * Body: None

## Create a message from a group
Create and return a new direct message
* Request:
  * Method: POST
  * URL: `/api/messages/groups/:groupId`
  * Body: 
    ```
    {
        groupId: 1,
        userId: 1,
        context: “Hello World!”
    }
    ```

# Search Messages
## Get search messages results
Return all messages responding to the keyword(s)
* Request:
  * Method: GET
  * URL: `/api/messages/`
  * Query Parameters:
    * content: keywords
  * Body: None

# Users
## Get one user
Return one user
* Request:
  * Method: GET
  * URL: `/api/users/:id`
  * Body: None

## Update a user
Return the updated user
* Request:
    * Method: PUT
    * URL: `/api/users/:id` 
    * Body:
        ```
        {
            username: “blablabla”,
            is_active: True,
            status: "new status",
        }
        ```