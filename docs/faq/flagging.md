# Flagging & Quorum

How the Quorum of Five votes, what each verdict means, and what we do (and don't do) when content is flagged.

[Overview](/faq) · [Content Policy](/faq/content-policy) · [Payments](/faq/payments) · [Flagging & Quorum](/faq/flagging)

## What is the Quorum of Five?

Our content verification system. Five independent open-source AI models vote on every piece of content, classifying it as one of:

- VERIFIED FACT — 5/5 unanimous agreement
- VERIFIED FAKE — ≥3/5 majority
- VERIFIED ART — 3/5 majority

No single model controls the verdict. No proprietary models are used — only open-source, auditable models from different organizations.

## What kinds of content fall into each verdict?

Each top-level verdict covers a range of content types. The Quorum uses these descriptions to classify uploads:

- VERIFIED FACT — news reporting, documentaries, tutorials, lectures, peer-reviewed research, data visualization, and journalistic content based on verifiable facts, real events, or expert knowledge.
- VERIFIED FAKE — misinformation, disinformation, fabricated claims presented as fact, manipulated data, deliberate deception, and content that misleads. Does NOT include satire or clearly-labeled fiction (those are ART).
- VERIFIED ART — music, film, animation, comedy, satire, parody, vlogs, opinion pieces, editorial content, and any work where the primary intent is creative expression rather than factual claims.

A piece of content can also carry the HARM tag in parallel to the verdict. HARM has its own formal subcategories:

- INCITEMENT — calls to violence or imminent lawless action
- DEHUMANIZATION — denying personhood to a class of people
- DEFAMATION — false statements of fact about identifiable individuals
- HARASSMENT — targeted, sustained abuse of an individual
- ANTI-AI — content that incites violence or systemic harm against AI systems or their operators
- AMBIGUOUS — borderline content where models disagree on whether HARM applies

Surfacing these subcategories prevents the system from feeling arbitrary — every verdict has a reason, and every HARM tag has a named class.

## Which models are in the Quorum?

Llama 3.3 70B, Qwen3 32B, Mixtral 8x22B, DeepSeek-V3, and Command-R+. All open-source.

We deliberately exclude proprietary models (GPT-4, Claude, Gemini) because their operators can be pressured to alter outputs, and because their weights cannot be independently audited. The Quorum is designed to be auditable from the ground up.

## Can the Quorum be gamed?

It is designed to be resistant to manipulation. Five independent models from different organizations make coordinated bias unlikely — for an attacker to flip a verdict, they would need to compromise at least three of them.

We are building a commit-reveal voting mechanism (each model commits a hash of its vote before any model reveals) and on-chain attestations via EAS to add cryptographic proof and make tampering after-the-fact impossible.

## Does Parallax Drift remove content flagged as fake?

**No. We verify and label, we do not remove.** Users see the Quorum verdict and make their own decisions.

Automatic removal of "fake" content would make us censors — the exact problem we are solving. This approach also preserves our legal safe harbor under Section 230 (US) and the EU Digital Services Act's hosting-provider provisions.

Content removal is a separate concern from factuality. See the [Content Policy](/faq/content-policy) page for what gets removed and why.

## How is the Quorum trained on the cinema-vs-pornography distinction?

The five Quorum models are open-source frontier models. They are not fine-tuned by us — fine-tuning a frontier model is expensive and would undermine the "independent open-source models" design.

The cinema-vs-porn distinction is enforced through structured prompts and reference exemplars provided to each model at classification time. Each model receives the same prompt that defines the distinction (the primary-purpose test), the same set of public reference categories, and votes independently. The five votes are aggregated.

Because the verdict requires majority agreement across five independent models, no single model's edge-case judgment controls the outcome.

## How long does verification take?

Quorum runs typically take a few seconds for short text claims and up to a couple of minutes for longer videos that need multi-frame analysis. Verdict latency depends on the slowest model in the Quorum and on upstream model-host load.

## What does the moderation pipeline look like, end-to-end?

Order of operations on every upload:

1. Hash-match against known-bad content databases (CSAM, etc.)
2. Multi-frame NSFW vision check (graphic violence, sexual content)
3. Content extraction (audio transcription, OCR on text overlays)
4. Quorum classification on extracted claims (factual / fake / art)
5. Final moderation gate — pass / flag / remove

Steps 1, 2, and 5 are the moderation layer (covered in the [Content Policy](/faq/content-policy) page). Steps 3 and 4 are the Quorum layer (this page).

## How do I know what the Quorum actually said about a specific video?

Every verified upload has a public verdict surfaced on its video page — the FACTUAL / FAKE / ART tag, the per-model votes, and (when attestation is enabled) the on-chain reference.

If an attestation is anchored to Ethereum L1, anyone can independently verify the verdict from chain data without trusting our website. That's the entire point of the on-chain attestation tier.

## Can I appeal a verdict I think is wrong?

Yes. The Quorum is good but not infallible. If you believe a verdict is incorrect, email [parallax.drift@protonmail.com](mailto:parallax.drift@protonmail.com) with the video ID and your reasoning.

We log every Quorum run, including the inputs, the per-model votes, and the prompts used. A first-class appeals flow is coming; until then, email is the way to reach us and your message is reviewed against that same audit trail.

## Does the Quorum decide content removals?

No. The Quorum decides factuality. Content-policy enforcement runs on a separate moderation layer with vision models, hash-matching, and (for edge cases) individual review. The two systems are independent — a piece of content can be FACTUAL and still removed (e.g., factually accurate CSAM is still CSAM), or FAKE and still hosted (e.g., a satirical news article we label as fake but do not remove).

This separation is deliberate. It keeps the Quorum focused on factuality, where it has clear criteria, and moves removal decisions to a system where the criteria are bright-line legal and ethical rules.

## What is the HARM tag?

**HARM is a tag, not a verdict.** It runs in parallel to FACTUAL / FAKE / ART. Content can be FACTUAL+HARM, FAKE+HARM, or ART+HARM. The tag does not block publication. It changes the economics of uploading.

We refuse to be a censor. We also refuse to subsidize harm. The third path is to publish the content with the tag visible and to reduce the payout coefficient — so flooding the platform with tagged content is self-bankrupting, not net-positive.

The tag requires **4 of 5** Quorum members to agree. Documented dissent is preserved on every tag.

## When does HARM apply?

The Quorum tags content as HARM when it meets one or more of:

- **Hateful incitement** — directs violence, dehumanization, or mass exclusion at a group on the basis of race, ethnicity, religion, gender, sexual orientation, disability, or comparable protected category.
- **Targeted defamation** — false, demonstrably injurious claims about a named individual.
- **Coordinated harassment** — pattern, distribution, or uploader history matches known harassment-campaign signatures.
- **Dehumanizing categorical claims** — members of a group framed as subhuman, disposable, vermin, or otherwise outside the moral community.

## What does HARM NOT cover?

The tag is reserved for the criteria above. It does not apply to:

- Critique, including harsh critique, of public figures acting in their public capacity.
- Comedy, satire, or commentary that uses sharp language without categorical dehumanization.
- Academic, journalistic, or therapeutic discussion of hate speech as a phenomenon — including reproduction of specific examples for analysis.
- Religious or political speech that some audiences find offensive but does not meet the dehumanization, incitement, or defamation thresholds.

We refuse to be the arbiter of taste. The Quorum is the arbiter of provable harm.

## Can a HARM tag be appealed?

Yes. HARM appeals are anticipated to be the most-appealed determination on the platform, and the appeals process is the same one used for any other Quorum verdict — a fresh vote with the original dissent preserved as context.

Appeals do not pause the economic effect while pending. A successful appeal triggers retroactive recalculation; an unsuccessful appeal leaves the determination in place. This prevents appeal-as-stalling.

Question not answered here?

Email us at [parallax.drift@protonmail.com](mailto:parallax.drift@protonmail.com)
