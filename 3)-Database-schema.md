## Concord Database schema
https://dbdiagram.io/d/628d526cf040f104c18da26f
<img width="772" alt="Screen Shot 2022-05-27 at 9 05 04 AM" src="https://user-images.githubusercontent.com/97005157/170736871-867db83f-d9fd-45a4-85ed-59da145263be.png">

## `Users Table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| username      | string(50)    | unique, not null |
| email         | string(255)   | unique, not null |
| hashed_password| string(255)  | not null |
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


## `Channels Table`
| column names  | data type     | details|
| ------------- |:-------------:| -----: |
| id            | integer       | PK, not null |
| server_id     | integer       | not null |
| user_id       | integer       | not null |
| name          | string(50)    | not null |

* `server_id` references `servers` table
* `user_id` references `users` table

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

Ref: "Channels"."id" < "Chats"."channel_id"
Ref: "Users"."id" < "Chats"."user_id"
```
```
table JoinServerUser {
  server_id integer pk
  user_id integer pk
  joined_date date
}
Ref: "Servers"."id" < "JoinServerUser"."server_id"
Ref: "Users"."id" < "JoinServerUser"."user_id"
```
```

table PrivateChannels { // private channels
  id integer pk
  user_id integer
  friend_id integer // user_id
}
// Ref: "PrivateServers"."id" < "PrivateChannels"."ps_id"
Ref: "Users"."id" < "PrivateChannels"."friend_id"
```
```
table PrivateChats { // private chats 
  id integer pk
  pc_id integer 
  user_id integer // who ever's talking
  message text(2000)
  created_at date
}
Ref: "PrivateChannels"."id" < "PrivateChats"."pc_id"
Ref: "Users"."id" < "PrivateChats"."user_id"
```