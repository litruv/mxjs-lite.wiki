# Public API

Unauthenticated methods that use `publicReadToken` for read-only access.

Set `publicReadToken` in the constructor:

```js
const mx = new MxjsClient({
    homeserver: 'https://matrix.org',
    publicReadToken: 'your_token_here'
});
```

---

### .fetchPublicLastMessage(roomAlias)

Fetches the most recent text message from a public room without authentication.

| Parameter | Type | Description |
|---|---|---|
| `roomAlias` | `string` | e.g. `#general:matrix.org` |

**Returns:** `Promise<{ sender: string, body: string, timestamp: number } | null>`

```js
const msg = await mx.fetchPublicLastMessage('#general:matrix.org');
console.log(`${msg.sender}: ${msg.body}`);
```

---

### .fetchPublicPresence(userId)

Fetches the presence status for a user without authentication.

| Parameter | Type | Description |
|---|---|---|
| `userId` | `string` | e.g. `@alice:matrix.org` |

**Returns:** `Promise<{ presence: string, lastActive: number } | null>`
