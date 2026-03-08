# Room State

### .sendStateEvent(roomId, type, content[, stateKey])

Sends a raw state event to a room.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `roomId` | `string` | | Room ID |
| `type` | `string` | | Matrix event type |
| `content` | `Object` | | Event content |
| `stateKey` | `string` | `""` | Optional state key |

**Returns:** `Promise<{ eventId: string } | null>`

---

### .setRoomName(roomId, name)

Sets the name of a room (`m.room.name`).

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |
| `name` | `string` | New room name |

**Returns:** `Promise<{ eventId: string } | null>`

---

### .setRoomTopic(roomId, topic)

Sets the topic of a room (`m.room.topic`).

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |
| `topic` | `string` | New room topic |

**Returns:** `Promise<{ eventId: string } | null>`

---

### .setRoomAvatar(roomId, url)

Sets the avatar of a room (`m.room.avatar`).

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |
| `url` | `string` | An `mxc://` URI |

**Returns:** `Promise<{ eventId: string } | null>`

---

### .getRoomState(roomId, type[, stateKey])

Fetches the content of a specific state event.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `roomId` | `string` | | Room ID |
| `type` | `string` | | Matrix state event type |
| `stateKey` | `string` | `""` | Optional state key |

**Returns:** `Promise<Object | null>`

---

### .getRoomName(roomId)

Gets the current name of a room.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |

**Returns:** `Promise<string | null>`

---

### .getRoomTopic(roomId)

Gets the current topic of a room.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |

**Returns:** `Promise<string | null>`

---

### .getRoomAllState(roomId)

Fetches a snapshot of common room state in a single call.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |

**Returns:**
```
Promise<{
  name:           string | null,
  topic:          string | null,
  avatarUrl:      string | null,
  canonicalAlias: string | null,
  powerLevels:    Object | null,
  members: Array<{
    userId:      string,
    displayName: string | null,
    membership:  string
  }>
} | null>
```
