# taproot

A **multi-currency taproot wallet keyed by your identity** — your secp256k1 key
(nostr or your Solid WebID's CID Multikey) *is* your taproot address across
**Bitcoin, Litecoin, and Vertcoin** (mainnet + testnets). Inspired by
[nostr.app/wallet](https://github.com/nostrapps/nostr.app). Experimental.

## Phase 1 (this) — receive + balance

- Pick a chain → see your **taproot address** (`bech32m` with the chain's prefix:
  `bc`/`tb`, `ltc`/`tltc`, `vtc`/`tvtc`), a **QR**, a copy button, and an explorer
  link.
- **Balance** via mempool.space for the Bitcoin chains (testnet4/testnet3/mainnet).
  Litecoin/Vertcoin show the address + explorer (per-chain balance APIs are Phase 2).
- Shows your **`npub`** — same key, your nostr identity.

Your key never leaves the page: the address is derived from your public key only
(nostr `getPublicKey()` or the WebID Multikey). No private key is read for Phase 1.

## Phase 2 — send

Sending (build + schnorr-sign + broadcast a taproot tx) is deliberately **not** in
v1. It will be added by porting the reference's *exact* signing path and
**testnet-tested before any mainnet use** — hand-rolled signing of real funds is
the one place to go slow.

## Run

Static — open `index.html`, or install via the **store** to `/public/apps/taproot/`.
Sign-in required.

AGPL-3.0-only.
