# Events

Events emitted by `processSyncData` and lifecycle methods. Use `.on(eventName, fn)` to listen.

---

### connect

Emitted after a successful `login`, `register`, or `registerGuest` call.

| Property | Type | Description |
|---|---|---|
| `accessToken` | `string` | The session access token |
| `userId` | `string` | The authenticated user's ID |

```js
mx.on('connect', ({ userId }) => {
    console.log(`Signed in as ${userId}`);
});
```

---

### disconnect

Emitted after `logout` is called. No payload.

```js
mx.on('disconnect', () => {
    console.log('Signed out');
});
```

---

### invite

Emitted by `processSyncData` when the client receives a room invitation.

| Property | Type | Description |
|---|---|---|
| `roomId` | `string` | ID of the room the invite is for |

```js
mx.on('invite', ({ roomId }) => {
    console.log(`Invited to ${roomId}`);
});
```

---

### memberUpdate

Emitted by `processSyncData` for each `m.room.member` event in the timeline.

| Property | Type | Description |
|---|---|---|
| `roomId` | `string` | ID of the room |
| `change` | `Object` | Parsed membership change (see [getMembershipChange](Event-Helpers#getmembershipchangeevent)) |
| `event` | `Object` | The raw Matrix event |

```js
mx.on('memberUpdate', ({ roomId, change }) => {
    console.log(`[${roomId}] ${change.userId} — ${change.type}`);
});
```

---

### mention

Emitted when an incoming message contains a reference to the current user's ID. Not emitted automatically — emit it manually inside your `message` handler using `isMention`.

| Property | Type | Description |
|---|---|---|
| `roomId` | `string` | ID of the room the mention occurred in |
| `event` | `Object` | The raw Matrix room event |
| `room` | `Object` | The room object from your local state |

```js
mx.on('message', ({ roomId, event }) => {
    if (mx.isMention(event, mx.userId)) {
        mx.emit('mention', { roomId, event, room: myRooms.get(roomId) });
    }
});

mx.on('mention', ({ roomId, event }) => {
    console.log(`Mentioned in ${roomId} by ${event.sender}`);
});
```

---

### message

Emitted by `processSyncData` for each new (non-edit) `m.room.message` event.

| Property | Type | Description |
|---|---|---|
| `roomId` | `string` | ID of the room |
| `event` | `Object` | The raw Matrix message event |

```js
mx.on('message', ({ roomId, event }) => {
    console.log(`[${roomId}] ${event.sender}: ${event.content.body}`);
});
```

---

### roomJoin

Emitted by `processSyncData` the first time a room appears in a sync response.

| Property | Type | Description |
|---|---|---|
| `roomId` | `string` | ID of the newly joined room |

```js
mx.on('roomJoin', ({ roomId }) => {
    console.log(`Joined room ${roomId}`);
});
```

---

### roomLeave

Emitted by `processSyncData` when the client has left or been removed from a room.

| Property | Type | Description |
|---|---|---|
| `roomId` | `string` | ID of the room that was left |

```js
mx.on('roomLeave', ({ roomId }) => {
    console.log(`Left room ${roomId}`);
});
```

---

### typing

Emitted by `processSyncData` whenever the set of typing users in a room changes.

| Property | Type | Description |
|---|---|---|
| `roomId` | `string` | ID of the room |
| `userIds` | `string[]` | Current list of typing user IDs |

```js
mx.on('typing', ({ roomId, userIds }) => {
    console.log(`${userIds.join(', ')} is typing in ${roomId}`);
});
```
