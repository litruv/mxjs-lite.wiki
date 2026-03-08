# Constructor & Properties

## Constructor

```
new MxjsClient([options])
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `options.homeserver` | `string` | `"https://matrix.org"` | Homeserver base URL |
| `options.publicReadToken` | `string \| null` | `null` | Token for unauthenticated public reads |

```js
const mx = new MxjsClient({ homeserver: 'https://matrix.org' });
```

---

## Properties

### .homeserver

**Type:** `string`

The base URL of the Matrix homeserver used for all API requests.

---

### .accessToken

**Type:** `string | null`

The access token for the currently authenticated session. Set automatically by `login`, `register`, and `registerGuest`. Cleared by `logout`.

---

### .userId

**Type:** `string | null`

The Matrix user ID (e.g. `@alice:matrix.org`) of the currently authenticated user. Set alongside `accessToken`.

---

### .publicReadToken

**Type:** `string | null`

An access token used for unauthenticated public read operations via `fetchPublicLastMessage` and `fetchPublicPresence`.
