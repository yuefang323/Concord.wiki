Database schema
[[Database schema](https://dbdiagram.io/d/628d526cf040f104c18da26f)](https://dbdiagram.io/d/628d526cf040f104c18da26f)

![Screen Shot 2022-05-24 at 5 58 14 PM](https://user-images.githubusercontent.com/97005157/170155910-12fcffba-843f-416e-83fb-f516aae5ac8f.png)


```
table Users{
  id integer pk
  username varchar // with salt
  email varchar
  hashedPassword text
  avatar text
  about text
}
```
```
table Servers {
  id integer pk
  user_id integer // server creator
  logo text
  description text
}
Ref: "Users"."id" < "Servers"."user_id"
```
```
table Channels {
  id integer pk
  server_id integer
  user_id integer // channel creator
  name varchar
}
Ref: "Servers"."id" < "Channels"."server_id"
Ref: "Users"."id" < "Channels"."user_id"
```
```
table Chats {
  id integer pk
  channel_id integer
  user_id integer
  message varchar
  updatedAt date
}
Ref: "Channels"."id" < "Chats"."channel_id"
Ref: "Users"."id" < "Chats"."user_id"
```
```
table JoinServerslUser {
  server_id integer
  user_id integer
}
Ref: "Servers"."id" < "JoinServerslUser"."server_id"
Ref: "Users"."id" < "JoinServerslUser"."user_id"
```
```
table PrivateServers { // Private server
  id integer pk
  user_id integer 
}
Ref: "Users"."id" < "PrivateServers"."user_id"
```
```
table PrivateChannels { // private channels
  id integer pk
  ps_id integer
  friend_id integer // user_id
}
Ref: "PrivateServers"."id" < "PrivateChannels"."ps_id"
Ref: "Users"."id" < "PrivateChannels"."friend_id"
```
```
table PrivateChats { // private chats 
  id integer pk
  pc_id integer
  user_id integer // who ever's talking
  message varchar
  updatedAt date
}
Ref: "PrivateChannels"."id" < "PrivateChats"."pc_id"
Ref: "Users"."id" < "PrivateChats"."user_id"
```





