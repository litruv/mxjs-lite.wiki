# mxjs-lite

Lightweight Matrix protocol client. Pure ES module, no dependencies.

## Installation

```
npm install mxjs-lite
```

Or use directly from the source:

```js
import MxjsClient from './mxjs-lite.js';
```

## Quick Start

```js
import MxjsClient from 'mxjs-lite';

const mx = new MxjsClient({ homeserver: 'https://matrix.org' });
await mx.login('alice', 's3cr3t');
const roomId = await mx.resolveRoomAlias('#general:matrix.org');
await mx.joinRoom(roomId);
await mx.sendMessage(roomId, 'Hello, world!');
```

## Sync Loop

```js
let since = null;
while (true) {
    const data = await mx.sync(since, 30000);
    mx.processSyncData(data);
    since = data?.next_batch ?? since;
}
```

---

## Pages

| Page | Description |
|---|---|
| [Constructor & Properties](Constructor-and-Properties) | Options, instance properties |
| [Authentication](Authentication) | login, register, logout |
| [Profile](Profile) | Display name, avatar |
| [Rooms](Rooms) | Join, create, leave, moderation |
| [Messages](Messages) | Send, edit, react, paginate |
| [Room State](Room-State) | Name, topic, avatar, state events |
| [Media & Sync](Media-and-Sync) | Upload, sync loop |
| [Event System](Event-System) | on / off / emit |
| [Events](Events) | Event payloads emitted by the client |
| [Event Helpers](Event-Helpers) | Inspect and parse raw Matrix events |
| [HTML Utilities](HTML-Utilities) | Mentions, sanitization |
| [Public API](Public-API) | Unauthenticated read access |
| [Low-level API](Low-level-API) | Raw Matrix HTTP requests |
