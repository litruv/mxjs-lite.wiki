# Event Helpers

Utility methods for inspecting and parsing raw Matrix events.

---

### .isMention(event, userId)

Returns `true` if the event's body or formatted body contains a reference to `userId` and was not sent by `userId`.

| Parameter | Type | Description |
|---|---|---|
| `event` | `Object` | A Matrix room event |
| `userId` | `string` | User ID to check for |

**Returns:** `boolean`

---

### .getEventRelation(event)

Returns the `m.relates_to` object from an event's content, or `null`.

| Parameter | Type | Description |
|---|---|---|
| `event` | `Object` | A Matrix room event |

**Returns:** `Object | null`

---

### .isEditEvent(event)

Returns `true` if the event is a message edit (`m.replace` relation).

| Parameter | Type | Description |
|---|---|---|
| `event` | `Object` | A Matrix room event |

**Returns:** `boolean`

---

### .isReactionEvent(event)

Returns `true` if the event is a reaction annotation (`m.annotation`).

| Parameter | Type | Description |
|---|---|---|
| `event` | `Object` | A Matrix room event |

**Returns:** `boolean`

---

### .getEditedBody(event)

Extracts the text body from an edit event's `m.new_content`, falling back to the regular `body`.

| Parameter | Type | Description |
|---|---|---|
| `event` | `Object` | A Matrix room event |

**Returns:** `string | null`

---

### .getPrevContent(event)

Returns `unsigned.prev_content` from a state event, or `null`.

| Parameter | Type | Description |
|---|---|---|
| `event` | `Object` | A Matrix room event |

**Returns:** `Object | null`

---

### .getMembershipChange(event)

Interprets an `m.room.member` event and returns a structured summary of the change.

| Parameter | Type | Description |
|---|---|---|
| `event` | `Object` | A Matrix `m.room.member` event |

**Returns:**
```
{
  type:            "join" | "rename" | "leave" | "kick" | "ban" | "unknown",
  userId:          string,
  displayName:     string | null,
  prevDisplayName: string | null,
  kicker:          string | null
} | null
```

Returns `null` for non-member events or no meaningful change.

---

### .isImageMessage(event)

Returns `true` if the event is a message of type `m.image`.

| Parameter | Type | Description |
|---|---|---|
| `event` | `Object` | A Matrix room event |

**Returns:** `boolean`

---

### .hasFormattedBody(event)

Returns `true` if the event has an `org.matrix.custom.html` formatted body.

| Parameter | Type | Description |
|---|---|---|
| `event` | `Object` | A Matrix room event |

**Returns:** `boolean`

---

### .extractLocalpart(userId)

Extracts the localpart from a Matrix user ID (the segment before the `:`).

| Parameter | Type | Description |
|---|---|---|
| `userId` | `string` | e.g. `@alice:matrix.org` |

**Returns:** `string` — The localpart (e.g. `alice`), or `"?"` on failure.
