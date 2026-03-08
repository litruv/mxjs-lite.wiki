# Messages

### .sendMessage(roomId, message[, formattedBody])

Sends a plain text message. Optionally includes an HTML-formatted body.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `roomId` | `string` | | Room ID |
| `message` | `string` | | Plain text body |
| `formattedBody` | `string \| null` | `null` | HTML body (`org.matrix.custom.html`) |

**Returns:** `Promise<{ eventId: string } | null>`

```js
await mx.sendMessage(roomId, 'Hello!');
await mx.sendMessage(roomId, 'Hello!', '<b>Hello!</b>');
```

---

### .sendImage(roomId, url[, body[, info]])

Sends an image message.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `roomId` | `string` | | Room ID |
| `url` | `string` | | An `mxc://` URI |
| `body` | `string` | `"Image"` | Alt text / fallback label |
| `info` | `Object` | `{}` | Image metadata (e.g. `w`, `h`, `mimetype`) |

**Returns:** `Promise<{ eventId: string } | null>`

---

### .editMessage(roomId, eventId, newMessage)

Edits a previously sent message using the `m.replace` relation.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |
| `eventId` | `string` | Event ID of the original message |
| `newMessage` | `string` | Replacement text body |

**Returns:** `Promise<{ eventId: string } | null>`

---

### .redactEvent(roomId, eventId[, reason])

Redacts (deletes) a room event.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `roomId` | `string` | | Room ID |
| `eventId` | `string` | | Event to redact |
| `reason` | `string` | `""` | Optional reason |

**Returns:** `Promise<{ eventId: string } | null>`

---

### .reactToMessage(roomId, eventId, reaction)

Sends a reaction annotation (`m.annotation`) to an event.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |
| `eventId` | `string` | Event to react to |
| `reaction` | `string` | Reaction key, typically an emoji |

**Returns:** `Promise<{ eventId: string } | null>`

---

### .removeReaction(roomId, reactionEventId)

Removes a reaction by redacting its event.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |
| `reactionEventId` | `string` | Event ID of the reaction |

**Returns:** `Promise<boolean>`

---

### .getMessages(roomId[, options])

Fetches a page of events from a room's timeline.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `roomId` | `string` | | Room ID |
| `options.from` | `string \| null` | `null` | Pagination token |
| `options.limit` | `number` | `50` | Maximum events to return |
| `options.dir` | `string` | `"b"` | Direction: `"b"` (backwards) or `"f"` (forwards) |

**Returns:** `Promise<{ messages: Object[], start: string, end: string } | null>`

```js
const page = await mx.getMessages(roomId, { limit: 30 });
for (const event of page.messages) { /* ... */ }

// Next page
const nextPage = await mx.getMessages(roomId, { from: page.end });
```

---

### .sendTyping(roomId, typing[, timeout])

Sends a typing notification to a room.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `roomId` | `string` | | Room ID |
| `typing` | `boolean` | | `true` to start, `false` to stop |
| `timeout` | `number` | `30000` | Active duration in ms |

**Returns:** `Promise<boolean>`

---

### .sendReadReceipt(roomId, eventId)

Marks an event as read by sending an `m.read` receipt.

| Parameter | Type | Description |
|---|---|---|
| `roomId` | `string` | Room ID |
| `eventId` | `string` | Event ID to mark as read |

**Returns:** `Promise<boolean>`
