# Media & Sync

### .uploadMedia(data, contentType[, filename])

Uploads binary data to the homeserver's media repository. Tries the `v3` endpoint, falls back to `r0`.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `data` | `Blob \| ArrayBuffer \| FormData` | | Media data |
| `contentType` | `string` | | MIME type, e.g. `"image/png"` |
| `filename` | `string` | `""` | Optional filename hint |

**Returns:** `Promise<{ contentUri: string } | null>` — `contentUri` is an `mxc://` URI.

```js
const { contentUri } = await mx.uploadMedia(blob, 'image/jpeg', 'photo.jpg');
await mx.sendImage(roomId, contentUri);
```

---

### .sync([since[, timeout]])

Performs a single `/sync` poll to retrieve new events.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `since` | `string \| null` | `null` | Sync token from a previous response |
| `timeout` | `number` | `0` | Long-poll timeout in ms |

**Returns:** `Promise<Object | null>` — Raw Matrix sync response.

```js
let since = null;
while (true) {
    const data = await mx.sync(since, 30000);
    mx.processSyncData(data);
    since = data?.next_batch ?? since;
}
```

---

### .processSyncData(data)

Processes a raw sync response and emits structured events for all new activity. Call this after each `.sync()` poll.

Emits: `roomJoin`, `roomLeave`, `invite`, `message`, `memberUpdate`, `typing`

| Parameter | Type | Description |
|---|---|---|
| `data` | `Object` | Sync response returned by `.sync()` |

**Returns:** `void`

```js
let since = null;
while (true) {
    const data = await mx.sync(since, 30000);
    mx.processSyncData(data);
    since = data?.next_batch ?? since;
}
```
