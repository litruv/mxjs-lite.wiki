# Low-level API

### .api(endpoint[, method[, body[, accessToken]]])

Makes a raw request to the Matrix Client-Server API at `/_matrix/client/r0`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `endpoint` | `string` | | Path relative to `/_matrix/client/r0` |
| `method` | `string` | `"GET"` | HTTP method |
| `body` | `Object \| null` | `null` | Request body, serialized as JSON |
| `accessToken` | `string \| null` | `this.accessToken` | Bearer token override |

**Returns:** `Promise<Object>` — Parsed JSON response.

Automatically retries once if the server returns `M_LIMIT_EXCEEDED`, waiting the requested `retry_after_ms`.

```js
// Custom state event
const res = await mx.api(`/rooms/${roomId}/state/com.example.custom`, 'PUT', { key: 'value' });

// Unauthenticated request
const res = await mx.api('/publicRooms', 'GET', null, null);
```
