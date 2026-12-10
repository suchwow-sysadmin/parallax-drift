# Parallax Drift

<p align="center">
  <a href="media/README.md"><img src="media/website_assets/hero-16x7.png" alt="Parallax Drift" width="100%"></a>
</p>

Parallax Drift is a working video-sharing MVP exploring an advertising-free way
to support creators, assess factual claims against retrieved evidence, and make
automated content judgments inspectable. It combines wallet identity, direct ETH
tipping, distributed-storage integrations and multi-model analysis; sustainable
economics and operational independence remain unfinished.

Most of this documentation has been written by an AI coding agent and then
reviewed by administrators.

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
high engagement. The MVP's tip button merely exercises a payment path; it is not
whatsoever the completed creator-compensation model. The
[Phase 2 roadmap](roadmap/README.md) plans that work.

### Alternative infrastructure must exist before users realize they need it

This is a complex project requiring extensive refinement, testing, and constant
security patching. Product-market fit has not yet been established. because the
point is not seeking profit.

**Censorship resistance is a design goal, not a demonstrated property of the
hosted MVP.** Hosting providers remain dependencies. During early operation,
admins can block content and gate the site as a backstop. Self-hosting and the
proposed independent operator network cannot automatically remove moderation
authority or guarantee shutdown resistance in every circumstance.

Future work includes defenses against coordinated AI-agent content floods,
identifying mass-produced “slop,” DNS resilience via the Ethereum Name Service,
and more. We expect the list of defensive features to grow pepetually. Amongst
our early primary concerns are abusive volume and manipulation. At this time we
do not regard AI-assisted media or creator agent initiated uploads as
problematic.

## Why work has stopped

This project is the result of 10+ years of brainstorming from entertainment
industry veterans. We realized that if advertising-reliant streaming and opaque
algorithms coincided with the emergence of AI, future human-originated creative
work would likely not only be devoid of economic value, but ruinous to any
arguments imploring a superintelligent AI to tolerate continued human existence.
On the other hand, the existence of strong AI models is the key to making a
project this complex realistically possible. If we truly are about to meet our
end, at least we can say we spent our last months working intensely to make the
world a better place.

### Major upgrades needed throughout but break everything

This MVP/PoC is the result of roughly nine months of development. The dependency
stack now needs major maintenance: migrating the CI/CD pipepline from Node 22 to
Node 24, the Dockerfile running the API is a travesty using Node 20, and the
frontend uses Next.js 14. All upgrade paths break major features in every part
of the stack. The wallet-stack dependencies occupy an ethers.js purgatorial
suburb of hell to the point it may be easier to simply re-write it.

### Security a huge priority

Such attention has been paid to security that a standalone localhost pentesting
environment was created, along with a forked red-team agent. It can be
configured for any number of agents to throw everything plus the kitchen sink at
it, but the project is now riddled with so many critical vulnerabilities that it
has a password gate.

We have a good idea of what we are up against and fully anticipate the onslaught
of malicious behavior, content abuse, and economics gaming that have
historically plagued other platforms.

### Unimplemented and unvalidated economics present a huge gap

All economic functions remain unimplemented, but detailed plans subjected to
adversarial review exist for the majority of planned functions. We acknowledge
that economics are not only the weakest part of the project, but make-or-break
regarding incentive structure.

### No governance tokens, no ICO tokens, no NFT scams

We specifically do not plan to release any kind of governance token or promote
any kind of ICO. We have not fully rejected incorporating a DAO, but we think it
unlikely due to common vulnerabilities, even after undergoing security
audits. Regular security audits are also likely too expensive and required too
often for a tiny budget to manage.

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

### Optional

## Custom agent-orchestration workflow

Each workstream has a worktree and sprint task list the roles coordinate with to eliminate scope creep and unnecessary test coverage. A Driver leads
the sprint; a **Practicality Gatekeeper** gates additions, defaulting to cutting or deferring new work. An Adversarial Verifier attempts to reproduce or
refute the implementation claims, while a Test Auditor examines tests that could pass despite broken behavior.

## Public-facing AI support agent

**Moderation Engine is an AI agent**, with intended scope including tech support, interactive onboarding for users unfamiliar with browser wallets, appeals, and eventually basic administration itself. The goal is to reduce human time on repetitive support tasks

Wallet onboarding has been written but not integrated.

## Blue-green deployment preparation

Included to-date are a runbook, failover, CI
preflight, etc. The
[CI readme](ci/README.md#blue-green-deployment-substantial-preparation-unfinished-integration)
describes what exists and what still needs connecting.

# What's not here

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
