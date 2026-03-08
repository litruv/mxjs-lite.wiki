# Event System

### .on(event, fn)

Registers a listener for a named event.

| Parameter | Type | Description |
|---|---|---|
| `event` | `string` | Event name |
| `fn` | `function` | Callback |

**Returns:** `this`

```js
mx.on('mention', (event) => alert(`Mentioned in ${event.room_id}`));
```

---

### .off(event[, fn])

Removes a listener, or all listeners for an event if `fn` is omitted.

| Parameter | Type | Description |
|---|---|---|
| `event` | `string` | Event name |
| `fn` | `function` *(optional)* | Specific listener to remove |

**Returns:** `this`

---

### .emit(event, ...args)

Emits a named event, invoking all registered listeners.

| Parameter | Type | Description |
|---|---|---|
| `event` | `string` | Event name |
| `...args` | `any` | Arguments forwarded to each listener |

**Returns:** `void`
