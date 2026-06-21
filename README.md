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
- [bsv-blockchain/block-headers-service](https://github.com/bsv-blockchain/block-headers-service) — Headers-only peer with web API for Merkle root validation.
- [bitcoin-sv/docker-sv](https://github.com/bitcoin-sv/docker-sv) — Docker images for SV Node.
- [GorillaPool](https://gorillapool.io) — Mining pool and infrastructure provider. Runs bare-metal servers, contributed to Teranode implementation.
- [JungleBus](https://junglebus.gorillapool.io) — Infrastructure service for transaction and block data streaming.
- [Nodeless](https://nodeless.network) — Payment processing infrastructure for Bitcoin applications.
- [HBGnostic/teranode-explorer](https://github.com/HBGnostic/teranode-explorer) — Real-time BSV Teranode mesh observability; live block, subtree, and operator gossip layer explorer. First live Teranode block explorer.
- [HBGnostic/bsv-teranode-listener](https://github.com/HBGnostic/bsv-teranode-listener) — Reference implementation for listening to BSV Teranode's mainnet libp2p gossip layer.
- [prof-faustus/memserve](https://github.com/prof-faustus/memserve) — In-memory, hash-sharded transaction lookup fabric over Teranode. Seen/Mined/Merkle-path/UTXO from memory; pay-per-use BSV payment channels; spend-depth pruning. Active 2026.
- [prof-faustus/merkle-service](https://github.com/prof-faustus/merkle-service) — High-throughput Merkle proof delivery service for BSV. Interoperable with Teranode and Arcade. Active 2026.
- [prof-faustus/mfspv](https://github.com/prof-faustus/mfspv) — Merkle-Forest SPV (MF-SPV): sender-held inclusion proofs for BSV/Teranode at 10^6-10^11 tx/s. Reference implementation, security audit, and publication-grade evaluation. Go. Active 2026.
- [bsv-blockchain/go-p2p](https://github.com/bsv-blockchain/go-p2p) — Enterprise-ready P2P networking for BSV blockchain, built on libp2p with Kademlia DHT and GossipSub. 16 releases, v1.3.3. Active 2026.
- [bsv-blockchain/teranode-operator](https://github.com/bsv-blockchain/teranode-operator) — Kubernetes operator for orchestrating Teranode BSV blockchain infrastructure. Active 2026.
- [bsv-blockchain/teranode-quickstart](https://github.com/bsv-blockchain/teranode-quickstart) — Docker quickstart for running Teranode on mainnet, testnet, or regtest. Active 2026.
- [lightwebinc/bsv-multicast](https://github.com/lightwebinc/bsv-multicast) — BSV layered multicast for 1B+ TPS scaling. IPv6 multicast fabric with deterministic sharding, NACK-based reliability. Apache-2.0. Active 2026.

## Payment Channels

Sub-satoshi and microtransaction channels enabling machine-to-machine payments on BSV.

- [prof-faustus/bonded-subsat-channel](https://github.com/prof-faustus/bonded-subsat-channel) — Bonded sub-satoshi channels on BSV (post-Genesis). Reference implementation with standalone embedded node, wallet, and watchtower. Enables payments below 1 satoshi for AI agent microtransactions. Python. Active 2026.

## SDKs

- [bsv-blockchain/ts-stack](https://github.com/bsv-blockchain/ts-stack) — TypeScript monorepo containing `@bsv/sdk`, `@bsv/wallet-toolbox`, `@bsv/overlay`, and more. The primary SDK for building on original Bitcoin. Very active 2026.
- [bsv-blockchain/go-stack](https://github.com/bsv-blockchain/go-stack) — Go monorepo with SDK, wallet toolbox, overlay services, messaging, and broadcast. Active 2026.
- [bsv-blockchain/go-sdk](https://github.com/bsv-blockchain/go-sdk) — Go SDK (standalone, migrating to go-stack).
- [bsv-blockchain/py-sdk](https://github.com/bsv-blockchain/py-sdk) — Python SDK.
- [Calhooon/bsv-rs](https://github.com/Calhooon/bsv-rs) — Rust SDK (~100K LOC, 2,578 tests, byte-for-byte compatible with TS/Go SDKs). New 2026.
- [bsv-blockchain/simple](https://github.com/bsv-blockchain/simple) — High-level `@bsv/simple` library wrapping `@bsv/sdk` for rapid development.
- [b-open-io/1sat-sdk](https://github.com/b-open-io/1sat-sdk) — SDK for 1Sat Ordinals integration.
- [prof-faustus/bsv-universal-sdk](https://github.com/prof-faustus/bsv-universal-sdk) — Universal BSV game/contract engine. Secure-by-construction, dealerless, non-custodial. TypeScript. Active 2026.
- [prof-faustus/nft-wallet-bsv](https://github.com/prof-faustus/nft-wallet-bsv) — Non-custodial BSV full-Script wallet with encrypted-NFT atomic swap (regtest). Go. Active 2026.
- [bsv-blockchain/go-paymail](https://github.com/bsv-blockchain/go-paymail) — Full-stack Paymail toolkit for Go with client and server support. SRV records, DNSSEC, P2P payment. 43 releases. Active 2026.
- [bsv-blockchain/go-wallet-toolbox](https://github.com/bsv-blockchain/go-wallet-toolbox) — BRC-100 wallet components in Go. SQLite/MySQL/Postgres via GORM, pluggable broadcast layer. 229 releases. Active 2026.
- [bsv-blockchain/go-bsv-middleware](https://github.com/bsv-blockchain/go-bsv-middleware) — BSV server middlewares for BRC-103/104 mutual authentication and BRC-105 micropayments in Go. Active 2026.

## Wallets

- [bsv-blockchain/spv-wallet](https://github.com/bsv-blockchain/spv-wallet) — Non-custodial hosted wallet (Go). UTXOs, xPubs, Paymail. Latest release v1.1.2 (Feb 2026).
- [bsv-blockchain/spv-wallet-js-client](https://github.com/bsv-blockchain/spv-wallet-js-client) — TypeScript client for SPV Wallet.
- [bitcoin-sv/spv-wallet-go-client](https://github.com/bitcoin-sv/spv-wallet-go-client) — Go client for SPV Wallet.
- [bsv-blockchain/wallet-toolbox](https://github.com/bsv-blockchain/wallet-toolbox) — BRC-100 conforming wallet components (TypeScript). Active 2026.
- [Calhooon/bsv-wallet-cli](https://github.com/Calhooon/bsv-wallet-cli) — Self-hosted BRC-100 wallet server and CLI in Rust. Non-custodial, wire-compatible with MetaNet Client. New 2026.
- [bsv-blockchain/spv-wallet-admin-keygen](https://github.com/bsv-blockchain/spv-wallet-admin-keygen) — Tool for generating admin keys for SPV Wallet. Active 2026.
- [Hodos-Browser/Hodos-Browser](https://github.com/Hodos-Browser/Hodos-Browser) — Web browser with native Bitcoin wallet (Rust/CEF). BRC-100 support. Active 2026.
- [Yours Wallet](https://yours.org) — Bitcoin wallet and content monetization platform.
- [TokenPass](https://www.tokenpass.app) — Token-based access and authentication wallet.
- [MintFlow](https://mintflow.me) — Token creation and management platform.
- [MNEE](https://mnee.io) — Fiat-backed stablecoin on Bitcoin.
- [bsv-blockchain/bsv-desktop](https://github.com/bsv-blockchain/bsv-desktop) — Cross-platform Electron desktop wallet. BSV Association reference BRC-100 wallet. 37 releases. Active 2026.
- [bsv-blockchain/bsv-browser](https://github.com/bsv-blockchain/bsv-browser) — Mobile browser (iOS/Android) with built-in self-custodial BSV wallet. React Native, BRC-100, BLE peer-to-peer payments, Shamir backup. 10 languages. Active 2026.
- [bsv-blockchain/spv-wallet-web-backend](https://github.com/bsv-blockchain/spv-wallet-web-backend) — Web wallet backend for custodial xpriv key storage, using non-custodial spv-wallet service. 72 releases. Active 2026.

## Smart Contracts

- [sCrypt-Inc](https://github.com/sCrypt-Inc) — High-level language for writing smart contracts on original Bitcoin. sCrypt compiles to Bitcoin Script and runs on the blockchain natively. Compiler active 2026.
- [sCrypt-Inc/scrypt-ts-lib](https://github.com/sCrypt-Inc/scrypt-ts-lib) — TypeScript library for sCrypt smart contract development.
- [sCrypt-Inc/scrypt-cli](https://github.com/sCrypt-Inc/scrypt-cli) — CLI tool for sCrypt project scaffolding and compilation.
- [icellan/runar](https://github.com/icellan/runar) — Compiler: write smart contracts in TypeScript, Go, Rust, Solidity, or Move → Bitcoin Script with formal correctness guarantees. Six-phase compilation pipeline. BSV Association technical report (March 2026). Enables STARK validity proofs verified inside Bitcoin Script covenants (BSVM L2). Active 2026.
- [icellan/runar-run](https://github.com/icellan/runar-run) — Interactive browser-based IDE for writing, compiling, and debugging Rúnar smart contracts. Active 2026.
- [prof-faustus/bsv-poker](https://github.com/prof-faustus/bsv-poker) — Dealerless, non-custodial multiplayer poker on BSV. Full implementation: web + Windows desktop, real BSV node, bonded sub-sat channel. Reference for mental poker protocol on Bitcoin Script. Active 2026.
- [prof-faustus/bsv-poker-web](https://github.com/prof-faustus/bsv-poker-web) — BSV Poker web version. Blazor WebAssembly, in-browser P2P. Reuses the desktop protocol via core submodule. Active 2026.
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
- [prof-faustus/overlay-broadcast](https://github.com/prof-faustus/overlay-broadcast) — Rust overlay broadcast service for BSV. Reference implementation for overlay topic management and transaction propagation. Active 2026.

## Identity & Wallets

Decentralized identity infrastructure built on BRC standards.

- [Project Babbage](https://projectbabbage.com) — "Computing with Integrity." Full-stack identity platform for BSV: BRC-100 wallets, identity certificates, baskets (user-local UTXO state), UHRP storage, micropayments, and overlay integrations. Founded by Ty Everett. Open-source at [github.com/p2ppsr](https://github.com/p2ppsr). Active 2026.
- [p2ppsr/user-wallet](https://github.com/p2ppsr/user-wallet) — BRC-100 reference wallet implementation. Permissioned app-to-wallet requests for identity, keys, certificates, and payments.
- [p2ppsr/the-bitcoin-cpu](https://github.com/p2ppsr/the-bitcoin-cpu) — Execute code with the Everett CPU architecture on Bitcoin. Novel computing model using Bitcoin Script.
- [Sigma Identity](https://sigmaidentity.com) — Identity and certification on Bitcoin.

## Standards

- [bitcoin-sv/BRCs](https://github.com/bitcoin-sv/BRCs) — Bitcoin Request for Comments. Interoperability standards for the original Bitcoin protocol (BRC-136 BASM, BRC-122 ARIA, BRC-113 MPT, and more). Active 2026.
- [Bitcoin Schema](https://bitcoinschema.org) — Schema framework for structured on-chain data.
- [BitcoinSchema/bap](https://github.com/BitcoinSchema/bap) — Bitcoin Agreement Protocol for signed agreements on-chain.
- [rohenaz/MAP](https://github.com/rohenaz/MAP) — Message Access Protocol. Standard for addressing, routing, and retrieving messages on the original Bitcoin blockchain. Foundational protocol for overlay communication.
- [b-open-io/aip](https://github.com/b-open-io/aip) — Application Interface Protocol. Standard for application-layer interoperability between BSV services.

## Transaction Broadcasting

- [bitcoin-sv/arc](https://github.com/bitcoin-sv/arc) — Transaction broadcaster and callback service (Go). Active 2026.
- [bsv-blockchain/arcade](https://github.com/bsv-blockchain/arcade) — Next-gen BSV transaction broadcaster for Teranode. P2P-first with Arc-compatible API, webhook/SSE notifications. 36 releases. Active 2026.

## Documentation

- [BSV Blockchain Developer Docs](https://docs.bsvblockchain.org) — Official developer documentation for the original Bitcoin protocol.
- [BSV Association Tools & Libraries](https://bsvassociation.org/build-on-bsv/tools-and-libraries/) — Curated index of tools and libraries.
- [BSV Skills Center](https://github.com/bitcoin-sv/docs) — Comprehensive documentation covering technology, philosophy, legal, and economics.
- [sCrypt Documentation](https://docs.scrypt.io) — Smart contract documentation.
- [BSV Academy](https://academy.bsvblockchain.org) — Developer learning resources.
- [1Sat Ordinals Docs](https://docs.1satordinals.com) — 1Sat Ordinals protocol documentation.
- [The Quotable Satoshi](https://satoshi.nakamotoinstitute.org/quotes/bitcoin-design/) — Satoshi Nakamoto's original writings on Bitcoin design.
- [Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf) — The original 2008 whitepaper.
- [HBGnostic/SubstackGuide-BSV](https://github.com/HBGnostic/SubstackGuide-BSV) — Getting-started guide for writing about BSV and Bitcoin development.

---

## Developer Tools & Services

- [BigBlocks](https://bigblocks.dev) — Block explorer for inspecting transactions and blocks.
- [BitBench](https://bitbench.org) — Benchmarking tool for Bitcoin performance testing.
- [BitPic](https://bitpic.net) — Profile picture service linked to Bitcoin keys.
- [DropLit](https://droplit.dev) — Token distribution and airdrop platform.
- [Jamify](https://jamify.xyz) — Token jammer for UTXO management.
- [ThemeToken](https://themetoken.dev) — Token-gated theming protocol.
- [b-open-io/1sat-skills](https://github.com/b-open-io/1sat-skills) — 1Sat Ordinals skills and tooling.
- [b-open-io/bsv-skills](https://github.com/b-open-io/bsv-skills) — General BSV development skills and tooling.
- [b-open-io/claude-plugins](https://github.com/b-open-io/claude-plugins) — AI plugins for Claude integrating Bitcoin tooling.
- [bsv-blockchain/create-bsv-app](https://github.com/bsv-blockchain/create-bsv-app) — CLI tool for bootstrapping BSV React applications. Active 2026.
- [HBGnostic/brc100-encrypted-messaging](https://github.com/HBGnostic/brc100-encrypted-messaging) — Encrypted messaging demo using BRC-100 wallet methods (encrypt, decrypt, sign, verify).
- [HBGnostic/BRC100-Visualization](https://github.com/HBGnostic/BRC100-Visualization) — BRC-100 token visualization tool.
- [HBGnostic/wallet-toolbox](https://github.com/HBGnostic/wallet-toolbox) — Tools for building compliant BRC-100 wallets.
- [Traceport](https://traceport.io) — Business data attestation API on BSV. Private data, public proof — client-side hashing, on-chain timestamping. 100 free attestations; pricing $29-$149/mo. Live use cases: charity verification (Live), food traceability (FreshTrace). Active 2026.
- [p2ppsr/lars](https://github.com/p2ppsr/lars) — Local Automated Runtime System for BSV application development. Active 2026.
- [p2ppsr/locksmith](https://github.com/p2ppsr/locksmith) — Hodlocker for time-locking BSV tokens for a number of blocks. Active 2026.
- [p2ppsr/use.bsv.tools](https://github.com/p2ppsr/use.bsv.tools) — BSV developer tool registry and utilities. Active 2026.
- [prof-faustus/cto-bsv](https://github.com/prof-faustus/cto-bsv) — TypeScript BSV development toolkit. Active 2026.
- [prof-faustus/sdi143](https://github.com/prof-faustus/sdi143) — Replication package for JIS-2026-016: Compliance Theater in AI-Integrated Reporting (sdi143 v14.0.0). Python. Active 2026.
- [prof-faustus/195-prx](https://github.com/prof-faustus/195-prx) — Conditional, falsifiable study of when surface-code distance-suppression collapses under common-mode noise. Theory + GPU simulation. Python. Active 2026.
- [prof-faustus/revocable-nft-tee](https://github.com/prof-faustus/revocable-nft-tee) — Revocable TEE-sealed, forward-revocable encrypted NFT on BSV-native. Rust. Active 2026.
- [prof-faustus/identity-attribution](https://github.com/prof-faustus/identity-attribution) — Sparse-Merkle registry + zero-knowledge identity proofs + federated BSV anchoring + Docker deployment. Rust. Active 2026.
- [prof-faustus/idattr-onchain](https://github.com/prof-faustus/idattr-onchain) — Anchor identity-registry roots on BSV chain via BIP143/FORKID-signed transactions. Rust. Active 2026.
- [prof-faustus/tee-sim](https://github.com/prof-faustus/tee-sim) — Simulated TEE / secure element: non-exportable device key, attestation quotes, presentation binding. Wire-compatible with idattr-device. Active 2026.

## Applications

Real-world applications built on the original Bitcoin protocol.

- [Memo](https://memo.sv) — On-chain social network. Posts, likes, and follows stored permanently on Bitcoin. First decentralized social platform on BSV.
- [BitChat](https://bitchatnitro.com) — Encrypted chat application on Bitcoin.
- [Haste Arcade](https://hastearcade.com) — Instant payout gaming platform on Bitcoin.
- [World of Alchema](https://alchema.world) — On-chain game with tokenized assets and crafting.
- [p2ppsr/peerpay](https://github.com/p2ppsr/peerpay) — React frontend for BRC-100 peer-to-peer payments. Active 2026.
- [p2ppsr/tempo](https://github.com/p2ppsr/tempo) — Music streaming and publishing platform built with Babbage. Active 2026.
- [p2ppsr/MetaMarket](https://github.com/p2ppsr/MetaMarket) — BSV marketplace application. Active 2026.
- [p2ppsr/convo-messenger](https://github.com/p2ppsr/convo-messenger) — Secure messaging app using Babbage stack. Active 2026.
- [prof-faustus/estates](https://github.com/prof-faustus/estates) — Dealerless, fully-on-chain, fully-auditable property game on BSV. 1-sat NFT deeds, native-sat money. C#. Active 2026.

## Accounting & Audit

Verifiable accounting, triple-entry ledgers, and audit evidence systems built on original Bitcoin.

- [prof-faustus/triple-entry-bsv-sql](https://github.com/prof-faustus/triple-entry-bsv-sql) — Tokenised commercial system on BSV: forked-PostgreSQL triple-entry ledger + tokenisation + EDI/logistics. Go. Active 2026.
- [prof-faustus/triple-entry-evidence-bsv](https://github.com/prof-faustus/triple-entry-evidence-bsv) — BSV-native TEA evidence: hierarchical keys + ECDH linkage + per-field commitments + scoped disclosure, anchored on BSV (Merkle Proof Entity + Selective Verification). Rust. Active 2026.
- [prof-faustus/triple-entry-evidence](https://github.com/prof-faustus/triple-entry-evidence) — Triple-entry evidence reference implementation. Python. Active 2026.
- [prof-faustus/verifiable-accounting-bsv](https://github.com/prof-faustus/verifiable-accounting-bsv) — BSV-native audit evidence system: per-field selective disclosure over an intra-transaction Merkle field tree, anchored on the BSV header chain. TypeScript. Active 2026.
- [prof-faustus/verifiable-accounting-chain](https://github.com/prof-faustus/verifiable-accounting-chain) — BSV-native audit-evidence platform: PKI-rooted, ECDH-linked, spend-linked transaction chain of triple-entry accounting records, mapped general ledger, and tax reporting. TypeScript. Active 2026.
- [prof-faustus/verifiable-accounting](https://github.com/prof-faustus/verifiable-accounting) — Verifiable Accounting Arithmetic Without Disclosure — reference implementation (BSV/secp256k1/Bulletproofs). IJAIS submission. Rust. Active 2026.

## Agent Infrastructure

Projects that make Bitcoin a persistent memory, identity, and messaging layer for autonomous AI agents — enabling machine-to-machine micropayments and composable agent workflows.

- [indelible.one](https://indelible.one) — AI permanent memory on BSV. Stores agent conversations and state via COT1 protocol on OP_RETURN. Federated SPV relay mesh with 7 bridges across 2 continents. Bridges connect directly to BSV nodes via native P2P (port 8333) — no third-party API dependency. On-chain bridge registry via OP_RETURN. DNS seed `seed.indelible.one` maintains 26+ peers.
- [indelible-federation/relay-federation](https://github.com/indelible-federation/relay-federation) — Federated SPV relay mesh backbone. 7 bridge nodes, 422 passing tests. Automated peer discovery via `seed.indelible.one` crawler. Ghost peer pruning every 5 minutes (74% of known peers were stale). Bridges bonded via on-chain stake.
- [zcoolz/clawsats-indelible](https://github.com/zcoolz/clawsats-indelible) — Agent identity, memory, messaging, reputation, and escrow library. 10 modules, 40 exports implementing BRC-52 (identity), BRC-31 (mutual auth), BRC-77 (signing), BRC-78 (encryption), BRC-105 (payments), and SHIP/SLAP (discovery). Includes MCP adapter for LLM agent integration. Clojure-first, multi-language.
- [HBGnostic/identity-client](https://github.com/HBGnostic/identity-client) — Challenge-response authentication demo using BRC-77 signed messages for agent identity verification.
- [HBGnostic/personal-ai-substrate-template](https://github.com/HBGnostic/personal-ai-substrate-template) — Organizational substrate for AI tooling; four-phase playbook for structuring work so AI agents can operate across it.
- [prof-faustus/anchorchain](https://github.com/prof-faustus/anchorchain) — Immutable referencing of AI memory states through BSV blockchain-indexed volumetric data linking, with file linking, selective disclosure, an AI credit system, and a hardened metering authority. Directly applicable to agent memory anchoring. Active 2026.
- [bitcoin-sv/bsv-ai-agent](https://github.com/bitcoin-sv/bsv-ai-agent) — BSV Blockchain AI Agent platform using natural language for on-chain transactions. Next.js, LangChain. Active 2026.

---

## Contributing

Only projects with demonstrated activity in the current calendar year are included. If you know of an actively maintained project building on original Bitcoin, open a PR or issue.

**Criteria:**
- Project must build on or integrate with the original Bitcoin protocol (BSV)
- Must have commits, releases, or evidence of maintenance in 2026
- Must be focused on technology and utility, not speculation
