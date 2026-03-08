# Profile

### .getProfile([userId])

Fetches the display name and avatar URL for a user.

| Parameter | Type | Default | Description |
|---|---|---|---|
| `userId` | `string` | `this.userId` | Target user ID |

**Returns:** `Promise<{ displayName: string | null, avatarUrl: string | null } | null>`

```js
const profile = await mx.getProfile('@alice:matrix.org');
console.log(profile.displayName);
```

---

### .setDisplayName(displayName)

Sets the display name for the current user.

| Parameter | Type | Description |
|---|---|---|
| `displayName` | `string` | New display name |

**Returns:** `Promise<boolean>`

---

### .setAvatarUrl(avatarUrl)

Sets the avatar for the current user.

| Parameter | Type | Description |
|---|---|---|
| `avatarUrl` | `string` | An `mxc://` URI |

**Returns:** `Promise<boolean>`

---

### .mxcToHttp(mxcUrl)

Converts an `mxc://` URI to a full HTTP download URL on the current homeserver.

| Parameter | Type | Description |
|---|---|---|
| `mxcUrl` | `string` | An `mxc://` URI |

**Returns:** `string | null` — `null` if the input is not a valid `mxc://` URI.

```js
const url = mx.mxcToHttp('mxc://matrix.org/abc123');
```
