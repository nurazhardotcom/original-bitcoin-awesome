# Original Bitcoin Awesome

A curated list of projects, tools, and infrastructure built on the **original Bitcoin protocol**.

## What Is "Original Bitcoin"?

This repository uses **Bitcoin** to mean the protocol described in Satoshi Nakamoto's 2008 whitepaper and implemented in v0.1 (January 2009):

> *"The nature of Bitcoin is such that once version 0.1 was released, the core design was set in stone for the rest of its lifetime."* — Satoshi Nakamoto, June 2010

The ticker symbol of original Bitcoin today is **BSV** (Bitcoin Satoshi Vision). After the Genesis upgrade (2020) and Chronicle upgrade (April 2026), BSV is the only implementation that:

- Preserves **all 21 original opcodes** Satoshi designed in v0.1
- Has **no artificial block size cap** (Satoshi said scale with demand)
- Uses the **Original Transaction Digest Algorithm (OTDA)**
- Enables **sub-cent fees** for micropayments
- Locks the **protocol as "set in stone"**

This list does not cover BTC, BCH, or any fork that deviated from Satoshi's design. It focuses on the original protocol as a **utility layer** — not speculation.

For the independent audit, see MNP's report: *[The Original Bitcoin Protocol: What Is It and Why Does It Matter?](https://www.mnp.ca/-/media/files/mnp/pdf/service/enterprise-risk/the-original-bitcoin-protocol-r.pdf)*

---

## Contents

