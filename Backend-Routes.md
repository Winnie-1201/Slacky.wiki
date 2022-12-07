This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.                     

**All Endpoints Require User Authentication**

# Group Messages
## Get group messages 
Return all messages from a group
* Request:
  * Method: GET
  * URL: `/api/messages/groups/:groupId`
  * Body: None

## Create a message from a group
Create and return a new group message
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

## Edit a message from a group
Edit and return the group message
* Request:
    * Method: PUT
    * URL: `/api/messages/groups/:id`
    * Body: 
        ```
        {
            context: “Bye World!”
        }
        ```

## Delete a message from a group
Delete a group message
* Request:
    * Method: DELETE
    * URL: `/api/messages/groups/:id`
    * Body: None


# Channel Messages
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


# Groups
## Get all groups by default or with search query
* Request:
    * Method: GET
    * URL: `/api/groups?q=searchQuery`
    * Body: None

## Get one group
Return one group info by id
* Request:
    * Method: GET
    * URL: `/api/groups/:id`
    * Body: None

## Create one group
Creates and returns a new group
* Request:
    * Method: POST
    * URL: `/api/groups`
    * Body:
        ```
        {
            ‘userIds’:[1,2,3,4,5],
            ‘topics’:‘aaabbb’
        }
        ```
## Edit one group
Updates topics and add members to an existing group
* Request:
    * Method: PUT
    * URL: `/api/groups/:id`
    * Body:
        ```
        {
            ‘userIds’:[1,2,3,4,5,6,7],
            ‘topics’: “blablabla”
        }
        ```

# Channels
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