# Polymesh Association Grant Proposal

- **Project Name:** Polymesh Compliance Event Indexer (working name: MeshIndex)
- **Team Name:** Darkernity (individual applicant; no registered legal entity)
- **Payment Address:** 2GAsd7NxHFaz8RUkB8cvRXWAwkKnKymhXNyV7qJfuZ2PGEuo — Currency: POLYX
- **Level:** 1

## Project Overview :page_facing_up:

### Overview

- **Project Name:** MeshIndex — an open-source indexer and query API for compliance-relevant events on Polymesh.
- **Description:** Polymesh's distinguishing feature is on-chain identity and compliance: asset compliance rules, claim issuance/revocation, identity registrations, settlement instruction lifecycle. Today, exploring that data means querying chain state and extrinsics directly. MeshIndex indexes compliance-relevant extrinsics and events from a Polymesh node into a queryable store and exposes them through a documented REST/JSON API and a minimal web explorer view: per-identity claim history, per-asset compliance rule changes, and settlement instruction timelines.
- **Relation to Polymesh:** It is tooling built directly on Polymesh's identity/compliance layer — the part of the ecosystem that generic Substrate indexers do not model. It integrates by consuming a Polymesh node's RPC and decoding its pallets (identity, compliance manager, asset, settlement).
- **Why we want to build it:** Our recent work is open-source contract and tooling development (including a Soroban contract with a full test suite) and production monitoring/indexing systems for our own infrastructure. Polymesh's compliance data is exactly the kind of data that should be easy to inspect, and a small, well-tested open indexer lowers the barrier for every developer evaluating the chain.

### Project Details

