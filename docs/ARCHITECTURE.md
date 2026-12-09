# Architecture

Capped by `tools/profile`. Lock: `plan`. Only what must be decided before the
first release that users flash, and what code cannot state yet. A section is
deleted when code or a test states it.

## What freezes

What is costly to reverse once a device is flashed. Each line has its row in
`DECISIONS.md`; the tracer of v0.1 can still change the chunk size.

| What | Frozen from | Why it is costly |
|---|---|---|
| The QR frame format, lock `frame` | v0.1 release | A flashed device and the hosted companion must read each other's frames |
| The request and response messages | v0.1 release | The same |
| The key derivation path | v0.1 release | The same words must give the same npub on every later release |

## Data model

- Frame: `ns:ID:INDEX:COUNT:CHUNK`. ID is the SHA-256 of the whole message in hex; CHUNK is base64url.
  Code: `core/nsealr-core/src/qr.rs`, `companion/src/frames.ts`. Frames come in
  any order and may repeat. The SHA-256 is an integrity check, not an
  authentication.
- Message: NIP-46-shaped JSON. Request `{id, method, params}`; response
  `{id, result}` or `{id, error}`. Methods: `get_public_key`, `sign_event`,
  `nip44_encrypt`, `nip44_decrypt`. The companion turns them into NIP-07 and
  NIP-46 (kind 24133) and checks the event ID, the signature and the exact
  event before it answers a client.
- Key: BIP39 words or an nsec. Words derive the key on the NIP-06 path
  `m/44'/1237'/ACCOUNT'/0/0` (`core/nsealr-core/src/recovery.rs`), account 0
  by default. The key lives in RAM only and is cleared on lock, idle timeout
  and power-off.
- Review: one field list per event. A field is critical (it must be seen
  before approval) or prose (it may be skipped). Rule: `core/nsealr-core/src/owner.rs`.

## Size budget

From `core/nsealr-core/src/lib.rs` and `qr.rs`:

| Limit | Value |
|---|---|
| Message | 32,768 bytes |
| Chunk per frame | 384 bytes |
| Frames per message | 86 |
| Frame, characters | 586 (590 in `frames.ts`: a `later` issue) |
| Event content | 8,192 bytes |
| Tags per event | 256, at most 8 fields each |

The board has 16 MB of flash and needs PSRAM (`firmware/p4/sdkconfig.defaults`).
A camera frame is 800x800 RGB565, 1,280,000 bytes.

## Reserved

- A frame prefix other than `ns:` is a new frame version. Nothing is built for it.
- BC-UR frames, when a second implementer of the QR format appears.
