# Security policy

DogeJS code signs transactions, handles private keys and checks payments. Security reports are welcome and taken seriously.

## Status of the code

Nothing in any DogeJS repository has had an external security audit, nothing has been published to npm yet, and nothing has been run against the real Dogecoin network. Treat all of it as pre-release software. See the Status section of each repository's README.

## How to report a vulnerability

Report it privately by email to **hello@dogejs.com**. Please do not open a public issue, pull request or discussion for a vulnerability.

Include, as far as you can:

- the repository, version (or commit) and file;
- what an attacker can do and what they need (a malicious page, a malicious server, a crafted file, local access);
- steps or a short proof of concept (use throwaway keys and testnet or regtest only);
- your name or handle if you want to be credited.

This is a volunteer project. We aim to acknowledge a report within a few days and to tell you what we decided. We will agree a disclosure date with you and credit you in the changelog if you wish. We cannot promise a fix time.

**There is no bug bounty.** We cannot pay for reports.

## In scope

- Anything that could lose, steal, lock or misdirect funds: key or seed leakage, wrong signatures, wrong sighash, wrong addresses, a fee guard that can be bypassed, amount rounding, a transaction built or signed for something other than what was shown.
- The sign-in verifier accepting a message or signature it should refuse (wrong domain, nonce, network, time, address).
- The cross-window requests of the DogeJS Wallet (sign-in and payment requests): origin checks, anything that lets a site get more than it asked the person to approve.
- Parsing flaws in transaction, PSBT, file and network-message decoders (crashes, hangs, out-of-memory, wrong results from crafted input).
- Cross-site scripting or Content Security Policy weaknesses in the shipped pages and elements; the browser tools asking for a key or seed.
- Mistakes in the light node's verification (accepting an invalid header or proof).
- Secrets accidentally committed to any DogeJS repository.

## Out of scope

- Bugs in Dogecoin Core, in electrs-doge, in MyDoge, in a Ledger device or app, or in the noble and scure libraries: report those to their own projects (you may tell us too).
- Dishonest or compromised servers that a user chose to trust. DogeJS cannot prove a server's answers true; [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) describes what each project does and does not check.
- Attacks that need the user's device or browser to be already compromised, or that depend on the user typing a seed or key into a malicious site.
- Denial of service by sending huge volumes of traffic, social engineering, physical attacks.
- Missing hardening that is documented as a known limit in a repository README.
- Reports of unaudited or experimental status: that is already stated.
- Findings in the website's hosting or CDN configuration (tell us anyway, but it is not a code repository).

## Supported versions

Only the latest version of each project on its main branch is supported. There are no maintained older release lines.
