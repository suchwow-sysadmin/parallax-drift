# MVP specification and implementation status

This document replaces the early aspirational PRD with a source-backed
inventory. Read [the README](README.md) for demo access and project status.
Development is dormant; the items below are not commitments to new work.

## Purpose

### Truth Verification As a Public Service

Parallax Drift is a MVP-level PoC of a decentralized video publishing and
direct-to-creator micropayment platform using AI-quorum content analysis and
agentic platform administration assistance. In an attempt to solve the several
significant obstacles historically plaguing similar platforms, multi-model
content evaluation is performed for every upload to produce inspectable
classifications of factual claims, misinformation risk, and content identified
as hate speech (itself being subject to the Overton window and cultural
differences.) Automated "fact-checking" in practice is a significant challenge
that we are attempting to establish as possible, reliable, and transparently
reproducible, with our bar for a "factual" tag unanimous model consensus that
even takes into account failover situations with fewer than 5 quorum models
operating. Model consensus is not necessarily proof that a claim is true; one of
the major goals of this platform is to systematically eliminate "fake news"
through an implementation as bias-free as possible, but we also must issue the
caveat that even the current implementation could be flawed, as well as future
bugs, mistakes and hacks incorrectly categorizing content. We seek feedback,
suggestions, and assistance identifying such faults throughout the platform,
realizing this current presentation is conceptual.

The upload path applies safety screening and can block or flag prohibited
content; screening is not a guarantee that all CSAM or illegal-everywhere
content is detected. All evaluating AI models are strictly open-source: their
publicly available weights and licenses let others inspect the model choices and
reproduce the evaluation approach rather than rely on opaque proprietary
systems. Openness mitigates, but does not eliminate, model bias.

### Not For Profit

We have concluded that the profit incentive itself is the root cause of many
media platform failures. Video is by far more resource-intensive than text or
audio, but it is also the format that most effectively captures human attention.
Platform operators have made hundreds of billions taking such an enomous chunk
of the ad revenue creators embed into their content that creators are now forced
to exhaust themselves not only supporting additional accounts on multiple social
media platforms each requiring supplemental content, but performing lengthy
in-video brand sponsorships that defeat the purpose of subscribing viewers
desiring to avoid being overwhelmed with advertising in the first place. These
platforms make little to no effort to address an explosion of verifiably-false
and/or hateful content, preferring to grow rich upon the deluge of maliciously
false, regressive content as audiences worldwide become more radicalized and
miseducated. Furthermore, authoritarians in many countries persecute creators -
especially journalists - who dare to speak truth to power, with de-platforming a
permanent risk that for many is an irresolvable rupture to their income,
algorithmic visiblity, and audience outreach.

Now creators have to contend with AI fighting for the blessing of the algorithm,
as the value of human-originated creative work drifts downward to zero. As the
formation of a non-profit entity poses signifcant but surmountable IRL obstacles
regarding juridiction, by setting up the platform on a minimal-profit model, we
hope to 1) solve truth-verification-as-a-service (potentially packaging this up
)

Parallax Drift rejects advertising as a means of income either for the platform
or for creators because advertising invariably injects bias. The incentives that
drive such a profit model have proven deeply detrimental to the world. Being
beholden to advertisers negatively affects creators via withdrawn sponsorship,
de-platforming, and in some regions, the government itself persecutes creators.
We think that a content platform best supports free speech by straddling the
line between arbitrary "fake news" and human trafficking. AI makes this
possible.

