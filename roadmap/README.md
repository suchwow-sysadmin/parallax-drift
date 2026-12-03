# Phase 2: proposed economics and tokenomics

[Project overview](../README.md) · [Implemented scope](../PRD.md)

**This roadmap is dormant and conditional. No dates, funded rewards, token launch or implementation commitment are implied.** It preserves the economic ideas and identifies decisions required before they could become an implementation plan.

“Tokenomics” here does not mean a new tradable platform token. The proposed direction uses existing ETH payment/bonding mechanisms and possible paid retrieval. There is no native token, ICO or exchange promised.

## Baseline: direct creator support

The MVP's direct wallet-to-wallet tipping path is distinct from platform revenue and reward distribution. Its intended allocation is 100% of the tip to the creator, with network transaction fees separate. A tip record is not necessarily a fully verified on-chain receipt when RPC validation fails.

There is no implemented common pool distributing creator, curator and operator rewards. Verification labels and HARM flags must not be described as already recalculating payments.

## Funding is an unresolved prerequisite

Earlier plans proposed developer verification-API revenue, Stripe billing and x402-related payments as funding mechanisms. **API productization was subsequently suspended.** Partial billing code is not an operating revenue source, and this roadmap does not revive that work.

Any restart must choose an approved funding source, define actual collected revenue net of refunds/fees/taxes and reserves, and cap distributions to funded liabilities. A theoretical incentive mechanism cannot fund itself simply by measuring engagement.

## Proposed sequence and decision gates

### 1. Establish anchor operators

Start with willing self-hosters and explicit service responsibilities before offering financial incentives. Define which media or metadata each operator stores, minimum retention, serving expectations, deletion/abuse obligations, and who pays bandwidth and storage bills.

Evidence needed before expansion: measured storage/egress costs, actual availability and retrieval behavior, documented failure/recovery procedures, and operator consent to the applicable policies. Existing storage integrations are not proof that this independent operator network exists.

### 2. Evaluate ETH bonds and paid retrieval

The proposal contemplates ETH-denominated operator bonds and x402-style retrieval payments. These require decisions about custody or contracts, accepted payment assets, settlement, replay prevention, failed-request refunds, withdrawal delays and bond release.

Before any bond or penalty system is implemented, define objective slashable behavior, evidence standards, challenge periods, appeals, administrator powers and key-loss handling. Obtain jurisdiction-specific legal advice and security review. Calling a payment a bond or using an HTTP payment protocol does not establish regulatory exemption or safety.

### 3. Measure useful serving

Later proof-of-serving work would distinguish legitimate delivery from self-requests, collusion, replay, fabricated receipts and duplicated rewards. Decide what a receipt proves, which parties attest it, how privacy-sensitive access data is minimized, and how independent checks detect dishonest reporting.

Acceptance should include adversarial attempts against the receipt/accounting boundary and a comparison between credited delivery and actual cost. No deployed serving-proof protocol or resistance benchmark is claimed today.

### 4. Introduce funded rewards only after accounting works

Define an auditable accounting period, eligible revenue, participant eligibility, payout floors, rounding, reserves, failed-payment handling and reconciliation. Dry-run allocations against a fixed dataset before settling real funds. Rewards remain conditional on available money and adopted policy, not a guaranteed return.

## Candidate pool allocation

An earlier proposal allocates a distributable pool as follows:

| Recipient | Proposed share |
| --- | --- |
| Creators | 70% |
| Curators | 15% |
| Treasury | 10% |
| Operators | 5% |

These percentages sum to 100% **of a pool whose definition still needs approval**. One source also defines the pool as `APIRevenueAllocation × 0.70`, then assigns creators 70% of that pool. Applying both factors gives creators 49% of the initial allocation. It is unresolved whether that is intended or an accidental duplicate allocation. Do not implement or advertise a settled payout formula until the denominator and each deduction are explicit.

The proposed 5% operator share must be tested against actual bandwidth/storage costs; it is not evidence that hosting is profitable. Direct creator tips remain separate unless an explicit future policy changes that boundary.

## Engagement and trust: design proposals, not deployed rules

The design explores weighted engagement, capped multiplicative viewer-trust factors, account age/activity, evidence of humanity and logarithmic stake weighting. It also explores time decay with a candidate rate of 0.005 per hour and an evergreen floor of 0.5. These are uncalibrated proposed parameters, not production settings or validated anti-abuse guarantees.

Before using them:

- Define each eligible event and prevent duplicate credit across sessions, wallets and devices.
- Decide whether zero stake should eliminate trust entirely; multiplicative stake factors can unintentionally exclude every non-staker.
- Define units and domain for logarithmic tip/stake terms. Naive logarithms can make tiny positive amounts contribute negative weight.
- Specify where caps, decay and evergreen floors apply, including aggregation order and period boundaries.
- Test repeated identities, purchased engagement, reciprocal rings and concentrated wealth against realistic budgets.
- Publish sensitivity analysis and distributional effects rather than unsupported claims about the cost of defeating the system.

No exact anti-Sybil effectiveness or reward estimate is asserted here; earlier numerical examples are not a substitute for independently checked accounting.

## Classification, HARM and appeals

An economic-policy proposal allows a coefficient between 0 and 1 to affect eligibility or rewards for classified material. The mapping from FAKE/HARM to that coefficient remains unspecified and unimplemented. Truth classification and HARM are separate signals; one must not silently substitute for the other.

For any future implementation, identify every consumer of the policy: creator allocation, curator allocation, operator serving incentives and treasury accounting. Decide whether funds are withheld or forfeited, what happens on missing evidence or model failure, and whether appeals affect only future periods or require historical recalculation.

Moderation Engine is the existing wallet-help AI agent and intended broader support and appeals contact, with a public persona distinct from the actual administrator's personal identity. Further support integration is deferred, and appeals handling remains unwritten. Before linking appeals to money, define human escalation, conflicts of interest, evidence retention, notification, decision authority and auditable resolution. An AI support persona does not eliminate operator responsibility or establish fair adjudication.

## Optional future source release

The [repository-separation plan](../contributing/README.md) is a separate prerequisite for public code contributions. It is unfinished. Releasing documentation now does not authorize private-code export, contract deployment, service provisioning or token issuance.

## What would justify resuming

A maintainer-approved scope, interested operators/contributors, a credible funding source, legal/security review where appropriate, explicit accounting rules, and evidence that the existing MVP can support the intended experiments. Until then, this is a documented research direction, not an active financial product or investment invitation.
