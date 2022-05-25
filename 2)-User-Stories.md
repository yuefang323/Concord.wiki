### User stories

Frances
User, fill out score card, database schema

Lincoln
Chats & Direct messages

Fang
Servers & Channels

*** Template ***
Title: Feature - break in to cruds subtitles
As a logged in user...
Acceptance Criteria:
Checkboxes of Functionality of curds

**** Servers & Channels ********
## Servers 
### Create Servers

* As a logged in user, I want to be able to create new servers at a user home page.
  * So that I can invite people to join my new server and build up my own community. 
**Acceptance Criteria**
- [ ] On the left sidebar of my home page, there should be a “+” button. When I click it,  a form pops up for creating a new server. 
- [ ] The above form should also have a link to join an existing server. 
- [ ] Below the “+” button, there should be an “explore” button. When I click it, a form pops up. It lists all existing public servers. I am able to select one and join in. (drop down lists to show all servers in db) 
- [ ] The above form should also have a link to create a new server. 
### Read Servers

* As a logged in user, I want to be able to view all servers at my home page.
  * So that I can go deeply into any of them to visit all channels inside that server and choose the one that I want to visit. 

**Acceptance Criteria**
- [ ] On the left sidebar of my home page, I should be able to view all servers that I belong to above the “+” button. They are ordered by time I join the server in a descending order. 
- [ ] When I click the server icon, it shows a list of channels created by the server members. 
- [ ] On the right sidebar of my home page, I can see all members inside that selected server. 

### Update Servers

* As a logged in user, I want to be able to update a server that I created. 
  * So that I can make a better server profile, which displays a clear name/scope to existing and potential server members.  

**Acceptance Criteria**
- [ ] When I select a server that I created, I am able to find a button to edit the server. 
- [ ] When I select a server that was created by other users, I cannot see a button to edit the server. 
- [ ] When I click the edit button, a pop-up form pre-populated with server info with a "Edit" and "Cancel" button
- [ ] Once I submit, if there is any invalid data, errors and instructions to correct those errors should be displayed for me. 
- [ ] If the above submission is without any error, I can see the updated info of the server. 


### Delete Servers

* As a logged in user, I want to be able to delete a server that I created. 
  * So that I can have more storage space for other active or useful servers. 

**Acceptance Criteria**
- [ ] When I select a server that I created, I am able to find a button to delete the server. 
- [ ] When I select a server that was created by other users, I cannot see a button to delete the server. 
- [ ] When I click the delete button, an alert window pops out to tell me about the side effects. The window should also have two buttons, confirm and cancel. 
- [ ] Upon clicking the “confirm” button, I deleted the server successfully. 
- [ ] Upon clicking the “cancel” button, I’m back to the original page and the server remains the same. 


## Channels 

### View Channels
* As a logged in user, I want to be able to view all channels inside a server that I am either a server creator or a normal member. 
  * So that I can choose a specific channel to visit. 

**Acceptance Criteria**
- [ ] On the left sidebar of my home page, there is a list of servers that I belong to. Upon selecting a specific server, I am able to see a list of channels inside that server on the channel section. 
- [ ] Upon clicking a specific channel, I can see a chat history inside that channel.


### Create Channels

* As a logged in user, I want to be able to create new channels inside a server that I am either a server creator or a normal member. 
  * So that I can initialize a discussion topic for existing members inside the selected server to join and discuss. 

**Acceptance Criteria**
- [ ] On the top of a channel list, there are 



### Update Channels


