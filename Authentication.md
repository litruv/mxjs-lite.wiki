# Authentication

### .register(username, password)

Registers a new account on the homeserver using the `m.login.dummy` UIAA flow.

| Parameter | Type | Description |
|---|---|---|
| `username` | `string` | Desired username |
| `password` | `string` | Account password |

**Returns:** `Promise<{ accessToken: string, userId: string } | null>`

```js
const session = await mx.register('alice', 's3cr3t');
```

---

### .registerGuest()

Registers an anonymous guest account. No credentials required.

**Returns:** `Promise<{ accessToken: string, userId: string } | null>`

```js
const session = await mx.registerGuest();
```

---

### .login(username, password)

Authenticates with an existing account using `m.login.password`.

| Parameter | Type | Description |
|---|---|---|
| `username` | `string` | Account username |
| `password` | `string` | Account password |

**Returns:** `Promise<{ accessToken: string, userId: string } | null>`

```js
const session = await mx.login('alice', 's3cr3t');
```

---

### .logout()

Clears the local `accessToken` and `userId`. Does not call the homeserver logout endpoint.

**Returns:** `void`

---

### .deactivateAccount(password)

Permanently deactivates the current user's account via UIAA confirmation.

| Parameter | Type | Description |
|---|---|---|
| `password` | `string` | Current account password |

**Returns:** `Promise<boolean>`

---

### .changePassword(oldPassword, newPassword)

Changes the current user's password via UIAA confirmation.

| Parameter | Type | Description |
|---|---|---|
| `oldPassword` | `string` | Current password |
| `newPassword` | `string` | New password |

**Returns:** `Promise<boolean>`
