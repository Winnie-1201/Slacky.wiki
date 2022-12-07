# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * [ ] I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * [ ] I would like the website to log me in upon successful completion of the sign-up form.
      * [ ] So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * [ ] I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * [ ] So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * [ ] I would like to be able to enter my email and password on a clearly laid out form.
    * [ ] I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * [ ] I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * [ ] I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * [ ] I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## Groups

### Get Groups

* As a logged in user
  * [ ] I can see the list of the groups which I am in in the left sidebar 
  * [ ] When I click the groups under ‘Direct messages’ sidebar, I can see all the members’ icons   and name in the chat area and also the chat history. 
  * [ ] When I click the group title, I can see the group members and its topic 

### Create Groups

* As a logged in user, 
  * [ ] I can click the “+” sign to create a new group by typing the member’s name in the search bar  
  * [ ] I can search and find other users to add them to a new group,  
  * [ ] I can add a topic to the group 
  * [ ] For bonus: can invite friend to join via email 
  * [ ] When I click the “+” sign to create a new group, I can see all of the DMs I involved in with members’ name, most recent message and dates under the searching bar 
  * [ ] For bonus: autofill 

### Update Groups

* As a logged in user and a group member, I can edit the topic of the group 
  * [ ] I can add new users and make changes to the topic of the group
  * [ ] I can expand the group and change the topics.  
  * [ ] I can change the group DM to a private channel


## Channels

### View Channels

* As a logged in user, I want to be able to view my channel names. 
* When I'm on the home page: 
  * [ ] I can view my channel names. So that I can easily access each channel.

* As a logged in user, I want to be able to view all public channels and private channels I am a member of. 
* When I'm on the /channels page:  
  * [ ] I can view all public channels and my private channels are shown. 
  * [ ] (bonus) I can search all public channels and my private channels by their names or descriptions. 
  * [ ] (bonus) I can filter channels by channel type (private/public).  
  * [ ] (bonus) I can hide my own channels 

* As a logged in user, I want to be able to view a specific channel and its associated messages and members. 
* When I'm on the /channels/:id page: 
  * [ ] I can see a channel info summary including channel name and number of current members. 
  * [ ] I can view the all messages of the channel grouped by dates 
  * [ ] So that I can read and interact with the thoughts and memes of the channel members, and add my own thoughts and memes in the channel. 


### Create Channels 

* As a logged in user, I want to be able to create a new Channel. 
* When I'm on the home page: 
  * [ ] I can click the ‘Create a new channel’ button that takes me to the ‘Create a channel’ page where I can enter a name, description for a channel and set the channel private/public. 
  * [ ] I can click ‘Create’ to create the channel and will be taken to a page to add people or skip this step. 
  * [ ] I will eventually be taken to the newly created channel page. 

### Update Channels

* As a logged in user and organizer of a channel, I want to be able to edit my channel by clicking the channel name on the home page or the /channels/:id page.  
* When I'm on the home page or /channels/:id :  
  * [ ] I can click the channel name and be taken to a page to make permanent changes, including name, topic, description, members (add, remove, leave channel). 


### Delete Channels

* As a logged in user and organizer of a channel, I want to be able to delete my channel by clicking the channel name on the home page or the /channels/:id page.  
* When I'm on the home page or /channels/:id :  
  * [ ] I can click the channel name and be taken to a page with a button to delete the channel. 


## Direct Messages

### Get Group Messages

* As a logged-in user, I want to see a list of all my group messages to another user so that I can resume our previous chats. 
  * [ ] A list of messages I send ordered by Datetime. 
  * [ ] Each message block display user’s avatar, user name, create time, and message content 

### Create a Group Message

* As a logged-in user, I want to send direct messages to my contacts so that I can communicate with them. 
  * [ ] A form with large input field appear at the bottom of the page for user to input message content 
  * [ ] The input field has a placeholder in format “Message “ + user name(s)  
  * [ ] A button with paper airplane icon allowing the user to send this message 
  * [ ] The submit button color will be changed to green when the input field is filled 
  * [ ] If a new message is sent, it will display on the same page.   

### Edit A Group Message 

* As a logged-in user, I want to edit a direct message so that I can fix any typos. 
  * [ ] A menu button will appear when hover the message you send 
  * [ ] Then user can select “Edit message” from the dropdown 
  * [ ] A form with large input field with the original message appears allowing the user to change the content 
  * [ ] A green save button allows user to submit the changes  
  * [ ] The user can also choose to click a cancel button to exit the form without making any changes 


### Delete a Group Message

* As a logged-in user, I want to delete a direct message so that I can remove any inappropriate message I send. 
  * [ ] A menu button will appear when hover the message you send 
  * [ ] Then user can select “Delete message” from the dropdown 
  * [ ] A model pops up with the title “Delete message” and a warning “Are you sure you want to delete this message? This cannot be undone.” 
  * [ ] The message block will appear on the model 
  * [ ] If the user click the delete button, the message is removed from the list 
  * [ ] The user can also choose to click a cancel button or “X” button to exit the form without deleting  























