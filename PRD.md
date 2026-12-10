# MVP specification and implementation status

This document is an update. See [the README](README.md) for demo and project status.

# Purpose

## Truth Verification As a Public Service

Parallax Drift is an MVP-level proof of concept for video publishing, direct creator payments, multi-model content analysis, and agent-assisted administration. Its verification panel uses
open-weight model families so that the evaluation approach can be inspected and reproduced. The project modifies content from [claude-code-factchecker](https://github.com/suchwow-sysadmin/claude-code-factchecker), adding model-voting and confidence outputs.

 The platform is intended to be censorship-resistant with respect to free speech, while also intolerant of internationally-defined exploitation and abuse. It prohibits
 CSAM, pornography, and other material defined
 by the [Content Policy FAQ](https://parallaxdrift.net/faq/content-policy). Since no foreseeable method exists to verify age and consent, uploads undergo analysis prohibiting pornography site-wide.

### Profit is the problem

We have concluded that the profit incentive itself is the root cause of many
media platform failures. Video is by far more resource-intensive than text or
audio, but it is also the format that most effectively captures human attention.
Platform operators have made hundreds of billions taking such an enomous chunk
of the ad revenue creators embed into their content that creators are now forced
to exhaust themselves not only supporting additional accounts on multiple social
media platforms each requiring supplemental content, but performing lengthy
in-video brand sponsorships that defeat the purpose of subscribing viewers
desiring to avoid being overwhelmed with advertising in the first place.

These platforms proliferate verifiably-false
and/or hateful content, preferring to grow rich upon a deluge of awful as audiences worldwide become more radicalized and
miseducated. Furthermore, authoritarians in many countries persecute creators and journalists daring to speak truth to power. De-platforming is a
permanent risk presenting irresolvable rupture to their income, visiblity, and audience outreach.

Parallax Drift rejects advertising as a means of income either for the platform
or for creators because advertising invariably injects bias.

The verification workflow adapts methods from
[claude-code-factchecker](https://github.com/suchwow-sysadmin/claude-code-factchecker). Misinformation and
hate speech (as-implemented, a "harm" tag with multiple subcategories) are
candidates for inclusion in the proposed Phase 2 tokenomics system, which is
intended to disincentivize problematic content and common attacks.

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

## Abuse resistance and CSAM prevention

Parallax Drift treats preventing the distribution of CSAM and other exploitation
as a core safety obligation: each upload receives computer-vision and text-based
safety screening, while the [Content Policy FAQ](https://parallaxdrift.net/faq/content-policy)
explains the wider prohibited-content and escalation rules.

Because no foreseeable technical approach can verify age and consent at scale,
pornography is prohibited sitewide; that is a safety boundary, not a moral
judgment about consensual adult sexuality.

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

Uploads go to IPFS storage while CIDs are exposed through gateway links. Livepeer permits video playback during the MVP. Uploads are currently limited to **ten minutes or less**.

Given the near-certain likelihood that someone will try, any content scanner failures permitting upload of illegal content are temporarily backstopped by granting human admins the contingent ability to hide illegal CIDs from the UI.

## Developer API: present, likely permanently unimplemented

Much effort has been spent both with and without AI assistance figuring out monetization strategies.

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
