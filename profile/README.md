<p align="center"><img src="https://raw.githubusercontent.com/Holderpass/.github/main/profile/logo.svg" alt="Holderpass logo" width="128"></p>

<h1 align="center">Built for Stellar</h1>

[![Built for Stellar](https://img.shields.io/badge/built%20for-Stellar-000000?logo=stellar&logoColor=white)](https://stellar.org)
[![Soroban](https://img.shields.io/badge/smart%20contract-Soroban-7B61FF)](https://developers.stellar.org/docs/build/smart-contracts/overview)
[![Documentation](https://img.shields.io/badge/read-documentation-blue)](https://github.com/Holderpass/holderpass#readme)
[![Try it](https://img.shields.io/badge/try%20it-in%20your%20browser-brightgreen)](https://holderpass.github.io/holderpass/demo.html)

## KYC claims for regulated tokens on Stellar

Some Stellar tokens may only be held by people who passed an identity check. The token looks on every transfer for a
claim signed by a trusted issuer.

OpenZeppelin ships the contracts that check those claims. Signing them, renewing them and cancelling one is left to the
issuer.

**Holderpass is for whoever signs those claims:** approve a holder, see who needs to renew, and cancel one person who
fails a later check.

### **[Try it in your browser](https://holderpass.github.io/holderpass/demo.html)**

One company, one investor, live on Stellar testnet. No wallet and nothing to install.

| Repository | What it is |
|---|---|
| **[holderpass](https://github.com/Holderpass/holderpass)** | the issuer's screen and command (Go), the investor's page, and a Soroban contract (Rust) |

**Documentation:** [README](https://github.com/Holderpass/holderpass#readme) · [Architecture](https://github.com/Holderpass/holderpass/blob/main/docs/ARCHITECTURE.md) ·
[Limitations](https://github.com/Holderpass/holderpass/blob/main/docs/LIMITATIONS.md) · [Roadmap](https://github.com/Holderpass/holderpass/blob/main/ROADMAP.md)

Testnet only. Not audited. It does not deploy or run the token, and it does not perform KYC: it signs a decision a person or a KYC provider has already made.
