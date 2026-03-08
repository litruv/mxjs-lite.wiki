# HTML Utilities

### .buildMentionHtml(text, getDisplayName)

Scans plain text for `@user:server` patterns and wraps each match in an anchor link pointing to `matrix.to`.

| Parameter | Type | Description |
|---|---|---|
| `text` | `string` | Plain text potentially containing Matrix user IDs |
| `getDisplayName` | `function(userId): string` | Callback to resolve a user ID to a display name |

**Returns:** `string | null` — HTML string with mentions linked, or `null` if no mentions were found.

```js
const html = mx.buildMentionHtml('cc @alice:matrix.org', (id) => members[id] ?? id);
```

---

### .sanitizeHtml(html)

Sanitizes an HTML string against a safe allowlist of tags. Matrix mention links (`<a href="https://matrix.to/#/@...">`) are converted to `<span class="mention">` elements.

**Allowed tags:** `a`, `b`, `strong`, `i`, `em`, `code`, `del`, `s`, `u`, `span`, `br`

| Parameter | Type | Description |
|---|---|---|
| `html` | `string` | Raw HTML to sanitize |

**Returns:** `string`

> Requires `DOMParser` (browser environment). In Node, returns the input unchanged.
