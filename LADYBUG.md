# Ladybug Baileys

`@ladybug/baileys` is the Ladybug fork of [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys) v7.3.1. It is additive and backward compatible: every existing export, the default `makeWASocket` export and the existing socket API are unchanged. The Ladybug improvement layer is re-exported from the package root and from `@ladybug/baileys/lib/Ladybug`.

## What the fork adds

| Module | Exports | What it does |
|---|---|---|
| `Ladybug/safe-send` | `sanitizePayload`, `createSafeSender`, `installSafeSend`, `isBlockedJid` | Cleans outgoing payloads (private `_` flags, orphan captions/footers, ad cards, `messageContextInfo`/`deviceSentMessage`) and serialises sends through a per-chat FIFO queue with jittered gaps, per-chat/global per-minute sliding-window caps, duplicate suppression and system-jid blocking. |
| `Ladybug/lid` | `resolveSender`, `unwrapMessage`, `extractText` | Resolves the sender to `{ jid, pn, lid, isLid }` using group/DM alt fields, the LID mapping store and `sock.user`, never throwing. Unwraps ephemeral/view-once/edited/device-sent and similar envelopes and extracts text from text, media captions, buttons, lists, templates and interactive messages. |
| `Ladybug/logger` | `createLadybugLogger` | Pino logger compatible with Baileys `ILogger`: silent by default, redacts Signal/session secrets, filters noisy session/ratchet lines, keeps `debug`/`trace` disabled, works without `pino-pretty` or transports, and supports `child()`. |
| `Ladybug/connection` | `createLadybugConnection` | Single-socket reconnect manager: disposes the previous socket before creating a new one, classifies 401/403/440/515/409/428 closes, applies capped exponential backoff with up to 250 ms jitter, and reconnects an idle open socket via an inactivity watchdog. |
| `Ladybug/index` | `makeLadybugSocket` + everything above | Creates a normal Baileys socket with safe sending installed and `sock.ladybug` attached. |

### Safe sending

- Defaults: `minGapMs: 1200`, `maxGapMs: 2000`, `chatPerMinute: 20`, `globalPerMinute: 60`, `duplicateWindowMs: 60000`, `allowCard: false`.
- Never sends to jids containing `@broadcast`, `status.broadcast` or `@newsletter` (counted as `blocked`).
- Per-chat FIFO order with a random gap between sends to the same chat; per-chat and global sliding-window caps delay/queue sends instead of dropping them.
- Identical payloads to the same chat inside `duplicateWindowMs` are suppressed (`deduped`).
- `stats()` returns `{ sent, blocked, deduped, failed, queued, pending }`.

### Safe-send environment variables

Environment variables are read when the sender is created and take precedence over the matching option:

| Variable | Default | Meaning |
|---|---|---|
| `SAFE_SEND_MIN_GAP_MS` | `1200` | Minimum gap between sends to the same chat (ms) |
| `SAFE_SEND_MAX_GAP_MS` | `2000` | Maximum gap between sends to the same chat (ms) |
| `SAFE_SEND_CHAT_MAX_PER_MIN` | `20` | Per-chat sliding-window cap (sends per 60 s) |
| `SAFE_SEND_GLOBAL_MAX_PER_MIN` | `60` | Global sliding-window cap (sends per 60 s) |
| `SAFE_SEND_DUP_WINDOW_MS` | `60000` | Duplicate-suppression window for identical payloads to the same chat (ms) |

## Usage

### Drop-in socket with Ladybug helpers

```ts
import makeWASocket, { makeLadybugSocket, useMultiFileAuthState } from '@ladybug/baileys'

// default export is still makeWASocket; makeLadybugSocket is the Ladybug variant

const { state, saveCreds } = await useMultiFileAuthState('auth')
const sock = makeLadybugSocket(
  { auth: state, logger: undefined },
  { safeSend: { chatPerMinute: 20, globalPerMinute: 60 } }
)

sock.ev.on('creds.update', saveCreds)
await sock.sendMessage('5511999999999@s.whatsapp.net', { text: 'hello from Ladybug' })

const sender = await sock.ladybug.resolveSender(msg)
const { type, text } = sock.ladybug.unwrapMessage(msg)
console.log(sender, type, text, sock.ladybug.stats())
```

### Safe sender on an existing socket

