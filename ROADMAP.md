# Roadmap

Capped by `tools/profile`. The whole product is here, as an ordered train of releases:
every goal has a place, and nothing is cut for being large. Only the wave has
issues. Work items are GitHub issues, not lines in this file.

## Product

nSealr is the SeedSigner for Nostr on the ESP32-P4: an open-source signer on
one off-the-shelf board (Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5) that is
offline, stores no key (the key is loaded each session) and exchanges data
only by QR code; the firmware holds the radio chip in reset. A Nostr user
flashes the firmware and connects clients through the web companion, which
works as a NIP-46 bunker and a NIP-07 extension.

Not in the product: a custom board, a secure element, a smartcard, Raspberry Pi
or ESP32-S3 targets, an SDK, a USB, BLE or Wi-Fi transport, Bitcoin.

Until the row "v0.4 real keys" is released, every release is for test keys only.

## Release train

In order. One row per release: what a user can do after it that he cannot do
before it. The first word of a row is the title of its milestone; `tools/next`
reads the order of the milestones here. A new goal gets a row here, or a
`later` issue. A row moves with a row in `DECISIONS.md`; it is never dropped
silently.

| Release | A user can | Artefact |
|---|---|---|
| v0.1 signer on the owner's board | Flash the image without ESP-IDF; make or load a key (new words from the hardware RNG, BIP39 words, nsec) with a word backup; see the npub; scan a request, review the whole event (an event the device cannot name gets a generic review with a warning), approve or reject, return the response by QR; lock. Sign from real clients through the companion as a NIP-46 bunker. The tracer bullet comes first: one note signed on the real board | `nsealr-p4.bin` of the green push run of a `main` commit; GitHub pre-release `v0.1.0` with the image and the checksums |
| v0.2 first outside user | Flash from the browser (WebSerial, no terminal); install the NIP-07 extension from the Chrome and Firefox stores; sign the kinds that real clients send most, each with its own review screen; sign a follow list of more than 256 entries. One Nostr user who is not the owner does a whole session with a test key | Web flasher page on nsealr.com, store listings, `v0.2.0` |
| v0.3 SeedSigner backups | Make words with dice, back up and load a key by SeedQR, use a BIP39 passphrase and NIP-06 accounts: each flow checked on the board | `v0.3.0` |
| v0.4 real keys | Use nSealr with a key that matters: the USB power block is back or replaced; new words mix the hardware RNG with camera-photo or dice entropy, and the RNG was measured on the board; the radio chip stays in reset across restarts; a user can check the release binary against the source; one person outside the project reviewed the key, review and signing code; the frame and request parsers ran in a nightly fuzz job | `v0.4.0`, the first release not marked "test keys only" |
| v0.5 private messages | Send and read NIP-17 private messages, with the device review of each plaintext (code on the branch `parked/full-scope`) | `v0.5.0` |
| v0.6 more boards | Use the Waveshare 4.3 inch board, and a board with no radio chip | One image per board |
| v0.7 shared custody | Hold one key as 2-of-3 FROST shares on three boards, sign with two, repair a lost share, back up a share on an SD card (code on `parked/full-scope`) | `v0.7.0` |

## Exit criteria of v0.1, due 2026-12-23

The owner runs them on the real board. Criterion 1 is the tracer bullet, due
2026-12-19; the others run on the binary of the draft release.

1. Tracer: with `uvx esptool` only (ESP-IDF is not installed), the owner
   flashes `nsealr-p4.bin` of a `main` commit, loads a test nsec on the device
   and signs one kind 1 note written in noStrudel or Coracle through
   nsealr.com/connect. The note is on a public relay.
2. Flash and new words: with `docs/FLASHING.md` only, the owner flashes the
   image of the draft release; `shasum -a 256 -c SHA256SUMS` passes. He makes
   a new key with "Use the hardware RNG", writes its words on paper, and signs
   and publishes a note through the companion.
3. Unknown kind (`brew install nak`): `nak event -k 30023 -d test -c 'hello' --sec "$BUNKER" "$RELAY"` (the bunker link of the companion and the relay of the tracer)
   shows the warning, the whole content and every tag on the device; "Skip
   text" is not offered; the signed event has the ID that `nak` computed.
4. Reject and second session: a rejected request gives an error in the client.
   The owner powers the device off and on, enters the words from the paper
   backup, sees the same npub and signs a second note from the same client. He
   writes the minutes from power-on to the signed note, and if the client
   needed a new pairing.
5. Every boot shows "Pre-release. Test keys only."; on USB power the device
   works and shows the cable warning.

## Lanes

One worker per lane at a time. Lanes share no files. A shared interface has
one owner lane. `tools/next` holds a lane or a lock while an open PR's diff
touches its paths. The lane site also owns the repository `nSealr/website`.

| Lane | Paths | Owns the interface | Critical |
|---|---|---|---|
| core | `core/`, `tests/core/`, `tests/integration/` | The C ABI, `core/nsealr-device/include/nsealr.h` | yes |
| firmware | `firmware/`, `scripts/build_p4.py`, `scripts/prepare_adapter.py`, `scripts/generate_fonts.py`, `scripts/ui_preview.py` | The screens and the device flow | yes |
| companion | `companion/`, `scripts/check_integration.mjs` | The companion build that `nSealr/website` serves at `/connect/` | yes |
| site | `README.md`, `docs/FLASHING.md` | none | no |

## Locks

A file outside every lane changes only in an issue that names its lock. A
frozen format changes only under its lock: `frame` (the QR frame format),
`review` (the event review rules and the approval rule) and `kinds` (the known
and refused kinds).

| Lock | Paths |
|---|---|
| plan | `ROADMAP.md`, `DECISIONS.md`, `docs/ARCHITECTURE.md`, `docs/LOOP.md`, `AGENTS.md`, `CLAUDE.md` |
| deps | `Cargo.toml`, `Cargo.lock`, `vendor/`, `.cargo/`, `rust-toolchain.toml`, `companion/package.json`, `companion/package-lock.json`, `firmware/p4/dependencies.lock` |
| ci | `.github/`, `scripts/build-image` |
| frame | `core/nsealr-core/src/qr.rs`, `companion/src/frames.ts` |
| review | `core/nsealr-core/src/owner.rs`, `core/nsealr-core/src/event.rs`, `firmware/device.c` |
| kinds | `core/nsealr-core/src/event.rs` |
