## Concord Database schema
https://dbdiagram.io/d/628d526cf040f104c18da26f
<img width="772" alt="Screen Shot 2022-05-27 at 9 05 04 AM" src="https://user-images.githubusercontent.com/97005157/170736871-867db83f-d9fd-45a4-85ed-59da145263be.png">

## `Users Table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(5, 40)    | unique, not null |
| email         | string(5, 255)   | unique, not null |
| hashed_password| string(5, 255)  | not null |
| avatar        | text          |     |


## `Servers Table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| user_id       | integer       | not null |
| name          | string(50)    | not null |
| logo          | text          |  |
| background    | text          |  |
| description   | text          |  |
* `user_id` references `users` table
* user refers to the server creator/owner


## `Channels Table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| server_id     | integer       | not null |
| user_id       | integer       | not null |
| name          | string(50)    | not null |
* `server_id` references `servers` table
* `user_id` references `users` table
* user refers to the channel creator/owner


## `Chats Table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| channel_id    | integer       | not null |
| user_id       | integer       | not null |
| message       | text(2000)    | not null |
| created_at    | datetime      | not null |
* `channel_id` references `channels` table
* `user_id` references `users` table
* user refers to the chat message creator/owner


## `JoinServerUser Table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| server_id     | integer       | PK, not null |
| user_id       | integer       | PK, not null |
| joined_data   | datetime      | not null |
* `server_id` references `servers` table
* `user_id` references `users` table
* user refers to the current server member


## `PrivateChannels Table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| user_id       | integer       |  |
| friend_id     | integer       |  |
* `user_id` references `users` table
* `friend_id` references `users` table
* user refers to the private channel owner 
* friend refers to the other user that joined the channel owner's private channel


## `PrivateChats Table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| pc_id         | integer       |  |
| user_id       | integer       |  |
| message       | text(2000)    | not null |
| created_at    | datetime      | not null |
* `pc_id` references `privateChannels` table
* `user_id` references `users` table
* user refers to the private chat message creator