- [Nodes & Infrastructure](#nodes--infrastructure)
- [SDKs](#sdks)
- [Wallets](#wallets)
- [Smart Contracts](#smart-contracts)
- [Overlay Networks](#overlay-networks)
- [Standards](#standards)
- [Transaction Broadcasting](#transaction-broadcasting)
- [Developer Tools & Services](#developer-tools--services)
- [Agent Infrastructure](#agent-infrastructure)
- [Documentation](#documentation)

---

## Nodes & Infrastructure

- [bitcoin-sv/bitcoin-sv](https://github.com/bitcoin-sv/bitcoin-sv) — SV Node (C++). The reference node implementation. Latest release v1.2.2 (April 2026). v1.2.0 Chronicle activated the Original Transaction Digest Algorithm, restored all remaining Satoshi-era opcodes, and locked the protocol.
- [bsv-blockchain/teranode](https://github.com/bsv-blockchain/teranode) — Next-gen Bitcoin node in Go. Modular, microservice architecture targeting 1M+ TPS. Active development 2026.
- [bitcoin-sv/block-headers-client](https://github.com/bitcoin-sv/block-headers-client) — Block headers client for SPV verification as described in Section 8 of the whitepaper.
- [bsv-blockchain/block-headers-service](https://github.com/bsv-blockchain/block-headers-service) — Headers-only peer with web API for Merkle root validation.
- [bitcoin-sv/docker-sv](https://github.com/bitcoin-sv/docker-sv) — Docker images for SV Node.
- [GorillaPool](https://gorillapool.io) — Mining pool and infrastructure provider. Runs bare-metal servers, contributed to Teranode implementation.
- [JungleBus](https://junglebus.gorillapool.io) — Infrastructure service for transaction and block data streaming.
- [Nodeless](https://nodeless.network) — Payment processing infrastructure for Bitcoin applications.
- [HBGnostic/teranode-explorer](https://github.com/HBGnostic/teranode-explorer) — Real-time BSV Teranode mesh observability; live block, subtree, and operator gossip layer explorer. First live Teranode block explorer.
- [HBGnostic/bsv-teranode-listener](https://github.com/HBGnostic/bsv-teranode-listener) — Reference implementation for listening to BSV Teranode's mainnet libp2p gossip layer.

## SDKs

- [bsv-blockchain/ts-stack](https://github.com/bsv-blockchain/ts-stack) — TypeScript monorepo containing `@bsv/sdk`, `@bsv/wallet-toolbox`, `@bsv/overlay`, and more. The primary SDK for building on original Bitcoin. Very active 2026.
- [bsv-blockchain/go-stack](https://github.com/bsv-blockchain/go-stack) — Go monorepo with SDK, wallet toolbox, overlay services, messaging, and broadcast. Active 2026.
- [bsv-blockchain/go-sdk](https://github.com/bsv-blockchain/go-sdk) — Go SDK (standalone, migrating to go-stack).
- [bsv-blockchain/py-sdk](https://github.com/bsv-blockchain/py-sdk) — Python SDK.
- [Calhooon/bsv-rs](https://github.com/Calhooon/bsv-rs) — Rust SDK (~100K LOC, 2,578 tests, byte-for-byte compatible with TS/Go SDKs). New 2026.
- [bsv-blockchain/simple](https://github.com/bsv-blockchain/simple) — High-level `@bsv/simple` library wrapping `@bsv/sdk` for rapid development.
- [b-open-io/1sat-sdk](https://github.com/b-open-io/1sat-sdk) — SDK for 1Sat Ordinals integration.

## Wallets

- [bsv-blockchain/spv-wallet](https://github.com/bsv-blockchain/spv-wallet) — Non-custodial hosted wallet (Go). UTXOs, xPubs, Paymail. Latest release v1.1.2 (Feb 2026).
- [bsv-blockchain/spv-wallet-js-client](https://github.com/bsv-blockchain/spv-wallet-js-client) — TypeScript client for SPV Wallet.
- [bitcoin-sv/spv-wallet-go-client](https://github.com/bitcoin-sv/spv-wallet-go-client) — Go client for SPV Wallet.
- [bitcoin-sv/wallet-toolbox](https://github.com/bitcoin-sv/wallet-toolbox) — BRC-100 conforming wallet components (TypeScript). Active 2026.
- [Calhooon/bsv-wallet-cli](https://github.com/Calhooon/bsv-wallet-cli) — Self-hosted BRC-100 wallet server and CLI in Rust. Non-custodial, wire-compatible with MetaNet Client. New 2026.
- [bsv-blockchain/spv-wallet-admin-keygen](https://github.com/bsv-blockchain/spv-wallet-admin-keygen) — Tool for generating admin keys for SPV Wallet. Active 2026.
- [Hodos-Browser/Hodos-Browser](https://github.com/Hodos-Browser/Hodos-Browser) — Web browser with native Bitcoin wallet (Rust/CEF). BRC-100 support. Active 2026.
- [Yours Wallet](https://yours.org) — Bitcoin wallet and content monetization platform.
- [TokenPass](https://www.tokenpass.app) — Token-based access and authentication wallet.
- [MintFlow](https://mintflow.me) — Token creation and management platform.
- [MNEE](https://mnee.io) — Fiat-backed stablecoin on Bitcoin.

## Smart Contracts

- [sCrypt-Inc](https://github.com/sCrypt-Inc) — High-level language for writing smart contracts on original Bitcoin. sCrypt compiles to Bitcoin Script and runs on the blockchain natively.
- [sCrypt-Inc/scryptlib](https://github.com/sCrypt-Inc/scryptlib) — JavaScript/TypeScript SDK for sCrypt smart contract integration.
- [sCrypt-Inc/scrypt-ord](https://github.com/sCrypt-Inc/scrypt-ord) — sCrypt SDK for 1Sat Ordinals.
- [sCrypt-Inc/inscribe](https://github.com/sCrypt-Inc/inscribe) — Inscription tool.
- [valapm/bsv-merkletree](https://github.com/valapm/bsv-merkletree) — Merkle tree functions for Bitcoin Script (TypeScript + sCrypt).
- [1Sat Ordinals](https://1satordinals.com) — Protocol for inscribing data onto individual satoshis. BRC-xxx standard for digital artifacts on original Bitcoin.
- [1sat.market](https://1sat.market) — Marketplace for 1Sat Ordinals.

## Overlay Networks

Overlay networks are application-specific networks built on top of the Bitcoin blockchain. They provide efficient indexing, querying, and state management for specific use cases (described in BRC standards).

- [bsv-blockchain/ts-stack/packages/overlays/overlay](https://github.com/bsv-blockchain/ts-stack/tree/main/packages/overlays/overlay) — Overlay Services Engine (TypeScript). Very active 2026.
- [bsv-blockchain/ts-stack/packages/overlays/overlay-express](https://github.com/bsv-blockchain/ts-stack/tree/main/packages/overlays/overlay-express) — Express-based overlay deployment system.
- [bsv-blockchain/ts-stack/packages/overlays/overlay-discovery-services](https://github.com/bsv-blockchain/ts-stack/tree/main/packages/overlays/overlay-discovery-services) — SHIP/SLAP discovery protocol implementations.
- [bsv-blockchain/go-overlay-services](https://github.com/bsv-blockchain/go-overlay-services) — Overlay Services Engine in Go.
- [bsv-blockchain/overlay-express-examples](https://github.com/bsv-blockchain/overlay-express-examples) — Ready-to-run overlay node examples. Active 2026.
- [bsv-blockchain/apps-overlay-services](https://github.com/bsv-blockchain/apps-overlay-services) — Metanet App Catalog overlay implementation.
- [shruggr/1sat-indexer](https://github.com/shruggr/1sat-indexer) — 1Sat Ordinals overlay indexer for tracking ordinal inscriptions.
- [ORDFS](https://ordfs.network) — Overlay file system for decentralized storage on Bitcoin.

## Standards

- [bitcoin-sv/BRCs](https://github.com/bitcoin-sv/BRCs) — Bitcoin Request for Comments. Interoperability standards for the original Bitcoin protocol (BRC-136 BASM, BRC-122 ARIA, BRC-113 MPT, and more). Active 2026.
- [bitcoin-sv/merchantapi-reference](https://github.com/bitcoin-sv/merchantapi-reference) — Merchant API reference implementation (mAPI).
- [rohenaz/MAP](https://github.com/rohenaz/MAP) — Message & Attachment Protocol for on-chain data.
- [b-open-io/aip](https://github.com/b-open-io/aip) — Agent Interaction Protocol for AI agent communication on Bitcoin.
- [Bitcoin Schema](https://bitcoinschema.org) — Schema framework for structured on-chain data.
- [BitcoinSchema/bap](https://github.com/BitcoinSchema/bap) — Bitcoin Agreement Protocol for signed agreements on-chain.
- [projectbabbage/WeSplit](https://github.com/projectbabbage/WeSplit) — Splitting transactions protocol for multi-party payments.

## Transaction Broadcasting

- [bitcoin-sv/arc](https://github.com/bitcoin-sv/arc) — Transaction broadcaster and callback service (Go). Active 2026.

## Documentation

- [BSV Blockchain Developer Docs](https://docs.bsvblockchain.org) — Official developer documentation for the original Bitcoin protocol.
- [BSV Association Tools & Libraries](https://bsvassociation.org/build-on-bsv/tools-and-libraries/) — Curated index of tools and libraries.
- [BSV Skills Center](https://github.com/bitcoin-sv/docs) — Comprehensive documentation covering technology, philosophy, legal, and economics.
- [sCrypt Documentation](https://docs.scrypt.io) — Smart contract documentation.
- [BSV Academy](https://academy.bsvblockchain.org) — Developer learning resources.
- [1Sat Ordinals Docs](https://docs.1satordinals.com) — 1Sat Ordinals protocol documentation.
- [The Quotable Satoshi](https://satoshi.nakamotoinstitute.org/quotes/bitcoin-design/) — Satoshi Nakamoto's original writings on Bitcoin design.
- [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf) — The original 2008 whitepaper.

---

## Developer Tools & Services

- [BigBlocks](https://bigblocks.dev) — Block explorer for inspecting transactions and blocks.
- [BitBench](https://bitbench.org) — Benchmarking tool for Bitcoin performance testing.
- [BitPic](https://bitpic.net) — Profile picture service linked to Bitcoin keys.
- [DropLit](https://droplit.dev) — Token distribution and airdrop platform.
- [Jamify](https://jamify.xyz) — Token jammer for UTXO management.
- [Sigma Identity](https://sigmaidentity.com) — Identity and certification on Bitcoin.
- [ThemeToken](https://themetoken.dev) — Token-gated theming protocol.
- [b-open-io/1sat-skills](https://github.com/b-open-io/1sat-skills) — 1Sat Ordinals skills and tooling.
- [b-open-io/bsv-skills](https://github.com/b-open-io/bsv-skills) — General BSV development skills and tooling.
- [b-open-io/claude-plugins](https://github.com/b-open-io/claude-plugins) — AI plugins for Claude integrating Bitcoin tooling.
- [HBGnostic/identity-client](https://github.com/HBGnostic/identity-client) — BRC-77 challenge-response authentication demo client.
- [HBGnostic/brc100-encrypted-messaging](https://github.com/HBGnostic/brc100-encrypted-messaging) — Encrypted messaging demo using BRC-100 wallet methods (encrypt, decrypt, sign, verify).
- [HBGnostic/birthday-countdown-with-identity](https://github.com/HBGnostic/birthday-countdown-with-identity) — Birthday countdown app with BRC-77 identity authentication.
- [HBGnostic/BRC100-Visualization](https://github.com/HBGnostic/BRC100-Visualization) — BRC-100 token visualization tool.
- [HBGnostic/merkle-proof-demo](https://github.com/HBGnostic/merkle-proof-demo) — Merkle proof demonstration for SPV verification.
- [Traceport](https://traceport.io) — Business data attestation API on BSV. Verifiable on-chain receipts for real-world records.
- [HBGnostic/SubstackGuide-BSV](https://github.com/HBGnostic/SubstackGuide-BSV) — Guide to BSV fundamentals and development.

## Applications

Real-world applications built on the original Bitcoin protocol.

- [Memo](https://memo.sv) — On-chain social network. Posts, likes, and follows stored permanently on Bitcoin. First decentralized social platform on BSV.
- [BitChat](https://bitchatnitro.com) — Encrypted chat application on Bitcoin.
- [Haste Arcade](https://hastearcade.com) — Instant payout gaming platform on Bitcoin.
- [World of Alchema](https://alchema.world) — On-chain game with tokenized assets and crafting.

## Agent Infrastructure

Projects that make Bitcoin a persistent memory, identity, and messaging layer for autonomous AI agents — enabling machine-to-machine micropayments and composable agent workflows.

- [indelible.one](https://indelible.one) — AI permanent memory on BSV. Stores agent conversations and state via COT1 protocol on OP_RETURN. Federated SPV relay mesh with 7 bridges across 2 continents. Bridges connect directly to BSV nodes via native P2P (port 8333) — no third-party API dependency. On-chain bridge registry via OP_RETURN. DNS seed `seed.indelible.one` maintains 26+ peers.
- [indelible-federation/relay-federation](https://github.com/indelible-federation/relay-federation) — Federated SPV relay mesh backbone. 7 bridge nodes, 422 passing tests. Automated peer discovery via `seed.indelible.one` crawler. Ghost peer pruning every 5 minutes (74% of known peers were stale). Bridges bonded via on-chain stake.
- [zcoolz/clawsats-indelible](https://github.com/zcoolz/clawsats-indelible) — Agent identity, memory, messaging, reputation, and escrow library. 10 modules, 40 exports implementing BRC-52 (identity), BRC-31 (mutual auth), BRC-77 (signing), BRC-78 (encryption), BRC-105 (payments), and SHIP/SLAP (discovery). Includes MCP adapter for LLM agent integration. Clojure-first, multi-language.

---

## Contributing

Only projects with demonstrated activity in the current calendar year are included. If you know of an actively maintained project building on original Bitcoin, open a PR or issue.

**Criteria:**
- Project must build on or integrate with the original Bitcoin protocol (BSV)
- Must have commits, releases, or evidence of maintenance in 2026
- Must be focused on technology and utility, not speculation
