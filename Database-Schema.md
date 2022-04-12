
https://dbdiagram.io/d/62559e6e2514c9790319a6de
```


Table Users {
  id integer [primary key]
  email email [not null, unique]
  hashedPassword string [not null]
  userName string [unique, not null]
  createdAt timestamp
  updatedAt timestamp
}
Table Servers{
  id integer [primary key]
  serverImage string
  serverName string [not null]
  userId integer
}
Table TextChannels{
  id integer [primary key]
  serverId integer
}
Table VoicerChannels{
  id integer [primary key]
  serverId integer
}
Table Admins{
  id integer [primary key]
  userId integer
  serverId integer
}
Table Moderators{
  id integer [primary key]
  userId integer
  serverId integer
}

Table Members{
  id integer [primary key]
  userId integer
  serverId integer
}
Table UserFriends{
  friendSrc integer
  friendTarget integer
}
```