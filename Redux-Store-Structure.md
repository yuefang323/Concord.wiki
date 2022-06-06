1. seed database - Lincoln
2. Redux store, normalization - Frances
3. backend to process routing - Fang
sidebar that loads everything

https://redux.js.org/usage/structuring-reducers/normalizing-state-shape



# What do we need to load
## user - id, username, avatar, email
```js
user: {}
```

## user - all servers
```js
servers: {byId: { users:[] }, allIds:{[]}}
```

## user - all channels under joined server
```js
channels: {byId: { chats: [] }, allIds:{[]}}
```

## user - all chats under joined server
```js
chats: {byId: {}, allIds:{[]}}
```

## user - all private channels
```js
prv_channels: {byId: { prv_chats: [] }, allIds:{[]}}
```

## user - all private chats
```js
prv_chats: {byId:{}, allIds:{[]}}
```

## all servers joined 
```js
joined_servers: { byId: {}, allIds:{}}
```

## all users - so user can setup private channel
```js
users: { byId: {}, allIds: {}}
```