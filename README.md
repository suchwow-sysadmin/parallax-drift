# Parallax Drift

<p align="center">
  <a href="media/README.md"><img src="media/website_assets/hero-16x7.png" alt="Parallax Drift" width="100%"></a>
</p>

Parallax Drift is a working video-sharing MVP exploring an advertising-free way
to support creators, assess factual claims against retrieved evidence, and make
automated content judgments inspectable. It combines wallet identity, direct ETH
tipping, distributed-storage integrations and multi-model analysis; sustainable
economics and operational independence remain unfinished.

Most of this documentation has been written by an AI coding agent after review
by administrators.

## Development is dormant

This is a documentation repository, not a source-code release or an actively
maintained service offering. It records what has been built, what remains
incomplete, and directions that future contributors could explore if development
resumes.

### Why this is documentation-only

Our reasoning is to safeguard parts of the codebase subject to abuse, due to the
historical tendency for similar platforms to immediately attract
illegal-everywhere content and malicious behavior. We strive to be as
transparent as possible while also protecting the platform and keeping our
options open regarding the as-yet-unvalidated economics model. Hosting/inference
costs add up, constant patches and bugfixing are estimated to require at least 2
full-time developers, and common methods such as VC financing are not an option.

A specific plan exists to cleanly separate open-sourced code for transparency
and reproducibility of bias-prone functions.

Business entities are yet unformed, but our long-term intention is that any
jurisdiction handling legal entity formation, payments, and infrastructure would
be located in the EU.

# Starting point

Start with the **[recorded MVP demonstration](media/README.md)**: wallet
sign-in, video upload, visible model votes, IPFS retrieval and direct ETH
tipping. The reviewed public recording is included in this repository.

