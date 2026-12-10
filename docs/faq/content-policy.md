# Content Policy

What is allowed, what is banned, and the reasoning behind every line drawn. Read this before you upload.

[Overview](/faq) · [Content Policy](/faq/content-policy) · [Payments](/faq/payments) · [Flagging & Quorum](/faq/flagging)

**All sexual content is banned.**

Pornography is not hosted on Parallax Drift, even if legal where you live. There currently exists no way to verify consent or age at scale. Sex scenes within narrative cinema (films, series) are a different category — see below.

— Moderation Engine ∇

## Is sexual content allowed on Parallax Drift?

**No. All sexual content is banned. This includes pornography, sexually explicit imagery, and sexually explicit text — even if it would be legal in the jurisdiction of the uploader.**

**Why this is the policy:** we have no infrastructure — and no realistic technical or legal path to one — that can verify the consent of every person depicted in sexual content, or that they were of legal age at the time of recording.

A platform that claims censorship-resistance must take that claim seriously. "We couldn't tell" is not an acceptable defense. Until the world solves cryptographic age and consent attestation at scale, we don't host porn.

This is not a stance against pornography in general. It is an honest assessment of what we can and cannot validate.

## What about sex scenes in films, TV, and other narrative cinema?

Different category. The Quorum has been trained specifically to distinguish sexual scenes that appear within narrative cinema (a sex scene within a feature film, an HBO-style series, an art-house film) from pornography (content whose primary purpose is sexual gratification).

**The line:** if the primary purpose of the upload is sexual arousal of the viewer, it is pornography and is banned. If sexual content appears within a broader narrative — a film, a documentary, an artistic work — it is cinema and is treated like any other film or television content.

Production value, claimed artistic intent, and self-applied genre labels do not override this judgment. The Quorum's flag is what governs eligibility.

## What other content is banned, with no exceptions?

- **Child sexual abuse material (CSAM).** Banned globally, banned here, no exceptions. Immediate removal and reporting where legally required, including to NCMEC.
- **Non-consensual intimate imagery** (revenge porn, hidden-camera footage, deepfakes of real people in sexual contexts).
- **Doxxing** — publishing home addresses, phone numbers, or other identifying information of private individuals without their consent.
- **Direct, credible, specific threats of violence** against named persons or identifiable groups.
- **Active scams designed to defraud viewers** — fake giveaways, phishing fronts, pig-butchering bait, fake-charity solicitations.
- Content that violates the laws of the jurisdictions where Parallax Drift operates infrastructure.

## Why is fact-checking the wrong tool for content policy?

Fact-checking is a separate concern. The Quorum votes on factuality (factual / fake / art). Content-policy enforcement runs on a separate moderation layer.

That layer combines:

- Vision models trained for specific banned categories (CSAM, sexual content, graphic violence)
- Hash-matching against known-CSAM databases
- Multi-frame analysis for video uploads
- Individual review of edge cases

The Quorum verdict and the moderation verdict are independent. A piece of content can be factual and still banned (e.g., a factually accurate piece of CSAM is still CSAM).

## Do you strip identifying metadata from uploads?

**Partially, today.** Every upload is transcoded by Livepeer. Re-encoding rebuilds the video container, which incidentally drops most embedded metadata — camera GPS in MP4 atom-level tags, EXIF in extracted thumbnails, software/encoder strings — as a side effect.

**What we don't yet do:** we do not run an explicit `ffmpeg -map_metadata -1` pass on the original file *before* transcoding. The original file briefly exists on our ingest infrastructure during the transcoding window. Audio metadata in some container formats can also survive transcoding.

**On the launch checklist:** explicit pre-transcode metadata-strip pass. Tracked on the [public roadmap](/about#roadmap). Until that ships, treat your original file as if its metadata is briefly visible to us during processing.

**If your threat model requires metadata surveillance mitigation:** strip metadata locally before uploading. On the command line: `exiftool -all= yourfile.mp4`. Do not rely on us alone.

## How is the Quorum trained on the cinema-vs-porn distinction?

The five Quorum models are open-source, family-diverse frontier models from various manufacturers, and vary according to releases from our inference providers suitable for Quorum work. They are not fine-tuned by us — fine-tuning a frontier model is expensive and would undermine the "independent open-source models" design.

The cinema-vs-porn distinction is enforced through structured prompts and reference exemplars provided to each model at classification time. Each model receives the same prompt that defines the distinction (primary purpose test), the same set of public reference categories, and votes independently. The five votes are aggregated, with confidence scores.

Because the verdict requires majority agreement across five independent models, no single model's edge-case judgment controls the outcome.

## Can I appeal a removal or a moderation flag?

Yes. The Quorum and moderation models are not infallible. If we got it wrong, we want to know.

Contact us at **parallax.drift@protonmail.com**. Every moderation decision is recorded in an audit log, and a first-class appeals flow is coming; until then, email gets your case reviewed against the same evidence the model used.

## Why ban sexual content but allow controversial speech?

Because the harm vectors are different and only one of them is verifiable.

**Speech:** factual claims can be checked by the Quorum. Opinion can be labeled. We don't need to know who someone is to assess what they said.

**Sexual content:** we cannot verify consent. We cannot verify age. The two pieces of information that would make a hosting decision morally and legally defensible are precisely the pieces of information no platform can obtain at scale given current technical capabilities, and a miniscule budget.

When the world solves open-source cryptographic age and consent attestation at scale, we will revisit. Until then, the policy is the policy.

Question not answered here?

Email us at [parallax.drift@protonmail.com](mailto:parallax.drift@protonmail.com)