```ts
import { createSafeSender, installSafeSend, sanitizePayload } from '@ladybug/baileys'

// Wrap sock.sendMessage (also sets sock.safeSend and sock.safeSendStats)
const safe = installSafeSend(sock, { minGapMs: 1200, maxGapMs: 2000 })

// Or create a standalone sender around any sendMessage function
const sender = createSafeSender(sock, { allowCard: false })
const sent = await sender.send(jid, { text: 'hi', __noSplit: true, caption: 'orphan' })
console.log(sender.stats())

const clean = sanitizePayload({ text: 'hi', __noSplit: true, caption: 'orphan' })
// => { text: 'hi' }
```

### LID sender resolution and message unwrapping

```ts
import { resolveSender, unwrapMessage, extractText } from '@ladybug/baileys'

sock.ev.on('messages.upsert', async ({ messages }) => {
  for (const msg of messages) {
    const { jid, pn, lid, isLid } = await resolveSender(sock, msg)
    const { type, text, message } = unwrapMessage(msg)
    const caption = extractText(msg)
    console.log({ jid, pn, lid, isLid, type, text, caption })
  }
})
```

### Quiet redacting logger

```ts
import { createLadybugLogger } from '@ladybug/baileys'

const logger = createLadybugLogger({ level: 'info' }) // default level: 'silent'
const sock = makeWASocket({ auth: state, logger })
const child = logger.child({ module: 'bot' })
child.info('visible line')
child.info('closing session') // filtered noise
```

### Single-socket connection manager

```ts
import { createLadybugConnection } from '@ladybug/baileys'

const conn = createLadybugConnection({
  // createSocket is optional; defaults to makeWASocket with socketConfig
  socketConfig: { auth: state },
  baseBackoffMs: 1000,
  maxBackoffMs: 60000,
  inactivityTimeoutMs: 30 * 60 * 1000, // 0 disables the watchdog
  onOpen: sock => console.log('open'),
  onClose: ({ statusCode, reason, willReconnect, attempt }) =>
    console.log({ statusCode, reason, willReconnect, attempt }),
  onReconnect: ({ attempt, delayMs, reason }) => console.log({ attempt, delayMs, reason })
})

await conn.start()
conn.state() // 'idle' | 'connecting' | 'open' | 'reconnecting' | 'logged_out' | 'stopped'
conn.socket() // current socket or null
conn.touch() // reset the inactivity watchdog
await conn.restart()
await conn.stop()
```

Close handling: `401` stops in `logged_out`; `403` and `440 connectionReplaced` stop permanently; `515 restartRequired` reconnects immediately; `409 conflict`, `428`, other `440`s and generic closes reconnect with exponential backoff (`baseBackoffMs` doubling up to `maxBackoffMs`, plus up to 250 ms jitter). All timers are unref'd and cleared on `stop()`.

## Install and migration

From GitHub (branch `ladybug`):

```bash
npm i github:xofcntando/Ladybug-baileys#ladybug
```

Or install the scoped package and keep existing `@whiskeysockets/baileys` imports working with an npm alias:

```json
{
  "dependencies": {
    "@whiskeysockets/baileys": "npm:@ladybug/baileys@7.3.1-ladybug.1"
  }
}
```

```bash
npm install
```

Existing imports keep working unchanged:

```ts
import makeWASocket, { useMultiFileAuthState, DisconnectReason } from '@whiskeysockets/baileys'
```

The Ladybug helpers are additive, so migrating an existing bot only requires switching the import (or alias) and opting in to `makeLadybugSocket` / `installSafeSend` / `createLadybugConnection`. The bot's ad-hoc `utils/safeSend.js`, suppressed pino logger, single-socket reconnect manager, LID sender resolution and message unwrapping logic can be replaced with the tested helpers above.

## Build and tests

```bash
pnpm install --frozen-lockfile
pnpm build
pnpm --filter @ladybug/baileys test
```

Ladybug tests live in `packages/baileys/src/__tests__/ladybug/` and cover payload sanitisation, safe-send blocking/dedupe/FIFO/caps/env overrides, LID resolution, message unwrapping/extractText, the logger and the connection manager.

## Repository status

The fork is built and delivered locally (source zip + patch). Pushing to `https://github.com/xofcntando/Ladybug-baileys` is pending a connected GitHub account; the target repository exists but is empty.
