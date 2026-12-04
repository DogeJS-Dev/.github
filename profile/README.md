<p align="center"><img src="https://raw.githubusercontent.com/DogeJS-Dev/.github/main/profile/logo.png" alt="DogeJS" width="220"></p>

# DogeJS

DogeJS is an independent, open-source (MIT) community project that makes JavaScript and TypeScript tools for the Dogecoin layer-1 blockchain: keys and transactions, a payment button, sign-in, a wallet, a point-of-sale screen, command-line tools and more. Everything is static files: there is no DogeJS server to run, no account to open and nothing to sign up for. It is not affiliated with the Dogecoin Foundation. The website is <https://dogejs.com/>.

Each project below is a repository of its own, with its own README, tests and releases.

### Apps

| Repository | What it is | Live demo |
| --- | --- | --- |
| [wallet](https://github.com/DogeJS-Dev/wallet) | An installable light wallet made of static files. | [dogejs.com/wallet/](https://dogejs.com/wallet/) |
| [browser-utilities](https://github.com/DogeJS-Dev/browser-utilities) | Transaction decoder and builder, address inspector, multisig coordinator, unit converter. | [dogejs.com/tools/](https://dogejs.com/tools/) |
| [shop-mode](https://github.com/DogeJS-Dev/shop-mode) | A point-of-sale screen for taking Dogecoin payments in person. | [dogejs.com/shop/](https://dogejs.com/shop/) |
| [payment-links](https://github.com/DogeJS-Dev/payment-links) | Payment links, pay pages, tip pages and tip jars. The request lives in the link. | [dogejs.com/link/](https://dogejs.com/link/) |
| [watch](https://github.com/DogeJS-Dev/watch) | A watch-only portfolio page: balances, history and activity for pasted addresses. | [dogejs.com/watch/](https://dogejs.com/watch/) |
| [donate](https://github.com/DogeJS-Dev/donate) | A donation page maker: goal bar from the real total, poster, embed and a stream overlay. | [dogejs.com/donate/](https://dogejs.com/donate/) |
| [vault](https://github.com/DogeJS-Dev/vault) | A paper cold-storage maker that runs offline and keeps nothing. | [dogejs.com/vault/](https://dogejs.com/vault/) |
| [doge-on-x](https://github.com/DogeJS-Dev/doge-on-x) | Tip links, signed address proofs, price cards, a header kit and a fair giveaway draw for X. No API. | [dogejs.com/x/](https://dogejs.com/x/) |
| [dogelaunch](https://github.com/DogeJS-Dev/dogelaunch) | Launch a fun coin in one click and swap it for DOGE on DogeOS. One static page and two small contracts. | [dogejs.com/os/](https://dogejs.com/os/) |

### Developer tools

| Repository | What it is | Live demo |
| --- | --- | --- |
| [sign-in](https://github.com/DogeJS-Dev/sign-in) | Sign in with a Dogecoin address: a button, a verifier and wallet adapters. | [dogejs.com/signin/](https://dogejs.com/signin/) |
| [pay-button](https://github.com/DogeJS-Dev/pay-button) | The <doge-pay> element: payment QR, wallet link and optional payment detection. | [dogejs.com/pay/](https://dogejs.com/pay/) |
| [cli](https://github.com/DogeJS-Dev/cli) | Batch payouts, sweeps, offline signing and multisig. Testnet and dry run by default. | [dogejs.com/cli/](https://dogejs.com/cli/) |
| [integration-tests](https://github.com/DogeJS-Dev/integration-tests) | Checks DogeJS against a real Dogecoin Core regtest node. Run by hand. | (runs against a node you start) |

### Libraries

| Repository | What it is | Live demo |
| --- | --- | --- |
| [core](https://github.com/DogeJS-Dev/core) | Keys, HD wallets, addresses, message signing, transactions and PSBT. | [dogejs.com/core/](https://dogejs.com/core/) |
| [backends](https://github.com/DogeJS-Dev/backends) | Chain data from your own indexer or node, cross-checked, with payment watchers. | [dogejs.com/backends/](https://dogejs.com/backends/) |
| [light-node](https://github.com/DogeJS-Dev/light-node) | Peer-to-peer header sync and verification, including merged-mining proofs. | [dogejs.com/node/](https://dogejs.com/node/) |
| [ledger](https://github.com/DogeJS-Dev/ledger) | Ledger hardware-wallet support over WebHID, with a built-in simulator. | [dogejs.com/wallet/](https://dogejs.com/wallet/) |

### Project

| Repository | What it is | Live demo |
| --- | --- | --- |
| [verified](https://github.com/DogeJS-Dev/verified) | The public list of verified addresses behind the green badge. Add yours with a pull request. |  |
| [website](https://github.com/DogeJS-Dev/website) | The source of dogejs.com: static files, a preview server and the upload script. | [dogejs.com](https://dogejs.com/) |
| [.github](https://github.com/DogeJS-Dev/.github) | The organization profile and the default community files. |  |

## Status

Nothing has been published to npm yet, nothing has had an external security review, and nothing has been run against the real Dogecoin network except where a project's README says so. Please read each project's Status section before you use it, and prefer testnet.

## Get involved

- Try a project, break it, and open an issue in its repository.
- Read the [contributing guide](https://github.com/DogeJS-Dev/.github/blob/main/CONTRIBUTING.md) and send a small, tested pull request.
- Report a security problem privately: hello@dogejs.com (see the [security policy](https://github.com/DogeJS-Dev/.github/blob/main/SECURITY.md)).
- Say hello, ask a question or offer help: hello@dogejs.com.
