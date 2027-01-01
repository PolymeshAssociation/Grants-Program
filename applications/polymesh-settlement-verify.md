# Polymesh Association Grant Proposal

- **Project Name:** Polymesh Settlement Evidence Verifier (`polymesh-settlement-verify`)
- **Team Name:** Blockwave Labs Co., Ltd.
- **Payment Address:** To be added before approval. No POLYX address has been generated for this application yet; a Polymesh (POLYX) payment address will be written into this field on the pull request before the application is marked ready for review. Currency: POLYX.
- **Level:** 2

## Project Overview :page_facing_up:

This is a new application, not a response to an open RFP and not a follow-up to an earlier grant. It is adjacent to, but does not implement, the open "Double Entry Accounting Style Export" RFP (see Ecosystem Fit).

### Overview

- **Project Name:** Polymesh Settlement Evidence Verifier — offline verification of Polymesh settlement instructions and off-chain settlement receipts.
- **Brief description:** An Apache-2.0 Node.js library and CLI that verifies, without a node, wallet, key or network, (1) whether a Polymesh off-chain settlement receipt is the exact chain-scoped message the runtime validates, signed by the signer it names, and (2) whether a block-pinned evidence bundle of a settlement instruction — venue signers, status, legs, affirmations, events, receipts and receipt-use observations — supports a settled outcome. Every result is a deterministic verdict with closed reason codes; missing proof is `NOT_EVALUABLE`, never a pass.
- **How it relates to and integrates into Polymesh ecosystem:** It uses Polymesh's own public data model (SubQuery GraphQL entities and REST API resources), Polymesh's own off-chain receipt format, and the Polymesh development stack for end-to-end fixtures. It adds no chain features, submits no transactions and changes no runtime: it is a read-only verification tool that turns Polymesh settlement data into a receipt any counterparty, auditor or reporting system can check offline.
- **Why the team is interested:** Blockwave Labs builds an open verification layer for payments. Our Apache-2.0 core `@softledgers/verify` v0.4.0 already implements offline, dependency-free verification for agent payments (x402, MPP, WIMSE, CFRG ML-DSA, block-pinned state, a settlement asset guard and `CrossChainReceiptV1`). Polymesh's off-chain settlement receipts are a real, deployed use of signed off-chain payment evidence inside a regulated-asset settlement engine, and as far as we could determine from public sources on 1 January 2027 there is no independent offline verifier for them. A second, independent implementation of the receipt rules that any venue, issuer or auditor can run is a public good that fits our layer directly.

### Project Details

**No user interface.** The project is a library, a CLI and a JSON vector suite. No web UI, wallet, dashboard or smart contract is in scope; accordingly there are no UI mockups.

**What gets verified.**

#### 1. One off-chain settlement receipt

Polymesh's settlement engine lets an instruction carry _off-chain legs_ (fiat bank transfer, physical delivery, or a transfer on another chain). Each off-chain leg must be affirmed with a receipt signed by a venue signer. The chain reconstructs the signed message from the receipt fields and the instruction leg and verifies it in `settlement::affirm_with_receipts`. The signed bytes are the SCALE-encoded `ChainScopedMessage` wrapping a `Receipt`, framed by the ASCII markers `<Bytes>` and `</Bytes>`:

```text
<Bytes> || SCALE(
  ChainScopedMessage {
    genesis_hash: H256,                 // 32 bytes; chain-scopes the signature to one Polymesh network
    nonce_or_id: u64,                   // receipt uid, little-endian
    label: &[u8],                       // SCALE compact length + "Polymesh Settlement Receipt"
    expires_at: Moment,                 // u64 unix seconds, little-endian
    message: Receipt {
      instruction_id: u64,              // little-endian
      leg_id: u64,                      // little-endian
      sender_identity: IdentityId,      // 32 bytes
      receiver_identity: IdentityId,    // 32 bytes
      ticker: Ticker,                   // 12 bytes (TICKER_LEN = 12)
      amount: Balance,                  // u128, little-endian
    }
  }
) || </Bytes>
```

The layout above is taken from the Polymesh runtime (`primitives/src/crypto.rs`: `ChainScopedMessage`, `SETTLEMENT_RECEIPT_LABEL`, `BytesWrapped`; `primitives/src/settlement.rs`: `Receipt`, `ReceiptDetails`), summarised in `docs/spec/10-settlement.md` section 5, and is the same byte string the official SDK helper `Instruction.generateOffChainAffirmationReceipt` in `polymesh-sdk` produces.

The rule table the verifier implements records the conditions the chain checks when a receipt is claimed, as documented in the specification and SDK:

- the receipt's `instruction_id` matches the instruction, the leg exists and is `OffChain` and pending, and one receipt is used per leg;
- the `(signer, uid)` pair is unique — the chain records it in `settlement::ReceiptsUsed` and refuses replays (`DuplicateReceiptUid`, `ReceiptAlreadyClaimed`);
- the signer is in the venue's signer set at claim time (`VenueSigners`, `UnauthorizedSigner`), and an instruction with an off-chain leg must have a venue;
- the message is chain-scoped by `genesis_hash`, labelled `Polymesh Settlement Receipt`, and expires: `expires_at` must still be in the future when the chain checks it;
- the signature scheme is one the SDK exposes for a signer (`Sr25519`, `Ed25519`, `Ecdsa`).