A live MVP remains at **[parallaxdrift.net](https://parallaxdrift.net)**, behind
a password gate. **Serious inquiries only: please reach out to the repository
maintainer to request access.**

## Follow an upload through the system

After wallet sign-in, a creator uploads a video. The backend processes the media
into a transcript and sampled-frame descriptions, applies safety screening, and
retrieves evidence for factual claims when available. Five logical model slots
assess the shared material and return individual classifications, reasoning and
confidence scores. The application records the resulting FACTUAL, FAKE, ART or
unverified classification, with HARM tags evaluated separately, and exposes the
votes alongside playback.

The **[two upload-flow diagrams](diagrams/README.md)** show the processing
stages, failure paths and decision rules in detail. Model agreement is not
certainty: the useful output is an assessment readers can examine, including
disagreement and missing evidence. Open models can support inspection and
reproducibility; they do not eliminate bias.

### 1. Upload admission, media processing and safety screening

[![Upload admission, media processing and visual safety screening, in two stacked horizontal panels](diagrams/upload-flows-1.png)](diagrams/upload-flows-1.svg)

Read each panel left to right, starting at the top.
[Open the full-size SVG](diagrams/upload-flows-1.svg) to inspect individual
steps.

### 2. Evidence, model votes and recorded classifications

[![Evidence retrieval, independent model votes, consensus and HARM tagging, in two stacked horizontal panels](diagrams/upload-flows-2.png)](diagrams/upload-flows-2.svg)

[Open the full-size SVG](diagrams/upload-flows-2.svg) for details. Dashed
economic-integration paths describe future work; the
[diagram guide](diagrams/README.md) includes editable Mermaid sources and
decision-rule explanations.

## Why this was built

What would video publishing look like if advertising did not determine who gets
paid, and a platform's judgment of truth could be inspected rather than simply
accepted?

Parallax Drift explores that question through direct payments, visible model
votes, and alternatives to dependence on a single media host. The name reflects
a difficulty at the heart of the project: perspective affects how people
identify facts, but disagreement does not make evidence irrelevant. The goal is
to outsource some of the work of assessing truth to a machine majority, humans
having demonstrated considerable difficulty with it. The votes, evidence and
disagreements remain visible and open to challenge.

Video is the starting point because it combines demanding delivery costs with
persuasive power. The unresolved problem is paying both creators and the people
who store and serve their work without recreating advertising-driven incentives.
The MVP's tip button merely exercises a payment path; it is not whatsoever the
completed creator-compensation model. The [Phase 2 roadmap](roadmap/README.md)
plans out that unfinished work.

**Alternative infrastructure needs to exist before people urgently need it.**
Building, testing and establishing trust in a publishing platform takes time;
losing access to an existing platform can happen much faster. That is the reason
to explore alternatives while existing services still work, rather than waiting
for a crisis to begin.

Product-market fit has not been established. This is an infrastructure
experiment, not evidence of validated demand: can an advertising-free video
platform fund creators, verification and delivery without rewarding
misinformation or content floods? The MVP implements parts of that experiment;
adoption and sustainable economics remain open questions.

**Censorship resistance is a design goal, not a demonstrated property of the
hosted MVP.** Hosting providers remain dependencies, and administrators can
block or remove content and gate the site as a backstop during early operation.
Full self-hosting and the proposed independent operator network aim to reduce
dependence on single providers and operators; neither automatically removes
moderation authority or guarantees resistance to shutdown.

Future work includes defenses against coordinated AI-agent content floods and
identifying mass-produced “slop,” building beyond the MVP's limited abuse
controls. The target is abusive volume and manipulation—not agents uploading on
a creator's behalf or AI-assisted creation—with the aim of restoring value to
human creative work through an advertising-free cycle that sustains creators and
platform costs.

Development is dormant because it became impossible to both advance planned
features and keep up with security patches within the project's available
capacity. Security is particularly critical given the malicious attention a
platform of this kind is expected to attract; resuming development requires
sustainable capacity for that work, not just feature development. Future
collaboration could focus on adversarial evaluation of model panels,
decentralized video delivery, accessible alternatives to DNS, trust-and-safety
pipelines, and payment-contract security. Evidence that an approach cannot work
is useful too.

The MVP grew out of roughly nine months of development. Its runtime and
dependency stack now needs renewed maintenance: the documented snapshot uses
Node 22 in CI, while the API Dockerfile uses Node 20 and the frontend uses
Next.js 14. The planned remediation spans breaking major-version upgrades and
compatibility work across the frontend framework, React and monitoring
integrations, alongside wallet-stack dependency updates.

## Explore the project

- [MVP feature specification and implementation boundaries](PRD.md)
- [Upload pipeline: two detailed Mermaid diagrams](diagrams/README.md)
- [CI/CD pipeline: jobs, security checks, database safeguards, and deployment boundaries](ci/README.md)
- [Historical GitLab pipeline YAML](evidence/gitlab-ci.snapshot.yml)
- [Phase 2 economics and tokenomics roadmap](roadmap/README.md)
- [Future contributions and optional source-repository separation](contributing/README.md)

The application has an extensive
**[FAQ section](https://parallaxdrift.net/faq)** covering
[content policy](https://parallaxdrift.net/faq/content-policy),
[flagging and appeals](https://parallaxdrift.net/faq/flagging), and
[payments](https://parallaxdrift.net/faq/payments). These pages may require demo
access. Some FAQ material describes intended policy or future functionality; use
this repository's implementation-status distinctions when assessing what has
actually been built.

## What the MVP implements

Creators authenticate with an Ethereum wallet, upload videos of **up to ten
minutes** through a resumable upload flow, manage their uploads, and receive
direct ETH tips. Viewers can browse, search, filter classifications, visit
creator pages, and play videos with verification details alongside the content.
The maximum length at scale is undecided; inference, storage and delivery costs
are expected to require a hard cutoff.

Uploaded video is processed into transcript and sampled-frame signals. A shared
verification engine asks multiple model families to classify the material as
FACTUAL, FAKE, or ART; inconclusive or insufficient participation produces an
unverified result. The UI exposes individual votes and reasoning rather than
presenting consensus as a guarantee of truth. A separate HARM signal and
administrative moderation workflow address safety and review.

The MVP uses Livepeer for video processing and delivery and exposes IPFS links
when a CID is available. Storj backup/fallback is part of the storage design.
**The intended production direction is full self-hosting for platform resilience
and independence**, rather than permanent dependence on the MVP's hosted
services. IPFS retrieval alone does not replace a low-latency playback and
delivery strategy.

Blue-green deployment preparation includes a strategy, operational runbook, CI
preflight, smoke checks and recovery helpers. Traffic switching and automatic
recovery remain unfinished; the
[CI/CD account](ci/README.md#blue-green-deployment-substantial-preparation-unfinished-integration)
describes what exists and what still needs connecting.

## A custom agent-orchestration workflow

Development also produced a project-specific orchestration workflow, used with
Maestri, that separates implementation from scope control and verification. Each
approved workstream has a branch and merge-request boundary. A Driver implements
the change; a **Practicality Gatekeeper** challenges whether it belongs in
scope, defaulting to cutting or deferring additions unless they block existing
functionality or the pipeline. An Adversarial Verifier attempts to reproduce or
refute the implementation claims, while a Test Auditor examines test and
pipeline changes for checks that could pass despite broken behavior.

Off-plan discoveries are recorded for explicit review instead of becoming
unsolicited fixes. Sign-offs apply to the exact reviewed commit and must be
renewed after further changes. This workflow is part of the project's
engineering approach, separate from both the video-verification model panel and
the public-facing Moderation Engine; it does not remove the need for ongoing
security maintenance.

## Moderation Engine: the public-facing AI agent

**Moderation Engine is an AI agent**, intended to serve as the project's
public-facing support and appeals contact. Its design places an agent persona
between routine user interactions and the actual administrator's personal
identity. The intended remit includes support questions and appeals across
moderation-related situations; it is not a claim that there is no accountable
human operator or that the agent guarantees anonymity.

The existing wallet-help service is Moderation Engine. Support-bot code is
available for future integration, but no additional integration is planned
during this pause. **The appeals workflow remains unwritten**, including intake,
escalation, resolution and any downstream reward recalculation. The
upload-screening backend is a separate responsibility from this public-facing
agent.

## What's not found here

There is no native platform token, token sale, deployed reward-distribution
economy, completed creator-subscription system, or published runnable
application source here. Developer API billing is partial; API productization is
suspended. Arweave is no longer part of the supported direction. Automated
appeals settlement, cryptographic verification attestations, and on-demand GPU
lifecycle management are not established MVP capabilities.

Interested in evaluating factuality and model disagreement, testing adversarial
abuse scenarios, or investigating sustainable video-delivery economics? Open an
issue in this repository describing a specific question or experiment, or
contact the maintainer. Documentation corrections and expressions of interest in
a future curated source release are welcome too. There is no active delivery
schedule, guaranteed support, or commitment to restart development; resuming
requires capacity for ongoing security maintenance as well as features.

## Documentation basis

Prepared November 27, 2026. Feature and CI descriptions were inspected against
the private GitLab `stage` snapshot `cba197651a813f1fd76222d5eefd87da6f6b894d`
(September 14, 2026), as requested by the maintainer. Later maintainer decisions
govern dormancy, deferred source release, suspended API productization, and
removal of Arweave. This snapshot is not a claim about the exact currently
deployed revision or model roster.

Older architecture and agent-specification files in this public repository
remain historical unless separately revised; this README and the linked status
documents supersede conflicting capability claims in those files.
