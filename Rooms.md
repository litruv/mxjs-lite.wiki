# Rooms

### .resolveRoomAlias(roomAlias)

Resolves a room alias to its internal room ID.

| Parameter | Type | Description |
|---|---|---|
| `roomAlias` | `string` | e.g. `#general:matrix.org` |

**Returns:** `Promise<string | null>`

```js
const roomId = await mx.resolveRoomAlias('#general:matrix.org');
```

---

### .joinRoom(roomIdOrAlias)

Joins a room by room ID or alias.

| Parameter | Type | Description |
|---|---|---|
| `roomIdOrAlias` | `string` | Room ID or alias |

**Returns:** `Promise<{ roomId: string } | null>`

---

### .createRoom(options)

Creates a new room. The `options` object is passed directly to the Matrix `POST /createRoom` endpoint.

| Parameter | Type | Description |
|---|---|---|
| `options` | `Object` | Matrix room creation options |

**Returns:** `Promise<{ roomId: string } | null>`

```js
const { roomId } = await mx.createRoom({ name: 'My Room', preset: 'public_chat' });
```

---

### .leaveRoom(roomId)

Leaves a room.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |

**Returns:** `Promise<boolean>`

---

### .inviteUser(roomId, userId)

Invites a user to a room.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |
| `userId` | `string` | User to invite |

**Returns:** `Promise<boolean>`

---

### .kickUser(roomId, userId[, reason])

Kicks a user from a room.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `roomId` | `string` | | Room ID |
| `userId` | `string` | | User to kick |
| `reason` | `string` | `""` | Optional reason |

**Returns:** `Promise<boolean>`

---

### .banUser(roomId, userId[, reason])

Bans a user from a room.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `roomId` | `string` | | Room ID |
| `userId` | `string` | | User to ban |
| `reason` | `string` | `""` | Optional reason |

**Returns:** `Promise<boolean>`

---

### .unbanUser(roomId, userId)

Unbans a previously banned user.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |
| `userId` | `string` | User to unban |

**Returns:** `Promise<boolean>`

---

### .getRoomMembers(roomId)

Returns an array of currently joined members for a room.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |

**Returns:** `Promise<Array<{ userId: string, displayName: string }> | null>`
