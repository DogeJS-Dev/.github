# DogeJS architecture

This page explains how the packages fit together, what each party in the system can and cannot do, how two websites talk to the wallet, which file formats exist and how the code is tested. It describes what is in this repository today. Nothing here has been audited, published to npm or run against the real Dogecoin network.

Contents: [Package dependencies](#package-dependencies), [Trust model](#trust-model), [Cross-window protocols](#cross-window-protocols), [File formats](#file-formats), [Testing strategy](#testing-strategy).

## Package dependencies

An arrow means "depends on at run time or build time" (exact versions are pinned in each `package.json`). `core` and `backends` depend on no other DogeJS package.

```
                      +-----------------+      +-------------------+
                      |  @dogejs/core   |      | @dogejs/backends  |
                      | keys, addresses |      | Esplora, Core RPC,|
                      | tx, PSBT, fees  |      | fallback, watchers|
                      +--------+--------+      +---------+---------+
                               ^                         ^
        +----------+-----------+-----------+             |
        |          |           |           |             |
   +----+---+ +----+----+ +----+-----+     |             |
   |  node  | | ledger  | |  signin  |     |             |
   |  P2P   | | WebHID  | | verifier,|     |             |
   | headers| | Ledger  | | element  |     |             |
   +----+---+ +----+----+ +----------+     |             |
        ^          ^                       |             |
        |          |      +----------------+-------------+--------+
        |          |      |                |             |        |
        |          |   +--+---+  +---------+--+  +-------+--+  +--+----+
        |          |   | cli  |  | shop, links|  | webtools |  |  pay  |
        |          |   |      |  | watch      |  |          |  |       |
        |          |   +------+  +------------+  +----------+  +-------+
        |          |     core + backends  (pay: backends only; shop, links, watch
        |          |     also bundle a QR code library; shared/ holds common source)
        |          |
        +----------+------> wallet  (core, backends, node, ledger, QR library)

   integration: hand-run harness; uses core and backends, and starts the built cli and node.
```

| Package | Depends on (DogeJS) | Third-party runtime code bundled into its `dist` |
| --- | --- | --- |
| core | none | `@noble/curves`, `@noble/hashes`, `@scure/base`, `@scure/bip32`, `@scure/bip39` |
| backends | none | none |
| node | core | core's libraries (via core) and `@noble/hashes` |
| ledger | core (external, not bundled) | none |
| pay | backends | `@noble/hashes`, `qrcode-generator` |
| signin | core | core's libraries (via core) |
| cli | core, backends | core's libraries (via core) |
| shop, links, watch | core, backends | core's libraries (via core), `qrcode-generator` |
| webtools | core, backends | core's libraries (via core) |
| wallet | core, backends, node, ledger | as above, plus `qrcode-generator` |
| integration | core, backends (and the built cli and node) | none (not shipped) |

Build order follows the arrows: `core` and `backends` first, then `node`, `ledger`, `pay`, `signin`, `cli`, `shop`, `links`, `watch`, then `webtools` and `wallet`. Workspace packages resolve each other through their built `dist` folders (not their sources), which is why the order matters. CI builds and tests in that order.

Bundles: most browser-facing packages ship one self-contained minified file (for a script tag or a CDN) and a few ESM entries. `core` also ships one unbundled ES module per area (`@dogejs/core/address`, `/amount`, ...) so a bundler can include only what it needs. `@dogejs/node/verify` and `@dogejs/signin/verify` are the browser-safe and DOM-free subsets.

## Trust model

### The principle

DogeJS is static files. There is no DogeJS server: not for chain data, not for sign-in, not for payments. Whoever uses a library decides which servers it talks to, and the libraries ship no default endpoint. The ready-made apps (`wallet`, `shop`, `watch`) include a short list of community servers for the user to pick from, and `shop` and `watch` can ask CoinGecko for a fiat exchange rate; those are the only third-party requests the code in this repository is built to make, and they are visible in each app's README and settings. Every statement below follows from that.

### Who can do what

| Party | Can | Cannot |
| --- | --- | --- |
| **The static host or CDN that serves a DogeJS page** | Serve different JavaScript than you reviewed. That is the largest risk of any web wallet or web tool: you trust the host at the moment you load the page. The wallet app pins its files by content hash and publishes `SHA256SUMS` and a `build-info.json` so a build can be checked. | Read keys that the page never sends. The pages carry no analytics, and the browser tools have a strict Content Security Policy. |
| **A chain-data server** (an Esplora/electrs-doge indexer or a Dogecoin Core RPC node that the user configured) | Hide or invent a payment, report wrong confirmations, serve stale data, lie about the network, see which addresses and transactions are asked about, and the client's IP address. | Spend funds, see keys, or make a raw transaction hash to a txid it does not have: raw transactions are hashed locally and a broadcast must return the txid sent. A single server cannot change an answer that several independent servers must agree on (`FallbackBackend` quorum), unless they share an upstream or collude. |
| **A website that embeds `<doge-pay>` or `<doge-signin>`** | Choose the address and amount shown, the sign-in text and the endpoint used. It sees only what the wallet approves and returns: an address and a signature, or a txid. | Obtain a key, a seed, the wallet's other addresses or its balance. It cannot make the wallet pay or sign without the person pressing the approve button in the wallet window. |
| **A website's server using `@dogejs/signin`** | Verify the signature, domain, nonce, network and time of a challenge. | Prove that the person owns coins, or that the nonce was not used before: nonce issuing, single use and expiry are the server's job and are documented as such. |
| **The DogeJS Wallet pop-up** | Hold keys, show the request, sign and broadcast after approval. | Answer a site that is not the opener window, accept a request from an insecure or opaque origin, sign any text other than a sign-in challenge, or pay without approval. |
| **A light node** (`@dogejs/node`) | Verify block headers itself (proof of work, difficulty rules of each era, AuxPoW, checkpoints) and check a transaction proof against them. | Prove a transaction is valid or unspent (it does not hold the chain), or resist an attacker with enough scrypt hash power to forge a header chain. |

### Where keys live

- **Libraries (`core`, `signin` signer-side helpers):** keys are `Uint8Array`s in memory, owned by the caller. JavaScript cannot guarantee memory is wiped; `wipe()` and `fill(0)` are best effort. Key objects hide their secret from `JSON.stringify` and `console.log`.
- **Command line (`cli`):** keys and seed phrases come from a key file (mode checked, created with mode 0600), an environment variable named by `--key-env`, or a hidden prompt. They are refused on the command line, and all output passes through a redactor. Mainnet needs an explicit flag and confirmation; every sending command is a dry run by default.
- **Wallet (`wallet`):** the seed is stored in the browser (IndexedDB, with localStorage as a fallback) only as an encrypted vault: AES-256-GCM with a key derived from the PIN or password by PBKDF2-HMAC-SHA-256 (600,000 iterations). See the wallet README for the exact limits of that scheme. Web pages other than the wallet never receive keys.
- **Hardware (`ledger`):** keys never leave the Ledger device; the library receives public keys and signatures and verifies each signature against the sighash it computed itself before assembling a transaction.
- **Browser tools (`webtools`):** the pages never ask for a private key or seed, and a test enforces it. They build and inspect unsigned data; signing is done elsewhere (CLI, wallet, hardware).
- **Never on a server:** there is no DogeJS server to hold a key. `shop`, `links` and `watch` hold only addresses and settings, in the visitor's own browser storage.

### Checks that do not rely on trust

- Amounts are integer koinu (`bigint`); there is no floating-point money.
- Legacy Dogecoin signatures do not cover input values, so `core` supports `prevTxHex` and `requirePrevTx` to take an input's value from the hash-verified previous transaction instead of from a server's claim, and fee guards (relative and absolute) refuse transactions whose fee is out of range.
- Network detection compares the genesis block hash with the expected network, to catch a mainnet endpoint in a testnet configuration. It is a typo guard, not a defence against a hostile server.
- Client-side payment detection in a page is a convenience. Anything of real value must be checked on the seller's own server against their own node.

## Cross-window protocols

A website opens the DogeJS Wallet in a pop-up (`window.open`) and talks to it with `postMessage`. Two request types exist: sign-in (since wallet 0.6.0) and payment (wallet 0.7.0). The full specifications, with every rule and refusal code, are in `wallet/docs/SIGNIN-REQUEST.md` and `wallet/docs/PAY-REQUEST.md`. The site side is `@dogejs/signin` (`src/popup.ts`) and `@dogejs/pay` (`src/wallet-popup.ts`).

```
site (opener)                                      wallet (pop-up)
-------------                                      ---------------
window.open(walletUrl)  ---- nothing in the URL ---->  loads, starts locked
                        <--- { type: "dogejs-wallet:ready", v: 1 }
checks event.source and event.origin (the wallet's)
postMessage(request, walletOrigin) ---------------->  checks event.source === window.opener,
                                                      takes the origin from the browser, validates
                                                      unlock, approval sheet (Approve / Cancel)
                        <--- result, posted to the requesting origin only
verifies the answer itself                            shows a green check, closes
```

| Message (all have `type`, `v: 1` and an `id` of 1 to 64 of `A-Z a-z 0-9 - _`) | Direction | Content |
| --- | --- | --- |
| `dogejs-wallet:ready` | wallet to site | nothing else |
| `dogejs-signin:request` | site to wallet | `challenge`: the sign-in fields without the address (`domain`, `uri`, `statement?`, `network`, `nonce`, `issuedAt`, `expirationTime`, ...) |
| `dogejs-signin:result` | wallet to site | `ok: true, address, signature`, or `ok: false, error` (`rejected`, `refused`, `busy`) |
| `dogejs-pay:request` | site to wallet | `payment: { address, amount, network, label? }`, `amount` is koinu as a decimal string |
| `dogejs-pay:result` | wallet to site | `ok: true, txid`, or `ok: false, error` (`rejected`, `refused`, `busy`, `failed`, `unclear`) |

Rules both requests share: the wallet only listens to its opener window; the requesting origin comes from the browser (`MessageEvent.origin`), never from the message, and must be `https:` or `http:` on loopback; objects must have exactly the documented keys; one request per wallet window; the wallet tells the site nothing about itself (its network, balance or addresses) before the person decides; the person must press an approve button that is armed only after a short delay; the site never trusts the answer blindly (sign-in is re-verified with `verifySignIn`, a payment turns green only when the site's own detection sees it on chain). The sign-in request is anti-phishing by construction: its `domain` must equal the requesting origin's host. A payment on mainnet asks for the PIN or password again.

The MyDoge browser extension (`window.doge`) is supported as a second path by `pay` and `signin`; its API is MyDoge's, not DogeJS's.

## File formats

All are documented in detail in `core/docs/`.

- **Transaction file (`"dogejs-tx"`, version 2)** and **multisig descriptor (`"dogejs-multisig"`, version 2)** (`FILE-FORMATS.md`): one strict JSON object each. An unsigned transaction with every scriptSig empty, per-input data an offline signer needs (previous transaction, script, value, signatures collected so far), a re-derivable summary and a `sha256:` checksum of the canonical JSON. The checksum detects corruption, not tampering. Readers reject unknown fields, duplicate keys and out-of-range numbers, and re-derive every value they rely on. Amounts are decimal strings of koinu. Written by `cli` and `webtools`, read by both; older formats (CLI version 1 and the first browser formats) are read and always rewritten as version 2.
- **PSBT (BIP174, version 0)** (`PSBT.md`): supported for decoding, signing, combining, finalizing and extracting, and converted to and from the DogeJS files. DogeJS-only data travels in proprietary records (identifier `dogejs`). SegWit fields are refused, because Dogecoin has no SegWit. Text form is base64 or hex; files are `.psbt` (binary) or `.psbt.txt`.
- **Sign-in message (version 1)** (`sign-in/README.md`): a fixed human-readable text modelled on EIP-4361, with the domain, address, URI, network, nonce and times. Parsed by one strict grammar.
- **Wallet vault (`"dogejs-wallet-vault"`, version 1)**: the encrypted seed envelope (PBKDF2 parameters, AES-GCM nonce, ciphertext). Specified in the wallet README.
- **Payment URI:** the `dogecoin:` URI (`dogecoin:ADDRESS?amount=...&label=...`) built by `@dogejs/pay`.

## Testing strategy

Principles: tests are the proof; nothing is trusted because it "looks right"; no test needs the real network; vectors come from outside the code under test where they exist.

| Layer | What it does | Where |
| --- | --- | --- |
| Official vectors | Dogecoin Core data (`sighash.json`, `tx_valid/tx_invalid.json`, `script_tests.json`, base58 data, scrypt, pow, AuxPoW, merkle and bloom tests), BIP32, BIP39 and BIP174 reference vectors, values produced by libdogecoin, signatures verified independently with Python and OpenSSL | `core`, `node` |
| Unit and property tests | vitest per package, including generated inputs for the transaction builder and strict-parser edge cases | every package |
| Mocks and simulators | A mocked `fetch` and in-memory Esplora and Core RPC servers (fixtures modelled on documented response shapes, not captured from real servers); fake peers for the light node; a simulated Ledger device behind a fake `navigator.hid`; fake wallets and a fake pop-up for the elements; jsdom for DOM code | `backends`, `cli`, `node`, `ledger`, `pay`, `signin`, `shop`, `links`, `watch`, `webtools` |
| Built-output checks | Tests and build-time assertions on the built files (bundle contents, no `node:` imports in browser entries, the simulator not in the main entry), and snapshot tests of the CLI help | `core`, `backends`, `node`, `ledger`, `cli` |
| Safety-property tests | The browser tools never ask for a key or seed; secrets never reach output, logs or command lines; mainnet gates and fee guards refuse as documented | `cli`, `webtools`, `core` |
| Regtest integration (by hand) | `integration-tests` drives a real Dogecoin Core node in regtest mode and compares results with DogeJS. **It has never been run against a real node**; only its `--self-test` against a fake node has run. | `integration` |
| Real-browser checks (by hand) | Headless Chrome through Playwright: the wallet's end-to-end flows and the site pages (`wallet/e2e`, `browser-utilities/scripts/browser-check.py`, `tools/check_pages.py`). Not part of CI. | `wallet`, `webtools`, `tools/` |

What this does not give you: an independent audit, a run against the real Dogecoin network, or a test with a real hardware wallet. See each package's Status section.

### Test counts

Run on Node.js 22.23.5 with `npm test` inside each package, after building in dependency order (vitest 2.1).

| Package | Test files | Tests |
| --- | --- | --- |
| core | 27 | 1633 |
| backends | 12 | 479 |
| node | 9 | 283 |
| ledger | 3 | 58 |
| pay | 10 | 165 |
| signin | 8 | 203 |
| cli | 15 | 183 |
| shop | 2 | 39 |
| links | 1 | 41 |
| watch | 1 | 47 |
| webtools | 13 | 313 |
| **Total (without wallet)** | 101 | **3444** |

`wallet` and `integration` are not in the table: `wallet` was being changed by another contributor while this page was written and was not run, and `integration` is not part of `npm test` (it needs a real regtest node). Test counts change often; the table was produced on the day of writing and is not updated by CI.