The verification workflow adapts the claim-and-evidence taxonomy from
[claude-code-factchecker](https://github.com/suchwow-sysadmin/claude-code-factchecker),
expanded to be agent-agnostic along with other modifications. Misinformation and
hate speech (as-implemented, a "harm" tag with multiple subcategories) are
candidates for inclusion in the proposed Phase 2 tokenomics system, which is
intended to disincentivize problematic content and common attacks previously
experienced by similar platforms. Published videos surface the resulting model
classification, including a visible FAKE badge where applicable.

Because there is no existing or anticipated technical method to verify both age
and consent at scale, pornographic content is strictly prohitibted. Please see
the FAQ's Content Policy for elaboration.

## Goals

## User Flow

Users interact using Ethereum L1 wallet-based identity and

Creators publish and manage videos; viewers discover and assess them;
administrators review safety and classification outcomes. A developer
verification API also exists in source, but commercial API development is
suspended.

## Implemented application flows

| Area               | Source-connected behavior                                                                                                            | Boundary                                                                                                                                                        |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Identity           | Sign-In with Ethereum nonce/signature verification, JWT sessions, authenticated requests, admin status                               | Login is a signature flow, not a required blockchain transaction. Nonces are process-local; logout clears client state rather than revoking every issued token. |
| Upload             | Authenticated upload setup, direct resumable TUS transfer to Livepeer, database record, webhook/status reconciliation                | Ten-minute cap. Browser upload completion does not establish completed processing or verification. An alternative direct-upload endpoint is a stub.             |
| Discovery          | Paginated listings, sorting, creator and classification filters, PostgreSQL full-text search                                         | Public listings exclude blocked content; flagged or pending does not necessarily mean hidden.                                                                   |
| Playback           | Video detail, playback resolution, available Storj fallback, view tracking, creator details                                          | Availability depends on backing services. Premium-payment enforcement remains incomplete.                                                                       |
| Creator management | Creator pages, dashboard listings, authenticated deletion and storage-cleanup paths                                                  | Cleanup code is not proof that every external copy disappears.                                                                                                  |
| Tipping            | Wallet sends ETH directly; backend records transaction hashes and validates transfer fields when RPC permits                         | A recorded tip can remain unverified after RPC/indexing failures.                                                                                               |
| Extraction         | Asset download, FFmpeg audio/frame extraction, transcription, sampled-frame description                                              | Sampling is not exhaustive visual review; partial or failed extraction can invoke fallback analysis.                                                            |
| Verification       | Shared multi-model engine, optional retrieved fact-check evidence, persisted classification/votes/transcript, visible vote breakdown | Evidence generation may fail or be unavailable; agreement is not factual certainty.                                                                             |
| Safety             | Initial text moderation, visual safety screening, blocked/flagged states, admin review                                               | Model screening cannot guarantee safety or legality. Error paths can leave pending or flagged states.                                                           |
| Administration     | Statistics, filtered queue, approve/block/flag actions, audit trail, deletion, stuck-item recovery and manual re-verification        | No staffing or response-time guarantee.                                                                                                                         |
| Site gate          | Administrative emergency state and frontend redirection to a gate                                                                    | Not a shutdown of all backend API operations.                                                                                                                   |

## Verification rules

The design targets five logical voting slots with provider fallbacks on selected
slots. Credentials, provider availability and successful parsing determine
actual participation. Model families and hosting providers are not equivalent
measures of independence.

| Outcome    | Rule in the inspected implementation                           | With five valid responses |
| ---------- | -------------------------------------------------------------- | ------------------------- |
| FACTUAL    | All responding models agree, with at least three responses     | 5/5                       |
| FAKE       | At least 60% and at least three votes                          | 3/5                       |
| ART        | At least 60%, within the minimum-three-response consensus path | 3/5                       |
| Unverified | Too few responses or no qualifying classification              | Includes split verdicts   |
| HARM       | Separate signal: at least 75% and at least three votes         | 4/5                       |

Degraded operation can produce FACTUAL at 3/3 or 4/4. Do not interpret its badge
as proof that five models responded. HARM is independent of FACTUAL/FAKE/ART,
not a fourth truth classification. A FAKE verdict flags content for
administrative review without downgrading an existing blocked state.

## Storage and delivery

A compromise has been made to rely on Livepeer as the primary
media-processing/delivery integration during these early project phases, as
video remains such a challenging medium to decentralize that we wish to first
validate the economics. Upload creation requests IPFS storage; returned CIDs can
be persisted and exposed through gateway links. Storj backup with signed
fallback URLs was architected to run separately after safety screening but never
implemented. None of these paths guarantees that every upload has every copy or
that pinning lasts forever.

Production is intended to be fully self-hosted to maintain platform resilience
and independence. This is a future operating model, not a description of the
MVP's current hosted services.

MVP uploads are limited to **ten minutes or less**. The maximum at scale remains
undetermined, but significant inference, storage and bandwidth costs are
expected to require a hard cutoff. IPFS retrieval performance depends on
pinning, gateways, caching and peers; a production playback strategy must
address latency and throughput separately from content addressing.

## Developer API: present, not a finished commercial product

This was developed as a funding pool support mechanism, with any overage going
to full-time developers, AI inference, and administration costs. It is the only
part of the codebase intended to have any connection to IRL identities and
traditional payment infrastructure. It remains untested and undeployed.

The registered verification endpoint accepts metadata and transcript text,
authenticates API keys, checks quotas, runs shared analysis, and records usage.
Its result includes classification and model reasoning. Response-level evidence
counters are placeholder zeros; commit-reveal and EAS attestation fields are
null placeholders.

An administrative corrections API can append corrections, clarifications and
context to an existing verification request without rewriting the original
result. Consumers retrieve that history separately. This is not a public
video-appeals UI or a completed Moderation Engine support workflow.

Stripe routes cover plan listing, usage, checkout, customer portal and
signature-checked webhooks. Key provisioning, subscription-tier synchronization,
cancellation handling, dunning and metered reporting remain incomplete. These
are developer-API subscription paths, not creator subscriptions. Their presence
does not override the later decision to suspend API productization.

## Support, appeals and policy

See the extensive [FAQ](https://parallaxdrift.net/faq), especially
[flagging](https://parallaxdrift.net/faq/flagging),
[content policy](https://parallaxdrift.net/faq/content-policy), and
[payments](https://parallaxdrift.net/faq/payments). Demo access may be required;
policy prose should not be read as runtime evidence.

Moderation Engine is the existing wallet-help AI agent and the intended broader
support and appeals persona, designed to keep the actual administrator's
personal identity out of routine exchanges. Support-bot code exists for future
integration; further integration is intentionally deferred. **Appeals handling
remains unwritten.**

Future abuse prevention includes defenses against coordinated AI-agent upload
floods and identifying mass-produced “slop” beyond the MVP's limited abuse
controls. This is not a ban on agents uploading for creators or on AI-assisted
creation: the aim is to sustain the value of human creative work without
advertising or incentives that reward flooding the platform.

## Incomplete or excluded

### Incomplete

- Inference cost management: complete on-demand GPU provisioning, endpoint
  registration, idle shutdown and restart.
- Production cryptographic attestations of verification results.
- Automated appeal handling, escalation, resolution and reward recalculation.
- Creator subscriptions and enforced premium playback access.

### Excluded

- Native platform tokens, bonded operator contracts, reward distribution and
  serving proofs.
- A published, independently runnable application-source repository.

## Evidence boundary

Inventory basis: private GitLab `stage` commit
`cba197651a813f1fd76222d5eefd87da6f6b894d`. Relevant source owners are the API
route registrations and
auth/upload/video/creator/admin/verify/billing/corrections/platform routes; the
shared auth, quorum, moderation, extraction and storage packages; and their
corresponding web pages/components. These names identify the inspected
boundaries, not publicly supplied source files.

Current live deployment, credentials, webhook delivery, payment completion,
provider health and security posture remain in a dormant state as of
October 2026. This is merely documentation of what currently exists as well as
what has been planned.
