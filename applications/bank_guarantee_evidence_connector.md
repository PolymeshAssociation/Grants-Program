# Bank Guarantee Evidence Connector

- **Team Name:** Trade Proto Inc.
- **Payment Address:** POLYX: (Polymesh address to be supplied on approval)
- **Level:** 2

## Project Overview 📄

### Overview

An open-source connector that turns a bank's authenticated SWIFT Category 7 messages into verifiable evidence that Polymesh assets and compliance rules can reference. It covers issuance, amendment, demand, release and non-extension of demand guarantees and standby letters of credit, with reliance limited to the named beneficiary.

Polymesh is built for regulated securities, and assets issued on it often depend on bank instruments that live only in bank systems. Today, the way an issuer, investor or compliance rule "knows" such an instrument exists is a PDF, a screenshot or a forwarded message, any of which can be altered, replayed or taken out of context. This connector replaces that with evidence driven by the bank's own authenticated messages.

The design ports the open evidence model we have proposed for the Canton Network (Canton Development Fund proposal #1121) to Polymesh.

### Project Details

**The evidence record**
- One record per bank undertaking, keyed to the issuing bank and the undertaking reference.
- A closed record can never be reissued.

**A lifecycle driven only by authenticated bank messages**

| Message | Meaning | Effect on the record |
|---|---|---|
| MT760 | Issuance | Creates the record |
| MT767 | Amendment | Changes amount and/or expiry |
| MT765 | Demand presented | Puts a demand pending; reliance stops |
| MT786 | Demand refused | Returns the record to live |
| MT769 | Reduction or release | Reduces the amount, or closes the record if nothing remains outstanding |
| MT785 | Non-extension notice | **Does not close the record:** it stays live until expiry |
| Bank expiry confirmation | Expired, no demand pending | Closes the record |

**Rules**
- **Nothing changes without a match.** A message drives a change only if it is authenticated and matched to the bank's confirmation. Otherwise it is refused.
- **Beneficiary-only reliance; no transfer.** A guarantee is a promise to a named party, so the record has no transfer function.
- **One exposure at a time.** A record can back only one reliance at once, and none while a demand is pending.

**Polymesh integration** (to be confirmed with the Polymesh team in milestone 1)
- Evidence records are linked to Polymesh identities: the issuing bank, the beneficiary and the verifier.
- Asset metadata or claims reference a live record, so issuers can show credit support and compliance rules can check that it is live before an action.

**Technology:** Polymesh SDK (TypeScript); a Category 7 message parser; automated tests, one per rule.

**Out of scope:**
- custody of funds or instruments;
- credit decisions;
- making any bank's systems or SWIFT connectivity part of the deliverable.

The connector consumes messages and confirmations that a bank or its authorised channel provides.

### Ecosystem Fit

- **Who it serves:** issuers of debt, structured products and trade-finance assets on Polymesh that rely on bank credit support, and the custodians and service providers who work with them.
- **The need:** regulated-asset issuers must evidence credit support to investors and regulators. Polymesh has identity and compliance built in, but no standard way to represent bank undertakings as verifiable evidence.
- **Similar work:** we are not aware of an equivalent on Polymesh. The design mirrors our open proposal for Canton, so implementations on both networks follow the same rules.

## Team 👥

### Team members

- Joshua Spooner, Founder & CEO (team lead and developer)
- Development partner (infrastructure and deployment, part-time)

### Contact

- **Contact name:** Joshua Spooner
- **Contact email:** hello@tradeproto.ai
- **Website:** https://tradeproto.ai

### Legal Structure

- **Registered legal entity:** Trade Proto Inc. (Wyoming C-corporation, USA)
- **Registered address:** to be supplied with the grant agreement

### Team's experience

Trade Proto builds verification infrastructure for real-world assets and trade finance:
- identity-gated ERC-3643 tokens live on Ethereum mainnet;
- DragonSeal cryptographic document sealing;
- an open bank-guarantee evidence standard proposed to the Canton Development Fund, with its design published.

### Team Code Repos

- https://github.com/canton-foundation/canton-dev-fund/pull/1121 (open-standard proposal)
- The connector will be developed in a public repository under Apache-2.0.

### Team LinkedIn Profiles (if available)

- Joshua Spooner: https://www.linkedin.com/in/joshua-spooner-a6701511b/

## Development Status 📖

- **Design:** the evidence model and lifecycle rules are specified and published.
  - Write-up: https://www.linkedin.com/pulse/bank-guarantees-verifiable-evidence-canton-trade-proto-z8f6c/
  - Proposal: Canton Development Fund #1121
- **Polymesh implementation:** not yet started. This grant funds it.

## Development Roadmap 🔩

### Overview

- **Total estimated duration:** 10 weeks
- **Full-time equivalent (FTE):** 1
- **Total costs:** USD 30,000 (paid in POLYX)

### Milestone 1: Specification and Polymesh data model

- **Estimated duration:** 3 weeks
- **FTE:** 1
- **Costs:** USD 8,000

| Number | Deliverable | Specification |
|---|---|---|
| 0a. | License | Apache 2.0 |
| 0b. | Documentation | Specification document covering the record, lifecycle, rules and the Polymesh mapping (identities, assets, claims and metadata) |
| 1. | Data model | Mapping of evidence records to Polymesh entities, reviewed with the Polymesh team |
| 2. | Test plan | One test per rule: unique record, closing only on discharge, MT785 stays live, beneficiary-only reliance, one exposure at a time, refusal without a match |

### Milestone 2: Reference implementation on testnet

- **Estimated duration:** 5 weeks
- **FTE:** 1
- **Costs:** USD 15,000

| Number | Deliverable | Specification |
|---|---|---|
| 0a. | License | Apache 2.0 |
| 0b. | Documentation | Inline code documentation and a setup guide |
| 0c. | Testing | Automated tests for every rule in the test plan |
| 1. | Message parser | Category 7 parser (MT760, MT767, MT765, MT786, MT769, MT785) producing structured lifecycle events |
| 2. | Connector | Applies authenticated, matched events to evidence records; refuses unmatched input |
| 3. | Polymesh integration | Evidence records linked to Polymesh identities and assets on testnet |

### Milestone 3: Documentation and integration example

- **Estimated duration:** 2 weeks
- **FTE:** 1
- **Costs:** USD 7,000

| Number | Deliverable | Specification |
|---|---|---|
| 0a. | License | Apache 2.0 |
| 0b. | Documentation | Developer guide and a tutorial |
| 1. | Integration example | An issuer referencing a live guarantee record from a Polymesh asset, end to end on testnet |
| 2. | Demo | A public walkthrough of the example |

## Future Plans

- Map ISO 20022 trade-services messages alongside SWIFT MT.
- Offer the connector to Polymesh issuers and service providers as part of Trade Proto's verification service.
- Keep the Polymesh and Canton implementations aligned to one set of rules.

## Additional Information ➕

- **How did you hear about the Grants Program?** Web research into RWA infrastructure grants.
- **Related work:** Canton Development Fund proposal #1121.
- **Token sale:** Trade Proto has not held a token sale.
- **Other funding:** this work has no other funding.
