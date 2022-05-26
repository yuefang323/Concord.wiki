Database schema
[[Database schema](https://dbdiagram.io/d/628d526cf040f104c18da26f)](https://dbdiagram.io/d/628d526cf040f104c18da26f)

![Screen Shot 2022-05-26 at 3 00 19 PM](https://user-images.githubusercontent.com/97005157/170587054-bd83a028-30a7-4fd0-8f1b-033cf901dd1b.png)


```
table Users{
  id integer pk
  username varchar(50) [not null, unique] 
  email varchar(256) [not null, unique] 
  hashedPassword varchar(256) [not null]
  avatar text
  about text
}
// friends
// servers
// channels
// private_channels
```
```
table Servers {
  id integer pk
  user_id integer [not null] // server creator
  name varchar(50) [not null]
  logo text
  background text
  description text
}
Ref: "Users"."id" < "Servers"."user_id"
```
```
table Channels {
  id integer pk
  server_id integer [not null]
  user_id integer [not null] // channel creator
  name varchar(50) [not null]
}
Ref: "Servers"."id" < "Channels"."server_id"
Ref: "Users"."id" < "Channels"."user_id"
```
```
table Chats {
  id integer pk
  channel_id integer [not null]
  user_id integer  [not null]
  message text(2000)  [not null]
  created_at datetime  [not null]
}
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