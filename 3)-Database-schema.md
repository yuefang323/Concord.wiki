Database schema
![Screen Shot 2022-05-24 at 4 29 33 PM](https://user-images.githubusercontent.com/97005157/170148188-51e354b1-d67e-461e-95a5-4be4b04918c1.png)

https://dbdiagram.io/d/628d526cf040f104c18da26f


table Users{
  id integer pk
  username varchar
}

table Servers {
  id integer pk
  user_id integer 
  logo text
}

table Channels {
  id integer pk
  server_id integer
  user_id integer
  name varchar
}

table Chats {
  id integer pk
  channel_id integer
  user_id integer
  message varchar
  updatedAt date
  createdAt date
}

table JoinServerslUser {
  server_id integer
  user_id integer
}

table PrivateServers { // Private server
  id integer pk
  user_id integer 
}

table PrivateChannels { // private channels
  id integer pk
  ps_id integer
  friend_id integer // user_id
}

table PrivateChats { // private chats 
  id integer pk
  pc_id integer
  user_id integerq // who ever's talking
  message varchar
  updatedAt date
  createdAt date
}


