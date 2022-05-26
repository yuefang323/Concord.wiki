## 1. User Functions
### 1.1) Create
* As a user, I would like to access the functionalities provided by Concord.

**Acceptance Criteria**
- [ ] At the splash page, I would like to Sign up with Concord to access the functionalities
- [ ] I can click the Login/Signup button on the top right corner, which will prompt me to sign up page
- [ ] I need to fill out my email(unique), username(unique), password
- [ ] At the bottom of sign up page, there is also a shortcut link to login page
- [ ] If the email or username is not unique, I get an error message saying it already exists


### 1.2) Login
* As a user with account, I would like to be able to log in

**Acceptance Criteria**
- [ ] At the top right corner of the splash page, there is a Login button that prompt me to login page
- [ ] I need to enter my email or username, password to login
- [ ] If my information does not match, I get an error message "Invalid user information"


### 1.3) Edit User Profile
* As a user with account, I would like to be able to edit my user profile

**Acceptance Criteria**
- [ ] After I logged in, I see my avatar a the bottom of every channel. I can click the gear icon to go to my user profile
- [ ] In my user profile, I can edit my username.
- [ ] I can also edit email, avatar, about me
- [ ] If other user are using the new username that I want to use, I will get a error message "username already exists"


### 1.4) Logout
* As a user with account, I would like to be able to log out

**Acceptance Criteria**
- [ ] The logout button is  at the bottom of nav/sidebar, looking like the last server icon
- [ ] Clicking on the logout icon will log me out and take me to login page


## 2. Servers 
### 2.1) Create Servers
* As a logged in user, I want to be able to create new servers. 

**Acceptance Criteria**
- [ ] On the left sidebar of my home page, there should be a “+” button. When I click it,  a form pops up for creating a new server. 
- [ ] The above form should also have a link to join an existing server. 
- [ ] Below the “+” button, there should be an “explore” button. When I click it, I can see a list of all existing servers in the database. I am able to select one and join in.


### 2.2) Read Servers
* As a logged in user, I want to be able to view all servers at my home page.
  
**Acceptance Criteria**
- [ ] On the left sidebar (the servers section) of my home page, I should be able to view all servers that I belong to. They are ordered by time I join the server in a descending order. 
- [ ] When I click the server icon, it shows a list of channels that were created by the server members. 
- [ ] On the right sidebar of my home page, I can see all members inside that selected server. 


### 2.3) Update Servers
* As a logged in user, I want to be able to update a server that I created. 
  
**Acceptance Criteria**
- [ ] When I select a server that I created, I am able to find a button to edit the server. 
- [ ] When I select a server that was created by other users, I cannot see a button to edit the server. 
- [ ] When I click the edit button, a pop-up form pre-populated with server info. It also has an "Edit" and a "Cancel" button
- [ ] Once I click “Edit” button, if there is any invalid data, errors and instructions to correct those errors should be displayed for me. 
- [ ] If the above submission is without any error, I can see the updated info of the server. 


### 2.4) Delete Servers
* As a logged in user, I want to be able to delete a server that I created. 

**Acceptance Criteria**
- [ ] When I select a server that I created, I am able to find a button to delete the server. 
- [ ] When I select a server that was created by other users, I cannot see a button to delete the server. 
- [ ] When I click the delete button, an alert window pops out to tell me about the side effects, like risks of losing all data. The window should also have two buttons, “Confirm” and “Cancel”. 
- [ ] Upon clicking the “Confirm” button, I delete the server successfully. 
- [ ] Upon clicking the “Cancel” button, I’m back to the previous page and the server remains the same. 


## 3. Channels 
### 3.1) Create Channels
* As a logged in user, I want to be able to create new channels inside a server that I am either a server creator or a normal member. 

**Acceptance Criteria**
- [ ] On the top of a channel list (channel section), there is a “+” button. When I click it,  a form pops up for creating a new text channel. 


### 3.2) Read Channels
* As a logged in user, I want to be able to view all channels inside a server that I am either a server creator or a normal member. 