`verifyReceipt` reports `VALID` (the signature verifies over the reconstructed bytes for this leg and the rule table's conditions hold for the supplied context), `INVALID` with a reason code, or `NOT_EVALUABLE` when the input or environment lacks something needed to decide (a missing signer key, no signature backend for the scheme, a missing field). A verified receipt proves that the signer attested to these exact fields on this chain. It does **not** prove that the off-chain transfer happened in the real world: Polymesh's documentation states that the receipt "is not a cryptographic proof of the transfer itself" but a trusted party's confirmation, and the verifier's documentation repeats that limit.

#### 2. One block-pinned settlement evidence bundle

The second object is a JSON bundle, `PolymeshSettlementEvidenceV1`, assembled from captured Polymesh data (SubQuery GraphQL responses and/or REST API responses) together with one block anchor. The verifier checks:

- **Anchor pinning:** every read is pinned to the same `blockNumber` and `blockHash`. A missing anchor, mixed anchors, or a block reference inconsistent with the instruction's `updatedBlock` yields `NOT_EVALUABLE` (`ANCHOR_UNPINNED`, `ANCHOR_MISMATCH`, `ANCHOR_NOT_FINAL`).
- **Venue signer authorisation at claim time:** the signer must be in the venue's signer set observed at the block where the receipt was submitted or claimed. A later signer change does not retroactively invalidate a receipt that was valid when claimed; a missing venue or signer list is `NOT_EVALUABLE`, a signer outside the set is `INVALID`.
- **Receipt use:** the chain key is `(signer, uid)`. An observation showing the same key bound to another instruction or leg is `INVALID` (`RECEIPT_UID_REUSED`); no observation for the key is `NOT_EVALUABLE` (`RECEIPT_USE_UNOBSERVED`); the same key on the same instruction and leg is accepted.
- **Receipt expiry:** `expires_at` must be later than the timestamp of the claim block when that timestamp is supplied; otherwise `NOT_EVALUABLE` (`CLAIM_TIME_UNPINNED`) or `INVALID` (`RECEIPT_EXPIRED`).
- **Instruction state machine:** `Executed` with an `InstructionExecuted` event at the anchor gives a candidate `SETTLED`; `Created` or `Locked` with outstanding items is `HOLD`; `Rejected` is `FAILED`; `Failed` with the chain's failure reason is `FAILED`.
- **Completeness:** every required party affirmation (or automatic affirmation) is present; mediator affirmations required by the instruction are present; every off-chain leg is covered by one receipt that passes the receipt checks above; every leg's data matches its receipt (instruction id, leg id, sender and receiver DIDs, ticker, amount); and the event list covers the affirmation and claim events the bundle relies on.

The output is `PolymeshInstructionVerdictV1` with verdict `SETTLED`, `HOLD`, `FAILED` or `NOT_EVALUABLE`, per-leg detail and closed reason codes. Precedence is fixed: evidence-integrity problems (unpinned or inconsistent anchor, malformed bundle) produce `NOT_EVALUABLE` before any outcome is claimed; a rejected or failed instruction is `FAILED`; any missing requirement produces `HOLD`; only a complete, consistent, executed instruction is `SETTLED`.

#### Data models

All shapes ship as JSON Schema files under `schemas/` and as TypeScript declarations. Field names follow the Polymesh SubQuery schema so a bundle can be read side by side with the indexer.

**`PolymeshOffChainReceiptV1`** (input to `verifyReceipt`)

| Field | Type | Meaning |
| --- | --- | --- |
| `uid` | string (base-10 u64) | Receipt number chosen by the signer; the chain key is `(signer, uid)` (`settlement::ReceiptsUsed`). |
| `legId` | string (base-10 u64) | Index of the off-chain leg inside the instruction. |
| `signer` | string | SS58 account address, or 32-byte public key hex, of the signer. |
| `scheme` | `"Sr25519"` \| `"Ed25519"` \| `"Ecdsa"` | Scheme, matching `SignerKeyRingType` in `polymesh-sdk`. |
| `signature` | `0x` hex string | Signature over the wrapped payload. |
| `expiresAt` | string (base-10 unix seconds) | Moment after which the receipt cannot be claimed; signed as `ChainScopedMessage.expires_at`. |
| `metadata` | string, optional | Signer-attached metadata; not part of the signed message. |

**`PolymeshReceiptContextV1`** (the leg and chain context supplied beside the receipt)

| Field | Type | Meaning |
| --- | --- | --- |
| `genesisHash` | `0x` + 64 hex | Genesis hash of the Polymesh network the receipt is for. |
| `label` | string | Must equal `"Polymesh Settlement Receipt"` (runtime constant `SETTLEMENT_RECEIPT_LABEL`). |
| `instructionId` | string (base-10 u64) | The instruction the receipt is for. |
| `senderDid` | string | Sender identity of the off-chain leg (32-byte `IdentityId`). |
| `receiverDid` | string | Receiver identity of the off-chain leg (32-byte `IdentityId`). |
| `ticker` | string | Ticker of the asset of the off-chain leg (12 bytes). |
| `amount` | string (base-10 u128) | Amount of the off-chain leg in base units. |

**`PolymeshSettlementEvidenceV1`** (input to `verifyInstruction`)

| Field | Type | Source and meaning |
| --- | --- | --- |
| `schemaVersion` | string | `"polymesh.settlement-evidence.v1"`. |
| `anchor` | object | `{blockNumber, blockHash, datetime}` — the single block every read is pinned to. |
| `provenance` | array | `{source: "subquery" \| "rest-api", queryOrPath, capturedAt}` for each captured response. |
| `venue` | object | `{id, signers[]}` — SubQuery `Venue` (`signers` is `[String!]!`). |
| `instruction` | object | `{id, venueId, status, type, endBlock, endAfterBlock, tradeDate, valueDate, memo, mediators[], failureReason, createdBlock, updatedBlock}` — SubQuery `Instruction`; status one of `Created`, `Executed`, `Rejected`, `Failed`, `Locked`; type one of `SettleOnAffirmation`, `SettleOnBlock`, `SettleManual`, `SettleAfterLock`. |
| `legs` | array | SubQuery `Leg`: `legIndex`, `legType` (`Fungible`, `NonFungible`, `OffChain`), `assetId`, `ticker`, `from`, `fromAccount`, `fromPortfolio`, `to`, `toAccount`, `toPortfolio`, `amount`, `nftIds[]`, `offChainReceipts[]`. |
| `affirmations` | array | SubQuery `InstructionAffirmation`: `identity`, `account`, `portfolios[]`, `isMediator`, `isAutomaticallyAffirmed`, `status`, `offChainReceiptId`, `expiry`. |
| `events` | array | SubQuery `InstructionEvent`: `event`, `eventIdx`, `identity`, `offChainReceiptId`, `createdBlock`. |
| `receipts` | array | `PolymeshOffChainReceiptV1` objects, each with the block at which it was submitted or claimed and the claim block timestamp. |
| `receiptUseObservations` | array or `null` | Observed uses of `(signer, uid)`: `{uid, signer, instructionId, legId, blockNumber}`. `null` yields `NOT_EVALUABLE` (`RECEIPT_USE_UNOBSERVED`). |

**Verdict outputs**

- `PolymeshReceiptVerdictV1`: `{schemaVersion, verdict: "VALID" | "INVALID" | "NOT_EVALUABLE", reasons: [codes], receipt: {uid, legId, signer, scheme}, payloadSha256, ruleTableVersion, ruleTableDigest, backendId}`.
- `PolymeshInstructionVerdictV1`: `{schemaVersion, verdict: "SETTLED" | "HOLD" | "FAILED" | "NOT_EVALUABLE", reasons: [codes], instruction: {id, status, type, venueId}, anchor: {blockNumber, blockHash}, legs: [...], receipts: [...], ruleTableVersion, ruleTableDigest}`.

**Closed reason codes (v1 rule tables).** Receipt level: `FIELD_MISSING`, `FIELD_UNKNOWN`, `UINT_RANGE`, `GENESIS_HASH_INVALID`, `LABEL_MISMATCH`, `PAYLOAD_FIELD_MISMATCH`, `SCHEME_UNSUPPORTED`, `SIGNATURE_MALFORMED`, `SIGNATURE_INVALID`, `SIGNER_KEY_UNAVAILABLE`, `SIGNATURE_BACKEND_UNAVAILABLE`. Instruction level: `ANCHOR_UNPINNED`, `ANCHOR_MISMATCH`, `ANCHOR_NOT_FINAL`, `VENUE_MISSING`, `SIGNER_LIST_MISSING`, `RECEIPT_SIGNER_UNAUTHORIZED`, `RECEIPT_UID_REUSED`, `RECEIPT_USE_UNOBSERVED`, `RECEIPT_EXPIRED`, `CLAIM_TIME_UNPINNED`, `AFFIRMATION_MISSING`, `OFFCHAIN_RECEIPT_MISSING`, `EXECUTION_PENDING`, `INSTRUCTION_REJECTED`, `INSTRUCTION_FAILED`, `LEG_MISMATCH`, `EXPECTATION_MISMATCH`. The delivered rule-table files are the single source of truth; a test asserts that every code has at least one vector.

#### Technology stack

- **Language and runtime:** JavaScript (ESM) on Node.js 20+, with TypeScript declaration files (`.d.ts`) for consumers. Tests use the built-in `node:test` runner and `node:assert`.
- **Runtime dependencies:** exactly one — our own Apache-2.0 core `@softledgers/verify`, pinned to the v0.4.0 commit `276aa41881b67f111af5716d83d87d798b4ce9a2` on GitHub (the package is not on the public npm registry as of 1 January 2027; it installs from the pinned Git commit, the pattern our `paychain-receipt-adapter` already uses). No other runtime dependency.
- **Optional peer:** `@polkadot/util-crypto` (Apache-2.0, v14 line) for Sr25519 verification only. Ed25519 and secp256k1 ECDSA use `node:crypto`. If no backend is available for a scheme, the verdict is `NOT_EVALUABLE`, never `VALID`.
- **Dev-only:** `polymesh-sdk` (Apache-2.0) generates reference payload fixtures in a cross-check script; it is not a runtime dependency.
- **Storage and network:** JSON files and JSON Schema only. No database, no server, no network call in any verification function.
- **Docker:** Node 20 slim image; `npm ci` at build time fetches the pinned core; every command runs offline at run time.

#### Architecture

```text
captured Polymesh data (read-only)
  REST API /settlements/ /venues/ /instructions/     SubQuery GraphQL
  Instruction, Leg, Venue, InstructionAffirmation,   OffChainReceipt,
  InstructionEvent, Block
        │  (offline capture; recorded in provenance[])
        ▼
PolymeshSettlementEvidenceV1  (JSON bundle + one block anchor)
        │
        ▼
polymesh-settlement-verify  —  Apache-2.0 · Node.js 20+ · offline · deterministic
  ├─ receipt-payload   rebuilds <Bytes> · SCALE(ChainScopedMessage) · </Bytes>
  ├─ signature         Ed25519 / ECDSA via node:crypto; Sr25519 via optional peer
  ├─ venue             signer authorised at claim block; (signer, uid) use
  ├─ instruction       state machine, affirmations, legs, events, anchor guard
  ├─ rules             versioned rule tables + ruleTableDigest
  └─ binding           CrossChainReceiptV1 + ERC-XXXX v3 VerdictReceipt shape
        │              (delegates generic primitives to @softledgers/verify v0.4.0)
        ▼
verdict JSON  (VALID/INVALID/NOT_EVALUABLE · SETTLED/HOLD/FAILED/NOT_EVALUABLE)
              + reason codes + payloadSha256 + rule table version and digest
```

#### CLI commands and results

Following the Grants Program's Development Tools guidance, the commands, parameters and results are:

| Command | Parameters | Result |
| --- | --- | --- |
| `polymesh-verify receipt` | `--receipt PATH`, `--context PATH`, `--backend auto\|node\|polkadot` (optional), `--format json` (optional) | Prints or writes a `PolymeshReceiptVerdictV1` JSON document. Exit code 0 `VALID`, 1 `INVALID`, 2 `NOT_EVALUABLE`. |
| `polymesh-verify instruction` | `--bundle PATH`, `--expect PATH` (optional expected instruction id, asset, amount, counterparties), `--format json` (optional) | Prints or writes a `PolymeshInstructionVerdictV1` JSON document. Exit code 0 `SETTLED`, 3 `HOLD`, 1 `FAILED`, 2 `NOT_EVALUABLE`. |
| `polymesh-verify bundle assemble` | `--instruction PATH`, `--venue PATH`, `--legs PATH` (optional), `--receipts PATH` (optional), `--affirmations PATH` (optional), `--events PATH` (optional), `--receipt-use PATH` (optional), `--anchor PATH`, `--out PATH` | Writes a `PolymeshSettlementEvidenceV1` JSON file from captured REST/GraphQL JSON without network access; prints the bundle SHA-256 and structural check result. Exit code 0 written, 2 structural or anchor error. |
| `polymesh-verify bind` | `--bundle PATH`, `--format cross-chain-receipt-v1\|verdict-receipt-v3`, `--out PATH` (optional) | Runs `instruction` internally and writes the bound receipt in the requested shape. Exit codes as `instruction`. |
| `polymesh-verify self-test` | `--format json` (optional) | Runs every vector in `vectors/manifest.json`; prints `vectors: N passed: N failed: 0` and the manifest SHA-256; exit code 0 when all pass. |

Every command is a pure function of its input files and the rule table: two runs on the same inputs give byte-identical JSON, and no command reads the clock except where a timestamp is supplied in the input.

#### Prior work that this project builds on

- **`@softledgers/verify` v0.4.0** — https://github.com/minikwave/softledger-verify (tag `v0.4.0`, commit `276aa41`, 31 December 2026). Apache-2.0, Node.js 20+, zero third-party runtime dependencies; 16 modules; 151 test cases at release (150 pass, 1 conditional skip when the private verification folder is absent, 0 fail); 15 JSON vector files; 8 JSON schemas. Modules reused directly: `block-snapshot` (anchor pinning and mixed-state guards), `cross-chain-receipt` (`CrossChainReceiptV1` envelope and verdict), `settlement-asset`, `bounded-wait`.
- **`paychain-receipt-adapter` v0.2.0** — https://github.com/minikwave/paychain-receipt-adapter (package `@softledgers/paychain-receipt-adapter` 0.2.0, main `976bec6`, 31 December 2026). Apache-2.0; 52 test cases (51 pass, 1 conditional skip); 22 files. An independent reference receipt adapter for PayChain Testnet (`eip155:42472`) only; it is not an official PayChain project, its demo data is synthetic, and it shows the architecture this grant repeats for Polymesh: chain-agnostic core, chain-specific glue isolated, core pinned by commit.
- **ERC-XXXX v3.0.0-draft** — https://github.com/minikwave/erc-xxxx (release `v3.0.0-draft`, 1 January 2027). CC0-1.0; "Verifiable Abstention and Evidence Binding"; 19-field `VerdictReceipt`; 38 vectors (V01–V38); Solidity reference and test contracts with `forge test` 18 passed; discussion at Ethereum Magicians topic #30939. This is an individual draft, not a final ERC, and no contract is deployed.
- These repositories are the model and the verdict vocabulary. **No Polymesh-specific code exists yet**; this grant starts at Milestone 1.

#### What this project is _not_ and will _not_ provide

- It does not run a node, light client, RPC client or indexer, and it does not submit transactions or manage keys.
- It does not prove that an off-chain transfer happened in the real world; it verifies that a venue signer attested to it in the exact form the Polymesh runtime checks, under the chain's claim-time conditions.
- It does not by itself prove that captured responses came from the canonical chain. The block anchor is checked for internal consistency; a consumer that needs chain inclusion compares the block hash with its own trusted source. No light-client verification is included.
- It does not reimplement SR25519 or any other signature scheme.
- It does not implement the "Double Entry Accounting Style Export", QuickBooks/FreshBooks integrations or a ledger. A verified bundle is an input such tools could consume.
- It does not change the Polymesh runtime, deploy contracts, introduce a token or run an on-chain registry.
- It does not give legal, compliance or tax advice.

### Ecosystem Fit

**Where and how does your project fit into the ecosystem?**
Polymesh settlement has two parts that are easy to read only from inside a node: an instruction whose status is specific to a block, and off-chain legs evidenced by a receipt signed by a venue signer. The official tooling (Polymesh SDK, REST API, SubQuery indexer) reads and writes this data but does not offer an offline, independent verifier for it. `polymesh-settlement-verify` is that layer: it takes captured Polymesh data plus one block anchor, and returns a deterministic verdict with reason codes, plus a portable receipt (`CrossChainReceiptV1` / ERC-XXXX v3 shape) that another system can re-check without Polymesh libraries. It sits after the SDK/REST/SubQuery and before any audit, accounting, or counterparty review workflow. It is written against the rules published in the Polymesh repository's `docs/spec/10-settlement.md` §5 and the official SDK's payload builder, so it can also serve as an independent second implementation those rules can be tested against.

**Who is your target audience?**
Venue operators and receipt signers (pre-flight check that a receipt matches the leg and the venue's signer set); issuers, transfer agents and compliance teams (archive and audit a settled instruction and its off-chain legs); counterparties and their advisers (verify a settlement claim without running a node); developers of wallets, custodians, exchanges and reporting tools integrating Polymesh settlement through REST API or SubQuery; and providers of reconciliation or accounting exports built on Polymesh data.

**What need(s) does your project meet?**
Offline verification: a counterparty or auditor can decide whether a receipt or a settled instruction is supported without trusting the party that produced the claim and without network access. Determinism and fail-closed behaviour: the same inputs give the same verdict, and missing evidence produces `NOT_EVALUABLE` instead of a pass. Block pinning: an instruction verdict names the block it was decided at. Portability: the outcome can be wrapped in the same `CrossChainReceiptV1` envelope and ERC-XXXX v3 `VerdictReceipt` shape as the team's other payment-evidence work, so Polymesh settlement evidence can sit beside other rails in one audit trail.

**Are there any other projects similar to yours in the Polymesh ecosystem?**
As far as we could determine from the public Grants repository, Polymesh documentation and the official repositories on 1 January 2027, no public project provides an offline verifier for Polymesh settlement receipts or settlement evidence bundles. The nearest items are complementary, not duplicates:

- **MeshIndex — Polymesh Compliance Event Indexer (open PR #13, Level 1, 27 December 2026)**: an indexer and REST/JSON query API for compliance-relevant events (identity/claim, compliance rule changes, settlement instruction timelines) with a minimal explorer view. It is an online data service; this project is an offline verifier and could consume an evidence bundle built from the same event data.
- **Bank Guarantee Evidence Connector (open PR #12, Level 2)**: turns a bank's authenticated SWIFT category 7 messages into verifiable evidence attached to Polymesh assets, limited to demand guarantees and standby letters of credit. Different evidence source (SWIFT messages, not settlement receipts) and different scope (trade finance), with no general instruction or receipt verification.
- **RFID Registry — Polymesh Asset Evidence Toolkit (open PR #11, Level 2)**: links assets to signed, versioned supplier evidence (physical supply chain) with access-controlled encrypted documents and an issuer/reviewer UI. It concerns asset-level supplier evidence, not settlement instruction state or venue-signed payment receipts.
- **Official tooling**: `polymesh-sdk`, `polymesh-rest-api` and `polymesh-subquery` provide data access and transaction construction; Subscan-style explorers display chain data. Neither produces an offline, deterministic verdict receipt with reason codes over a pinned block.
- **In related ecosystems**: the team's own `softledger-verify` and `paychain-receipt-adapter` cover agent payments on EVM rails (PayChain Testnet), and ERC-XXXX v3 defines a verdict-receipt shape; none of them knows Polymesh's off-chain receipt message, venue signer rules or instruction state model. This would be their first adapter for a regulated-asset L1.

## Team :busts_in_silhouette:

### Team members

- Seunghyun (Minik) Kim — team leader; the sole team member on this grant.

### Contact

- **Contact Name:** Seunghyun (Minik) Kim
- **Contact Email:** contact@blockwavelabs.io
- **Website:** https://www.blockwavelabs.io

### Legal Structure

- **Registered Address:** 505-J108, 30 Nonhyeon-ro 10-gil, Gangnam-gu, Seoul 06314, Republic of Korea
- **Registered Legal Entity:** Blockwave Labs Co., Ltd. (주식회사 블록웨이브랩스), Republic of Korea; business registration number 313-88-01733; representative Seunghyun Kim.

### Team's experience

Seunghyun (Minik) Kim is the founder and CEO of Blockwave Labs Co., Ltd. (founded in August 2020, in its sixth year, building payment and settlement software). His public repositories under https://github.com/minikwave are the record of the relevant technical work:

- **Author and maintainer of `softledger-verify`** (https://github.com/minikwave/softledger-verify), an Apache-2.0, dependency-free Node.js verification library. Version 0.4.0 (tag `v0.4.0`, commit `276aa41`, 31 December 2026) has 16 modules, 151 test cases (150 passing, 1 conditionally skipped, 0 failing), 15 JSON vector files and 8 JSON schemas. It covers x402 settlement references and payTo readiness, MPP recipient binding, WIMSE attempt receipts and the WIMSE receiver verdict, W3C `NOT_EVALUABLE` authority-order verdicts, CFRG ML-DSA context handling, the NIST PQC transition guard, SoftLedger finality, block snapshots with an end-of-block anchor guard, a settlement asset guard, `CrossChainReceiptV1`, a bounded-wait permit pool and a handoff profile verdict. Every function is pure; the package holds no key, no wallet and no RPC URL.
- **Author and maintainer of `paychain-receipt-adapter`** (https://github.com/minikwave/paychain-receipt-adapter), an Apache-2.0 reference receipt adapter for PayChain Testnet (`eip155:42472`), v0.2.0 at main commit `976bec6` (31 December 2026), 52 test cases (51 passing, 1 conditionally skipped). It maps ERC-20 transfer observations to `CrossChainReceiptV1` legs, attaches optional anchor legs and delegates every verdict to the neutral core. It is an independent, unofficial adapter; testnet only; demo data synthetic; no mainnet deployment.
- **Author of ERC-XXXX "Verifiable Abstention and Evidence Binding"**, v3.0.0-draft (https://github.com/minikwave/erc-xxxx, release 1 January 2027, CC0-1.0): a 19-field `VerdictReceipt` with `evidenceRuleHash` and `observationFinality`, 38 vectors (V01–V38), reference Solidity contracts and tests (`forge test`: 18 passed), a Python standard-library vector verifier, and a public discussion thread at Ethereum Magicians topic #30939. Draft stage; not a final ERC; not deployed.
- **Public contributions in December 2026.** A GitHub search on 1 January 2027 (`author:minikwave`, pull requests created 1–31 December 2026, excluding my own account and my company organisation) returns **47 pull requests across 36 repositories**: 43 open and 4 closed, 3 of them merged. Representative examples, showing day-to-day work in Rust, Go, Python and TypeScript systems code and in payment and agent-commerce standards:
  - Rust systems code: `fedimint/fedimint` #9776, #9778, #9779, #9780 (walletv2 feerate floor; bounded mint and wallet recovery pages); `flashbots/rbuilder` #943, #944 (order-pool expiry timer; config validation); `rust-bitcoin/rust-bitcoin` #7496 (p2p addrv2 entries); `alloy-rs/alloy` #4716; `paradigmxyz/solar` #2888; `SorellaLabs/brontes` #865; `propeller-heads/tycho` #2116, #2117; `flashbots/attested-tls` #122, #123; `a16z/jolt` #2672.
  - Other systems code: `ethereum/go-ethereum` #36572 (Go); `hummingbot/hummingbot` #8699, `hummingbot/gateway` #792, `hummingbot/hummingbot-api` #271 (Python); `nautechsystems/nautilus_trader` #6067; `cloudflare/forge` #265, #266 (TypeScript).
  - Payments and agent-commerce standards: `x402-foundation/x402` #4870 (merged 23 December 2026); `google-agentic-commerce/AP2` #432, #433; `google-agentic-commerce/a2a-x402` #267; `Universal-Commerce-Protocol/ucp` #1346; `Shopify/ucp-cli` #85; `webMethodMan/wimse-delegation-interop-profile` #30 (field_bindings KAT fixtures); `stripe/ai` #665; `coinbase/agents` #90; `coinbase/agentkit` #1749 (merged 1 January 2027); `BYTEX-TRADE/bytex` #6570, #6571, #6592.
- **What is not in this record.** No pull request or issue in any `PolymeshAssociation` or `paritytech` repository (GitHub search, 1 January 2027: 0 results), no prior Polymesh grant application, no prior Polymesh or Substrate contribution, and no conversation with the Polymesh Association about this project. The Polymesh knowledge in this application comes from the public documentation and source code cited above, read on 1 January 2027. The applicant has not had a token sale and this project has no token.
- **How the work is done.** The applicant uses AI assistance for drafting code and text and reviews every change before publication; the README of `softledger-verify` states the same ("drafted with AI assistance and reviewed by a human maintainer before publication"). Verification outputs are always deterministic and covered by test vectors, so a reviewer can re-run them rather than rely on the description.

### Team Code Repos

- https://github.com/minikwave — the account that submits this application and will host the completed project
- https://github.com/minikwave/softledger-verify — the Apache-2.0 verification core this project extends and delegates to (v0.4.0)
- https://github.com/minikwave/paychain-receipt-adapter — the Apache-2.0 chain-adapter pattern this project follows (v0.2.0)
- https://github.com/minikwave/erc-xxxx — the ERC-XXXX v3 draft whose `VerdictReceipt` shape the binding module emits
- https://github.com/minikwave/polymesh-settlement-verify — the repository this grant will create and deliver at Milestone 1 (does not exist yet as of this application); it will be created under the same account, @minikwave

### Team LinkedIn Profiles (if available)

- https://www.linkedin.com/in/minik-kim-175353310

## Development Status :open_book:

This project is new; there is no Polymesh-specific code in any of the applicant's repositories. What exists, and what was checked on 1 January 2027:

- **Existing public building blocks (Apache-2.0, except ERC-XXXX which is CC0-1.0):**
  - `softledger-verify` v0.4.0 — https://github.com/minikwave/softledger-verify/tree/v0.4.0 — tag `v0.4.0`, commit `276aa41` (31 December 2026); 16 modules, 151 test cases (150 pass, 1 conditional skip, 0 fail), 15 vector files, 8 schemas.
  - `paychain-receipt-adapter` v0.2.0 — https://github.com/minikwave/paychain-receipt-adapter — package 0.2.0, main `976bec6` (31 December 2026); 52 test cases (51 pass, 1 conditional skip); PayChain Testnet only, unofficial.
  - `erc-xxxx` v3.0.0-draft — https://github.com/minikwave/erc-xxxx/releases/tag/v3.0.0-draft — 19-field `VerdictReceipt`, 38 vectors; draft.
  - Discussion thread for the draft receipt vocabulary: https://ethereum-magicians.org/t/draft-erc-xxxx-verifiable-abstention-and-evidence-binding-feedback-and-co-authors-welcome/30939
- **Polymesh sources the design is based on (read 1 January 2027):**
  - Settlement documentation: https://developers.polymesh.network/settlement/ and off-chain settlement: https://developers.polymesh.network/settlement/off-chain/
  - Developer tooling: REST API https://developers.polymesh.network/development/tooling/rest-api/, SDK https://developers.polymesh.network/development/tooling/sdk/, SubQuery https://developers.polymesh.network/development/tooling/subquery/
  - Chain source (`PolymeshAssociation/Polymesh`, branch `develop`): `primitives/src/crypto.rs` (`ChainScopedMessage`, `SETTLEMENT_RECEIPT_LABEL`, `BytesWrapped`), `primitives/src/settlement.rs` (`Receipt`, `ReceiptDetails`), `primitives/src/ticker.rs` (`TICKER_LEN = 12`), `docs/spec/10-settlement.md` section 5.
  - SDK (`PolymeshAssociation/polymesh-sdk`, branch `main`, commit `b5eb9c6`): `src/api/entities/Instruction/index.ts`, method `generateOffChainAffirmationReceipt` (payload string order and encodings).
  - Indexer (`PolymeshAssociation/polymesh-subquery`, `schema.graphql`): `Venue`, `Instruction`, `Leg`, `InstructionAffirmation`, `OffChainReceipt`, `InstructionEvent`, and the `InstructionStatusEnum` / `LegTypeEnum` / `InstructionEventEnum` value sets used in `PolymeshSettlementEvidenceV1`.
- **Related open grant proposals (read for landscape, not duplicated):** PR #11 (RFID Registry, Level 2, 7 October 2026), PR #12 (Bank Guarantee Evidence Connector, Level 2, 28 November 2026), PR #13 (MeshIndex, Level 1, 27 December 2026).
- **Open RFP noted, not addressed:** "Double Entry Accounting Style Export" (https://github.com/PolymeshAssociation/Grants-Program/blob/main/rfps/double-entry-accounting-style-export.md) — a report export/integration producing double-entry ledgers. This application does not claim to satisfy it; a verified settlement bundle is a natural input to such an export, and the two could be combined later.
- **No academic publication is claimed for this project.** There are no mockups, wireframes or interface iterations yet because the deliverable is a library and a CLI.

## Development Roadmap :nut_and_bolt:

### Overview

- **Total Estimated Duration:** 3 months (12 weeks)
- **Full-Time Equivalent (FTE):** 1
- **Total Costs:** 30,000 USD

| Milestone | Weeks | FTE | Costs (USD) |
| --- | ---: | ---: | ---: |
| Milestone 1 — Off-chain receipt codec and offline signature verifier | 1–4 | 1 | 10,000 |
| Milestone 2 — Block-pinned settlement evidence bundle verifier | 5–8 | 1 | 10,000 |
| Milestone 3 — Cross-standard binding, conformance suite and v1.0.0 | 9–12 | 1 | 10,000 |
| **Total** | **12** | **1** | **30,000** |

The requested amount equals the Level 2 ceiling of US$30,000; costs cover one maintainer at 1 FTE for 12 weeks and nothing else (no equipment, travel or marketing). Amounts are stated in USD; as required by the program, payment is made in POLYX at the exchange rate at the time of payment. All code, documentation, schemas and vectors are released under Apache License 2.0 in the repository `minikwave/polymesh-settlement-verify`.

### Milestone 1 — Off-chain receipt codec and offline signature verifier

- **Estimated duration:** 4 weeks
- **FTE:** 1
- **Costs:** 10,000 USD

| Number | Deliverable | Specification |
| -----: | ----------- | ------------- |
| 0a. | License | Apache 2.0. `LICENSE` at the repository root and `"license": "Apache-2.0"` in `package.json`; every source file carries a short Apache-2.0 header. Files whose encoding logic was derived from `polymesh-sdk` (Apache-2.0) or from the Polymesh runtime specification carry attribution in `NOTICE` and in the file header. |
| 0b. | Documentation | `README.md` (what it is, install, quick start, commands); `docs/OFFCHAIN-RECEIPT.md` documenting the signed message layout field by field (with the runtime and SDK source references above), the encoding of each field, the signature schemes, the validity conditions of the rule table, and the stated limit that a verified receipt is a signer's attestation, not a proof of the off-chain transfer; inline JSDoc and `.d.ts` TypeScript declarations for every export. |
| 0c. | Testing Guide | `docs/TESTING.md` with exact commands on Node.js 20+ (`npm install`, `npm test`, `npm run vectors`), the expected summary output and how to run a single vector. Unit tests cover every rule; every reason code is exercised by at least one test. |
| 0d. | Docker | `Dockerfile` (Node.js 20 slim; `npm ci` at build time; entrypoint `polymesh-verify`); `docs/TESTING.md` shows `docker build -t polymesh-verify .` and a `docker run --rm polymesh-verify receipt --receipt … --context …` example that runs without network access. |
| 1. | Receipt payload encoder (`src/receipt-payload.js`) | `buildOffChainReceiptPayload(receipt, context)` returns the exact bytes the runtime reconstructs: ASCII `<Bytes>`, then the SCALE encoding of `ChainScopedMessage` (`genesis_hash` 32 bytes; `nonce_or_id` = `uid` u64 little-endian; `label` = SCALE compact-length-prefixed bytes of `"Polymesh Settlement Receipt"`; `expires_at` u64 little-endian; `Receipt` = `instruction_id` u64, `leg_id` u64, `sender_identity` 32 bytes, `receiver_identity` 32 bytes, `ticker` 12 bytes, `amount` u128 little-endian), then ASCII `</Bytes>`, as a `0x`-prefixed hex string with its `sha256` and a field-offset table. Acceptance: output is byte-identical to fixtures produced by `polymesh-sdk` `generateOffChainAffirmationReceipt` at the pinned SDK revision for every positive vector. |
| 2. | Receipt structural validator (`src/receipt-validate.js`) | Closed-shape validation of `PolymeshOffChainReceiptV1` and `PolymeshReceiptContextV1`: required fields, decimal-string u64/u128 ranges, 32-byte hex for `genesisHash` and DIDs, 12-byte ticker, scheme in `{Sr25519, Ed25519, Ecdsa}`, signature length and hex format per scheme, optional `metadata`; unknown fields are reported and make the verdict `NOT_EVALUABLE` (`FIELD_UNKNOWN`); out-of-range numbers (`UINT_RANGE`), missing fields (`FIELD_MISSING`), bad genesis hash (`GENESIS_HASH_INVALID`), wrong label (`LABEL_MISMATCH`). |
| 3. | Signature verification (`src/signature.js`) | A `SignatureBackend` interface `{id, schemes, verify(scheme, messageBytes, signature, signerPublicKey) → ACCEPT \| REJECT \| UNSUPPORTED}`. Built-in backends: Ed25519 and ECDSA (secp256k1) using only `node:crypto`; Sr25519 through the optional peer `@polkadot/util-crypto` v14 (Apache-2.0, the library family the Polymesh SDK itself uses) — SR25519 is never reimplemented here. A signer address is converted to a public key only by a documented SS58 decoding function in this module; if no key or no backend is available the verdict is `NOT_EVALUABLE` (`SIGNER_KEY_UNAVAILABLE`, `SIGNATURE_BACKEND_UNAVAILABLE`), never `VALID`. The result records `backendId` and `schemeVerified`. |
| 4. | `verifyReceipt` API and CLI command | API: `verifyReceipt({receipt, context, options})` returns `PolymeshReceiptVerdictV1`. CLI: `polymesh-verify receipt --receipt PATH --context PATH [--backend auto\|node\|polkadot] [--format json]`. Result JSON includes `verdict` (`VALID`, `INVALID`, `NOT_EVALUABLE`), closed `reasons`, `payloadSha256`, `ruleTableVersion`, `ruleTableDigest`, `backendId`. Exit codes: 0 `VALID`, 1 `INVALID`, 2 `NOT_EVALUABLE`. Pure: no network, no key, no signing, no clock read. |
| 5. | Vector set v1 (`vectors/offchain-receipt.v1.json`) | At least 25 vector rows with a manifest: valid receipts for each supported scheme; tampering of every signed field (uid, instructionId, legId, sender DID, receiver DID, ticker, amount, expiresAt, genesis hash, label); wrong scheme; malformed signature; missing field; unknown field; out-of-range number; missing signer key; unavailable backend. Each row states the expected verdict and reason codes. A test asserts every receipt-level reason code appears in at least one row. |
| 6. | SDK cross-check and development-chain fixture | A dev-only script and documented procedure (`docs/OFFCHAIN-RECEIPT.md`, section "Cross-check") in which the payload and signature are produced twice — once by the official `polymesh-sdk` helper in a separate dev dependency scope, once by `buildOffChainReceiptPayload` — and compared byte for byte on the pinned SDK revision; plus at least one end-to-end fixture captured from a local Polymesh development stack (`polymesh-dev-env`): an instruction with one off-chain leg and a receipt generated with the SDK, stored as JSON with the local chain's genesis hash and block anchor, and verified offline by the CLI. The fixture is labelled "local development chain", not mainnet. |

**How to verify this milestone.** Run the Docker image or `npm test`; run `polymesh-verify receipt` on every row of `vectors/offchain-receipt.v1.json` and compare with the manifest's expected verdict/reason codes; run the SDK cross-check script and confirm the byte comparison; check that `docs/OFFCHAIN-RECEIPT.md` documents every field and condition implemented.

### Milestone 2 — Block-pinned settlement evidence bundle verifier

- **Estimated duration:** 4 weeks
- **FTE:** 1
- **Costs:** 10,000 USD

| Number | Deliverable | Specification |
| -----: | ----------- | ------------- |
| 0a. | License | Apache 2.0 (repository-wide, as in Milestone 1; third-party notices updated if anything new is derived from an Apache-2.0 source). |
| 0b. | Documentation | `docs/EVIDENCE-BUNDLE.md`: the `PolymeshSettlementEvidenceV1` JSON Schema, a field-by-field mapping to the SubQuery entities (`Venue`, `Instruction`, `Leg`, `InstructionAffirmation`, `OffChainReceipt`, `InstructionEvent`, `Block`) and to REST API resources (`/settlements/`, `/venues/`, `/instructions/`); the capture procedure (read-only, what to query, how to record `provenance` and the block anchor); the full instruction rule table (states, precedence, reason codes); worked examples for one `SETTLED` and one `HOLD` bundle. |
| 0c. | Testing Guide | `docs/TESTING.md` updated: unit tests for the anchor guard, venue signer check, receipt-use check and the state machine; CLI integration tests over every instruction vector; expected output for each; instructions to re-run the local-chain fixtures. |
| 0d. | Docker | `Dockerfile` includes the new command; `docs/TESTING.md` shows an offline `docker run --rm polymesh-verify instruction --bundle …` example that reproduces the manifest results. |
| 1. | Evidence bundle schema and loader (`schemas/polymesh-settlement-evidence.v1.schema.json`, `src/bundle.js`) | Defines and validates `PolymeshSettlementEvidenceV1` as specified in Project Details. Enforces one anchor for every read: missing anchor → `NOT_EVALUABLE` (`ANCHOR_UNPINNED`); reads from different block hashes → `NOT_EVALUABLE` (`ANCHOR_MISMATCH`); a block reference inconsistent with the instruction's `updatedBlock` → `NOT_EVALUABLE` (`ANCHOR_NOT_FINAL`). Records the bundle's canonical SHA-256. |
| 2. | Venue signer and receipt-use checks (`src/venue.js`, `src/receipt-use.js`) | `venueSignerEligible(venue, receipt, claimBlock)` — the signer must be in the venue's `signers` observed at the block at which the receipt was submitted or claimed; later signer changes do not retroactively invalidate a receipt valid at claim time; missing venue or signer list → `NOT_EVALUABLE` (`VENUE_MISSING`, `SIGNER_LIST_MISSING`); signer outside the list → `INVALID` (`RECEIPT_SIGNER_UNAUTHORIZED`). `receiptUseVerdict(observations, receipt)` — key is `(signer, uid)`; same key on another instruction or leg → `INVALID` (`RECEIPT_UID_REUSED`); no observation for the key → `NOT_EVALUABLE` (`RECEIPT_USE_UNOBSERVED`); same key on the same instruction and leg → accepted. Expiry: `expires_at` not later than the claim block timestamp → `INVALID` (`RECEIPT_EXPIRED`); no claim timestamp → `NOT_EVALUABLE` (`CLAIM_TIME_UNPINNED`). |
| 3. | Instruction verdict state machine (`src/instruction-verdict.js`) | Pure mapping from the bundle to `PolymeshInstructionVerdictV1` with verdict `SETTLED`, `HOLD`, `FAILED` or `NOT_EVALUABLE` and the closed reason codes listed in Project Details. Precedence: structural/anchor errors → `NOT_EVALUABLE`; `Rejected` → `FAILED` (`INSTRUCTION_REJECTED`); `Failed` → `FAILED` (`INSTRUCTION_FAILED`, with the chain's `failureReason` surfaced); incomplete `Created`/`Locked` → `HOLD` (with the outstanding items: `AFFIRMATION_MISSING`, `OFFCHAIN_RECEIPT_MISSING`, `EXECUTION_PENDING`); complete `Executed` with all leg, receipt and event checks passing → `SETTLED`. An `--expect` statement that does not match the bundle gives `EXPECTATION_MISMATCH` (verdict `FAILED`). |
| 4. | `verifyInstruction` API and CLI commands | API: `verifyInstruction(bundle, options)` returns per-leg detail (`legs[] {legIndex, legType, legVerdict, reasons}`) and per-receipt verdicts. CLI: `polymesh-verify instruction --bundle PATH [--expect PATH] [--format json]` (exit 0 `SETTLED`, 3 `HOLD`, 1 `FAILED`, 2 `NOT_EVALUABLE`); `polymesh-verify bundle assemble --instruction PATH --venue PATH [--legs PATH] [--receipts PATH] [--affirmations PATH] [--events PATH] [--receipt-use PATH] --anchor PATH --out PATH` builds and validates a bundle from captured REST/GraphQL JSON with no network access (exit 0 written, 2 structural or anchor error). |
| 5. | Vector set v2 (`vectors/instruction.v1.json`) | At least 30 full bundles in exact SubQuery-shaped field names, each with expected verdict and reasons: executed `SettleOnAffirmation` with one off-chain leg and valid receipt; executed with a fungible plus an off-chain leg; `SettleOnBlock`, `SettleManual` and `SettleAfterLock` examples; `Created` with a missing affirmation; `Created` with a missing receipt; mediator pending; `Locked`; `Rejected`; `Failed` with `failureReason`; unauthorized signer; reused UID; receipt for another leg; mismatched amount, ticker or DID; expired receipt; missing venue signers; anchor missing; mixed anchors; contradictory snapshots; unknown status. |
| 6. | Local-chain fixtures (`fixtures/`) | At least four full bundles captured from the local Polymesh development stack, in the exact `PolymeshSettlementEvidenceV1` shape with their block anchors: one settled instruction with an off-chain receipt, one pending instruction, one rejected instruction, one failed execution. Each states in `provenance` that it is from a local development chain, not mainnet. They run through the same tests as the synthetic vectors. |

**How to verify this milestone.** Run `npm test`; for each bundle in `vectors/instruction.v1.json` and `fixtures/`, run `polymesh-verify instruction` and compare the JSON verdict and reason codes with the manifest; run `polymesh-verify bundle assemble` on the captured sample responses and confirm it produces a bundle accepted by `instruction`; confirm `docs/EVIDENCE-BUNDLE.md` lists every rule and field.

### Milestone 3 — Cross-standard receipt binding, conformance suite and v1.0.0 release

- **Estimated duration:** 4 weeks
- **FTE:** 1
- **Costs:** 10,000 USD

| Number | Deliverable | Specification |
| -----: | ----------- | ------------- |
| 0a. | License | Apache 2.0 across the repository and all release artifacts; `THIRD_PARTY_NOTICES.md` listing the Apache-2.0 works involved (`polymesh-sdk`, dev-only fixtures; `@polkadot/util-crypto`, optional peer; `@softledgers/verify`, the pinned core) and the attribution for the receipt-encoding rules. |
| 0b. | Documentation | `docs/CROSS-STANDARD.md`: field-by-field mapping of `PolymeshInstructionVerdictV1` to `CrossChainReceiptV1` (execution leg on `polymesh`, asset descriptor, finality state, reference, transfer, anchor leg from the block hash) and to the 19-field ERC-XXXX v3 `VerdictReceipt` shape (`evidenceRuleHash`, `observationFinality`, effective verdict and the remaining fields), with the limits of the mapping stated; `docs/CONFORMANCE.md` explaining the vector manifest, provenance labels and how to add a vector; final `README.md` with the architecture diagram, command reference and limits. |
| 0c. | Testing Guide | Final `docs/TESTING.md`: `npm test`, `npm run vectors`, `polymesh-verify self-test`, and the exact Docker build and run commands reproducing the conformance summary at v1.0.0, with the expected output lines. |
| 0d. | Docker | Final multi-stage `Dockerfile`: `docker build -t polymesh-verify:1.0.0 .`, then `docker run --rm polymesh-verify:1.0.0 self-test` prints `vectors: N passed: N failed: 0` and the manifest SHA-256, entirely offline. |
| 0e. | Article | A public technical workshop article in English explaining what a Polymesh off-chain settlement receipt signs, how the chain validates it, and how to verify a settlement bundle offline with the CLI, including a full worked example with synthetic data. Delivered as `docs/WORKSHOP.md` in the repository and as one public post on a developer channel (for example a Polymesh community forum or GitHub Discussion; the venue and URL are reported with the milestone delivery). |
| 1. | Rule table v1 and digest (`rules/polymesh-settlement.rules.v1.json`, `src/rules.js`) | Machine-readable rule table: rule ids, input fields, reason codes, precedence, and provenance (runtime specification and SDK references, rule-table version). `ruleTableDigest` is the SHA-256 of a documented canonical JSON encoding (sorted keys, no insignificant whitespace) of the rule table; every verdict output includes the rule-table version and digest; a change to the table requires a new version. |
| 2. | Cross-standard binding module (`src/binding.js`) | `toCrossChainReceipt(verdict, bundle)` returns an object accepted by the `CrossChainReceiptV1` validation in `@softledgers/verify` v0.4.0 (pinned commit `276aa41`): one execution leg for the Polymesh instruction derived from the bundle's leg, and an anchor leg from the block hash; no claim of asset movement between chains. `toVerdictReceiptV3(verdict, bundle)` returns the unsigned 19-field ERC-XXXX v3 `VerdictReceipt` data object, including `evidenceRuleHash` (derived from `ruleTableDigest` and the input digest in the documented encoding) and `observationFinality` (from the block anchor); signing with a caller's key is out of scope. Both functions are pure and deterministic. |
| 3. | CLI binding command and `self-test` | `polymesh-verify bind --bundle PATH --format cross-chain-receipt-v1\|verdict-receipt-v3 [--out PATH]` runs `instruction` internally and writes the bound receipt; `polymesh-verify self-test [--format json]` runs every row in `vectors/manifest.json` through the same public functions the CLI uses and prints the summary and manifest SHA-256. |
| 4. | Conformance vector suite (`vectors/manifest.json`, at least 70 rows) | Final manifest: at least 25 receipt vectors, at least 30 instruction vectors and at least 15 binding vectors (total at least 70). Every row has an id, inputs, the expected verdict and reason codes, and a provenance label (synthetic, local development chain, SDK cross-check). Tests assert: all rows run; every reason code has at least one row; binding outputs validate against the `CrossChainReceiptV1` schema of the pinned core and carry all 19 `VerdictReceipt` fields. |
| 5. | Final test suite and reported counts | At least 100 automated test cases at v1.0.0 across unit, vector and CLI integration tests; the exact count (passed, failed, skipped) and the command that produced it are recorded in the milestone delivery document. |
| 6. | v1.0.0 release | Annotated tag `v1.0.0`; GitHub Release with source archive, `SHA256SUMS`, `CHANGELOG.md`, and an `npm pack` tarball attached (installable from the release asset; publication to the public npm registry is not promised); `SECURITY.md` with a reporting contact; README statement that this is an independent community tool, not affiliated with or endorsed by Polymesh Association. |

**How to verify this milestone.** Build the Docker image and run `self-test`; confirm the printed vector count is at least 70 with zero failures and that its SHA-256 matches `vectors/manifest.json`; run `polymesh-verify bind` in both formats on a settled bundle and validate the outputs against the core schema and the 19-field list; check the `v1.0.0` release assets and `SHA256SUMS`; open the workshop article and follow its worked example.

## Future Plans

- **Short term (the first six months after completion).** Keep the repository maintained: triage issues, review external pull requests, and update the rule table when a Polymesh runtime release or `polymesh-sdk` release changes the receipt encoding, the instruction event set or the indexer schema. Each update ships as a new rule-table version with new vectors and a CHANGELOG entry; existing versions stay in the repository so older evidence bundles remain verifiable. Announce the v1.0.0 release and the workshop article in the Polymesh developer community (Discord/forum) and link the tool from the README of our core package. Add captured-format fixtures from newer public testnet data where the data is available without credentials. The applicant commits to this maintenance for at least 12 months after the grant is completed, at no additional cost to the Association, as part of the existing maintenance of `softledger-verify` and `paychain-receipt-adapter`.
- **Longer term (6–24 months).** Extend the same evidence bundle to additional verification profiles (for example, asset-level checks such as security identifiers and asset type consistency; multi-venue settlements; lock/relock timelines for `SettleAfterLock` instructions). Provide an export that reporting and accounting tools can consume, which would complement the open "Double Entry Accounting Style Export" RFP rather than replace it. Add an optional anchor check against a caller-supplied trusted block header. On the cross-standard side, keep the binding in step with ERC-XXXX as that draft progresses through public discussion. If the scope grows beyond what one grant covers, we would submit a follow-up application only after this grant is finished, as the program's rules require.
- **Sustainability.** The verifier stays Apache-2.0 with no paid tier and no token. It is maintained as part of Blockwave Labs' open-core verification layer (the company's commercial products are separate and this repository has no revenue); the company has an existing interest in keeping the public verification layer current because its own payment products rely on the same primitives.

## Additional Information :heavy_plus_sign:

**How did you hear about the Grants Program?** Through the Polymesh Association GitHub organisation and the Grants-Program repository (README, open RFPs and open pull requests), while surveying open grant programs for real-world-asset settlement infrastructure. Polymesh documentation and developer tooling pages were the starting point for the design.

**Work already done.** Listed under Team's experience and Development Status: `softledger-verify` v0.4.0, `paychain-receipt-adapter` v0.2.0, `erc-xxxx` v3.0.0-draft, and 47 external pull requests opened in December 2026 across 36 repositories. None of these is Polymesh-specific; there is no Polymesh code yet.

**Other teams contributing financially.** None. This project has no other funder, sponsor or customer. No one else has contributed financially to it.

**Previous grants.** No application to, or grant from, the Polymesh Association before this one; no Polymesh grant is open or unfinished. The applicant (Blockwave Labs Co., Ltd.) has submitted or drafted applications to other grant programs outside Polymesh (for example dYdX Grants, Spiral, Filecoin RFP, NLnet, OpenSats) for unrelated projects. This project has no token and has not conducted a token sale. Blockwave Labs is an independent company and is not affiliated with the Polymesh Association.

**AI assistance.** This application was drafted with AI assistance from the applicant's notes and public repository evidence, and was reviewed and approved by the applicant before submission. The applicant's public repositories state the same practice (for example, the `softledger-verify` README: "This package was drafted with AI assistance and reviewed by a human maintainer before publication"). All factual claims in this application can be checked from the public repositories, commits and documentation cited above.

**Independence and limits.** To the applicant's knowledge, no reviewer or employee of the Polymesh Association has been consulted about this application or has endorsed it. The design is based only on the public documentation, source code and grant repository read on 1 January 2027. If the reviewers find that any part of the receipt-encoding description differs from the current runtime behaviour, we will treat the runtime as authoritative and correct the rule table before Milestone 1 delivery.