- **API specification (core):** versioned JSON API — `GET /identities/{did}/claims`, `GET /assets/{ticker}/compliance-events`, `GET /settlements/{instruction_id}`, `GET /blocks/{n}/compliance-events`; cursor pagination; responses documented with an OpenAPI file shipped in the repo.
- **Data model:** three event tables (identity/claims, asset compliance, settlement) keyed by (block, extrinsic index), plus a derived current-state view per identity and per asset. Schema migrations included.
- **Technology stack:** Rust indexer service (subxt-based subscription to a Polymesh node), PostgreSQL storage, a small Rust/axum API service, Dockerfile + docker-compose for one-command local deployment, GitHub Actions CI.
- **UI:** a minimal read-only explorer page (static, served by the API service) listing recent compliance events with links to identity/asset views. No wallet functionality.
- **Prior work:** no Polymesh-specific code exists yet; relevant prior work is our open-source indexing/monitoring systems and contract projects (see Team's experience). The first milestone includes a decoding spike against a Polymesh testnet node to pin the exact event set before the schema is frozen.
- **What this project is NOT:** not a block explorer for all chain activity (scope is compliance-relevant events only); not a custodial or trading service; no token, no mainnet value handling; no closed-source components.

### Ecosystem Fit

- **Where it fits:** developer tooling / infrastructure for the identity & compliance layer — usable by asset issuers checking their own compliance history, by integrators verifying claim state, and by auditors reconstructing settlement timelines.
- **Target audience:** Polymesh developers, asset issuers' technical staff, and compliance tooling integrators.
- **Need it meets:** compliance state changes are currently hard to audit historically; there is no small open tool that answers "what claims did this identity hold at block N" or "how did this asset's compliance rules evolve".
- **Similar projects:** generic Substrate indexers (e.g., SubQuery-based Polymesh indexers maintained by the ecosystem) cover broad chain data. MeshIndex differs by being compliance-semantics-first: its schema models claims, compliance rules and settlement instructions as first-class objects with historical state queries, and it is intentionally small enough to self-host in one docker-compose command. If reviewers consider the overlap too large, we are open to rescoping to the historical-state query layer only.

## Team :busts_in_silhouette:

### Team members

- Team leader: Darkernity (solo applicant — design, development, documentation)

### Contact

- **Contact Name:** Darkernity
- **Contact Email:** dark.start.over@gmail.com
- **Website:** https://github.com/Darkernity

### Legal Structure

- **Registered Address:** N/A — individual applicant, no registered legal entity.
- **Registered Legal Entity:** N/A

### Team's experience

Independent builder/operator. Relevant public work: an open-source Soroban (Stellar) smart-contract project with a complete unit-test suite (github.com/Darkernity/orbit-receipts); a live agent service listed on NEAR's agent marketplace; a live x402/Solana agent storefront; and self-built production monitoring, alerting and data-pipeline systems operated daily for a multi-server fleet (liveness detection, deduplication, historical event stores) — the same engineering shape as this indexer. AI tools assist with drafting and review; design, implementation, testing and delivery are the applicant's own. No previous grant applications by this applicant.

### Team Code Repos

- https://github.com/Darkernity
- The project will be hosted at https://github.com/Darkernity/meshindex (created at Milestone 1 start)

GitHub accounts of team members:

- https://github.com/Darkernity

### Team LinkedIn Profiles (if available)

- N/A

## Development Status :open_book:

No implementation has started. Pre-application research: review of the Polymesh Grants Program process and template, the Grants Milestone Delivery process, and the Polymesh pallet surface (identity, compliance manager, asset, settlement) to scope the event set. The applicant's related prior systems (event indexing/monitoring) are described under Team's experience.

## Development Roadmap :nut_and_bolt:

### Overview

- **Total Estimated Duration:** 3 months
- **Full-Time Equivalent (FTE):** 1
- **Total Costs:** 9,500 USD (paid in POLYX)

### Milestone 1 — Event decoding and indexer core

- **Estimated duration:** 1 month
- **FTE:** 1
- **Costs:** 3,500 USD

| Number | Deliverable | Specification |
| -----: | ----------- | ------------- |
| 0a. | License | MIT |
| 0b. | Documentation | Inline docs plus a README describing architecture, the decoded event set, and how to run the indexer against a Polymesh testnet node. |
| 0c. | Testing Guide | Unit tests for decoders with recorded fixture blocks; guide explains how to run the suite. |
| 0d. | Docker | Dockerfile + docker-compose that starts indexer + PostgreSQL and begins indexing from a configurable block. |
| 1. | Feature: event decoding spike + schema | Written event inventory for identity/compliance/asset/settlement pallets with the exact variants decoded; PostgreSQL schema + migrations implementing it. |
| 2. | Feature: indexer core | Subscription-based indexer that backfills and follows head, writes the three event tables idempotently (safe re-runs), and exposes a health endpoint. |

### Milestone 2 — Query API and historical state views

- **Estimated duration:** 1 month
- **FTE:** 1
- **Costs:** 3,000 USD

| Number | Deliverable | Specification |
| -----: | ----------- | ------------- |
| 0a. | License | MIT |
| 0b. | Documentation | OpenAPI specification for all endpoints plus a usage tutorial with example queries. |
| 0c. | Testing Guide | Integration tests that index fixture blocks and assert API responses; run instructions included. |
| 0d. | Docker | docker-compose extended to run indexer + API together. |
| 1. | Feature: REST API | The four endpoint families listed in Project Details, with cursor pagination and block-height ("as of block N") queries. |
| 2. | Feature: derived state views | Per-identity claim timeline and per-asset compliance-rule history endpoints, derived from the event tables. |

### Milestone 3 — Explorer page, mainnet hardening, handover docs

- **Estimated duration:** 1 month
- **FTE:** 1
- **Costs:** 3,000 USD

| Number | Deliverable | Specification |
| -----: | ----------- | ------------- |
| 0a. | License | MIT |
| 0b. | Documentation | Operator guide (mainnet deployment, reindexing, backup) and a closing report. |
| 0c. | Testing Guide | Full suite (unit + integration) with CI configuration; instructions in README. |
| 0d. | Docker | Production-oriented compose file with pinned versions. |
| 0e. | Article | A published article explaining what MeshIndex does, how to self-host it, and worked examples of compliance-history queries. |
| 1. | Feature: explorer page | Minimal read-only web page: recent compliance events, identity view, asset view, settlement view. |
| 2. | Feature: mainnet run | Documented mainnet indexing run with a published snapshot of index height vs. chain head over a 7-day window as delivery evidence. |

## Future Plans

Short term: maintain the indexer against Polymesh runtime upgrades for at least 6 months after delivery, keep the public repo's issue tracker answered, and publish the article at delivery. Long term: if the tool proves useful, extend coverage to corporate actions and confidential-asset events as follow-up work (separate application if appropriate).

## Additional Information :heavy_plus_sign:

**How did you hear about the Grants Program?** Polymesh Website / GitHub Grants Program repository.

No other team has contributed financially to this project. The applicant has not previously applied for a Polymesh grant.
