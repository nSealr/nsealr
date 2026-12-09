# Client qualification

Observed 2026-11-09 on macOS, Node 24.22.0 and Playwright Chromium. These are
specific integration observations, not blanket compatibility or endorsement.

| Client source | Observed path | Evidence boundary |
| --- | --- | --- |
| [noStrudel fa560a51](https://github.com/hzrd149/nostrudel/tree/fa560a51f9702728be3bb85a1203cb9fd7adff60) | NIP-07 and NIP-46 login and creation/publication of a plain text note | Actual client UI, packaged extension or encrypted remote session; Rust host approval, synthetic camera and local relay |
| [Coracle 81581be7](https://github.com/coracle-social/coracle/tree/81581be7d1dec59e274dea2d65096ad5774c7eab) | NIP-07 and NIP-46 login and creation/publication of a plain text note | Actual client UI, packaged extension or encrypted remote session; same host boundaries |
| [Amethyst1.21.0 CLI](https://github.com/vitorpamplona/amethyst/releases/tag/v1.21.0) | NIP-46 login, reconnect and plain-note signing/publication | Unmodified macOS ARM64 release, bundled JVM, actual companion QR pixels and native signer; loopback-only OS sandbox, no Android UI claim |
| [Amethyst e3f14a9c](https://github.com/vitorpamplona/amethyst/tree/e3f14a9c8f1efa5d0a1362719f55c3e0fc7d0610) and its [Quartz 48ef376c](https://github.com/vitorpamplona/quartz/tree/48ef376cf41ed10bcb850142dd2022bda4bf6db4) | Source inspection of NIP-46 and concurrent recipient/self-copy requests | Android runtime not tested |

The Amethyst release uses source `f3e6a6de6fd52ab182971807304793f266c7b4df`
and Quartz2.13.0, distinct from the inspected HEAD above. Its CLI login/context/
post sources match that HEAD. Login and a subsequent command reuse the same
client transport identity; reconnect acknowledges that already paired peer
without creating new grants. The OS sandbox blocked the CLI's default public
outbox relays; only the local relay received the test note.

The observed browser-client notes had kind 1 and no tags. The browser decoded actual
displayed request QR pixels; the Rust owner generated response frames. A
synthetic video stream then passed those response pixels through the production
scanner. The client received the verified exact event and published it to an
intercepted local relay. No real identity, public relay post or physical camera
was used. Automatic host approval does not test human review on the device.

Source inspection found two ordinary private-message behaviors that affect
interoperability. noStrudel includes both sender and correspondent p tags in its
one-to-one rumor. Amethyst's pinned Quartz implementation can request both seals
concurrently. The device admits that bounded recipient shape; the companion
serializes at most four remote requests. Bulk history decryption, every client
tag/feature, Android UI and Firefox runtime remain separate qualification work.
The Firefox package builds; that alone does not establish browser behavior.

The companion's own private-message UI passed recipient/self composition and
selected two-stage receive against the persistent Rust owner. Both encrypted
copies were independently decrypted and their signatures/rumor IDs checked.
Clearing local messages removed the displayed plaintext. This flow uses the
same synthetic camera and local relay boundaries described above. Full-size
request chunks exposed a decoding failure at the original 384-pixel canvas;
request QR codes now render with whole pixel modules, up to five pixels per
module, and resize to the available dialog width. Multipart codes retain one
matrix size. The browser regression uses a multipart public note and checks
the rendered mobile screen pixels as well as the intrinsic canvas.

The threshold browser flow also passed complete 2-of-3 setup using three
independent native host contexts, followed by actual extension public-key
retrieval and a two-member signing request. It routed the real Rust custody
implementation's encrypted DKG/commitment/share packets and independently
verified the resulting aggregate BIP340 signature against the exact original
client event. The same flow then replaced one lost member through the real
repair protocol, compared all three updated records, and signed again with the
replacement and a survivor under the unchanged npub. Review was automatic in
the host driver and QR input came from a
synthetic camera. This does not establish three-device physical operation,
entropy quality, custody recovery on hardware or audit coverage.

## Reproduce the checked paths

Build the companion first. Build the native host runner from the repository root
with `node scripts/check_integration.mjs`; it appears at `.cache/integration/optical`.
The same command builds the three-participant threshold driver at
`.cache/integration/threshold` and runs its native ABI checks.
This runner uses the public scalar-3 test identity and automatically approves
review fields. It is test infrastructure, not a production signer application.

Clone the selected client at the exact pin above and install its frozen lockfile.
Coracle uses pnpm 10.33.0; noStrudel uses pnpm 11.2.2. Coracle's git-pinned
`nostr-signer-capacitor-plugin` at
`be4bb90a1a15c8eec0934f2f66ce9e82ecc72d51` requires its normal TypeScript/Rollup
build. An install with all scripts disabled leaves its browser entry absent;
build that exact dependency rather than replacing the client's signing API.

From this directory, with Playwright Chromium installed:

```sh
CLIENT=nostrudel CLIENT_ROOT=/path/to/nostrudel CORE_RUNNER=/path/to/optical node tests/clients.mjs
CLIENT=coracle CLIENT_ROOT=/path/to/coracle CORE_RUNNER=/path/to/optical node tests/clients.mjs
```

Set `CLIENT_MODE=nip46` to exercise the actual remote-signer login instead of
the loaded NIP-07 extension. All nonlocal HTTP requests are blocked and relay
WebSockets are intercepted. Source code and signing APIs are unchanged. The
client's Vite server and browser caches are local artifacts. Screenshots, public
test requests, returned events and errors stay in ignored `.cache/` directories.

For the companion's own private-message UI:

```sh
CORE_RUNNER=/path/to/optical node tests/messages-browser.mjs
```

This uses the runner's persistent `--session` mode so encryption receipts remain
available to subsequent seal signatures and selected decryptions. The test
independently decrypts and verifies both outgoing copies, then opens the sender's
copy through the actual two-stage UI. It does not test a public relay's retention,
recipient availability, physical optical quality or disconnected operation.

The threshold UI check uses its separate three-participant native driver:

```sh
THRESHOLD_RUNNER=/path/to/threshold node tests/threshold-browser.mjs
```

It creates the group through the displayed/scanned QR flow, then requests its
public key and an exact event signature through the actual packaged extension.
Native contexts hold the test shares; the coordinator receives only public
records, encrypted participant packets and the final signed event.