**Acceptance Criteria**
- [ ] On the left sidebar of my home page, there is a list of servers that I belong to. Upon selecting a specific server, I am able to see a list of channels inside that server on the channel section. 
- [ ] Upon clicking a specific channel, I can see a chat history inside that channel.


### 3.3) Update Channels
* As a logged in user, I want to be able to update a channel that I created. Besides, I am able to update all channels that are inside a server I created. 

**Acceptance Criteria**
- [ ] On the channel section, if I am the server creator, I can find edit buttons on each channel to edit the corresponding channel. 
- [ ] On the channel section, if I am the channel creator, I can find an edit button on that channel to update that channel. 
- [ ] On the channel section, if I am not either the server creator or the channel creator, I cannot find any edit buttons to make any changes. 
- [ ] When I click the edit button, a pop-up form pre-populated with channel info. It also has an "Edit" and a "Cancel" button
- [ ] Once I click the “Edit” button, if there is any invalid data, errors and instructions to correct those errors should be displayed for me. 
- [ ] If the above submission is without any error, I can see the updated info of the server. 


### 3.4) Delete Channels
* As a logged in user, I want to be able to delete a channel that I created. Besides, I am able to delete all channels that are inside a server I created. 

**Acceptance Criteria**
- [ ] On the channel section, if I am the server creator, I can find delete buttons on each channel to delete the corresponding channel. 
- [ ] On the channel section, if I am the channel creator, I can find a delete button on that channel to delete that channel. 
- [ ] When I click the delete button, an alert window pops out to tell me about the side effects, like risks of losing all data. The window should also have two buttons, “Confirm” and “Cancel”. 
- [ ] Upon clicking the “Confirm” button, I delete the channel successfully. 
- [ ] Upon clicking the “Cancel” button, I’m back to the previous page and the channel remains the same. 


## 4. Chats
### 4.1) Create A Chat Message
* As a logged in user,  I want to be able to chat in any of the existing channels of the current server.

**Acceptance Criteria**
- [ ] The user should be able to type a message in a input bar.
- [ ] Pressing the enter key will send the message to the current channel that the user is in.


### 4.2) Read Chat Messages
* As a logged in user, I want to be able to view all messages in each channel from people that are currently in the server.

**Acceptance Criteria**
- [ ] The chat section appears in the middle of the page where you can see all of the other user's messages.
- [ ] A chat can contain different messages of multiple users.


### 4.3) Update Chat Messages
* As a logged in user, I want to be able to edit my messages in case of a mistake.

**Acceptance Criteria**
- [ ] An edit button will appear on each message that allows the user to edit the single message.
- [ ] When the user clicks on the edit button,  an input containing the existing message will appear.  The existing message can be edited to the users liking.


### 4.4) Delete Chat Messages
* As a logged in user, I want to be able to delete my messages.

**Acceptance Criteria**
- [ ] A delete button will appear on each message that allows the user to delete the desired message.
- [ ] When the user clicks on the delete button, it will remove the single message the user wrote.


## 5. Direct Messages
### 5.1) Create Private Messages
* As a logged in user, I want to be able to create a direct message to a single person in the current server.

**Acceptance Criteria**
- [ ] The user should be able to type a message in a input bar.
- [ ] Pressing the enter key will send the direct message to the current private channel.


### 5.2) Read Private Messages
* As a logged in user, I want to be able to read all of my direct messages with the other users.

**Acceptance Criteria**
- [ ] The chat section appears in the middle of the page.
- [ ] Depending on the selected private channel, the messages displayed will only be between those two users.

### 5.3) Update Private Messages
* As a logged in user, I want to be able to edit my direct messages.

**Acceptance Criteria**
- [ ] An edit button will appear on each direct message that allows the user to edit the single message.
- [ ] When the user clicks on the edit button,  an input containing the existing message will appear.  The existing direct message can be edited to the users liking.

### 5.4) Delete Private Messages
* As a logged in user, I want to be able to delete my direct messages.

**Acceptance Criteria**
- [ ] A delete button will appear on each direct message that allows the user to delete the desired message.
- [ ] When the user clicks on the delete button, it will remove the desired message the user wrote.
