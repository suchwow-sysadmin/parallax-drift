# From upload to a recorded verdict

Two diagrams follow one upload: **admission and safety**, then **evidence and verification**. They describe inspected `stage` source, not a fresh production execution. The diagrams deliberately separate media readiness, moderation status, verification classification, and HARM: these are different state dimensions.

The landscape exports use Mermaid's **Neo Dark** theme. Each diagram has **two horizontal panels stacked vertically**: read the top panel left to right, then the bottom panel left to right. Numbered continuation markers connect the panels. Dashed arrows distinguish context or future work. The expanded source below preserves the full graph; the exported panel sources record the landscape layout.

## 1. Upload admission, media processing, and visual safety

[Open the zoomable SVG](upload-flows-1.svg). The editable Mermaid source follows.

![Upload admission and safety, two stacked horizontal panels](upload-flows-1.png)

Panel sources: [upper](upload-1-upper.mmd), [lower](upload-1-lower.mmd).

<details>
<summary>Expanded Mermaid source</summary>

```mermaid
---
title: Upload admission and sampled-frame safety screening
config:
  theme: neo-dark
---
flowchart TD
    A["User clicks Upload video<br/>Selects file; supplies title and description"] --> B["Browser requests an upload URL<br/>Authenticated API request"]
    B --> C{"JWT, rate limit and<br/>request schema accepted?"}
    C -->|No| R["Reject request<br/>No upload URL issued"]
    C -->|Yes| D["Resolve or create wallet-linked user<br/>Moderate title and description"]
    D --> E["Text moderation model with provider failover<br/>Context-aware safety scores and reasoning"]
    E --> F{"Moderation action?"}
    F -->|Block| R
    F -->|Allow| G["Initial moderation status: approved"]
    F -->|Flag or review| H["Initial moderation status: flagged"]
    F -->|Thrown failure| I["Initial moderation status: pending<br/>Upload request may continue"]
    G --> J["Create Livepeer asset<br/>Save video record: processing<br/>Return video ID and TUS endpoint"]
    H --> J
    I --> J
    J --> K["Browser sends video directly to Livepeer<br/>Resumable TUS transfer; API does not relay bytes"]
    K --> L["Livepeer processes video<br/>Playback identifier and media metadata become available"]
    L --> M["Webhook readiness handler<br/>Update asset state and invoke post-processing"]
    N["Status reconciliation can recover<br/>ready videos missing a quorum result"] --> M
    M --> O{"Atomic database claim acquired?<br/>Null or stale claim eligible"}
    O -->|No| P["Another handler owns processing<br/>Skip duplicate invocation"]
    O -->|Yes| Q{"Known asset duration<br/>exceeds 600 seconds?"}
    Q -->|Yes| X["Block video and stop this pipeline"]
    Q -->|No or unknown| S["Download asset to temporary workspace<br/>Probe media; extract audio and sampled frames"]
    S --> T["On successful extraction:<br/>transcribe audio and describe frames in parallel<br/>Frame sampling: 15-second intervals, jitter, cap 60"]
    T --> U["Visual safety model examines sampled images<br/>Batches of four; nudity, explicit and CSAM scores"]
    S -->|Whole extraction fails| V["Resolve playback URL<br/>Use CDN thumbnail-only safety fallback"]
    V --> U
    U --> W{"Any CSAM score at least 0.3<br/>or maximum safety score at least 0.7?"}
    W -->|Yes| X
    W -->|No| Y{"Aggregated safety result flagged?"}
    Y -->|Yes| Z["Persist flagged moderation status<br/>Continue analysis for review"]
    Y -->|No| AA["No new visual restriction<br/>Preserve earlier moderation state"]
    Z --> AB["Continue to Diagram 2<br/>Carry available extracted signals"]
    AA --> AB
    AC["Non-CSAM context allowances:<br/>classical artistic nudity capped at 0.5;<br/>medical or educational context capped at 0.4"] -.-> U
    AD["CSAM prompt has no context exception<br/>A model score is not a legal finding<br/>Sampling cannot establish absence"] -.-> W
  class A,B,C,D,J,K,L,M,O,Q,S,T,V process
  class E,U model
  class F,H,I,N,P,Y,Z,AC,AD caution
  class R,X stop
  class G,AA,AB result
```

</details>

**Read this as implemented, not as an idealized safety funnel:**

- Transcription and descriptive vision inference already occur inside extraction, before the dedicated visual safety check. A diagram showing all model processing behind a prior CSAM gate would misrepresent this snapshot.
- Text moderation considers artistic, educational, reporting and satirical context. Visual moderation has the narrower numerical allowances shown above. There is no separate narrative-sexual-content adjudicator or blanket narrative exception. The CSAM prompt is especially broad, including sexualized depictions of minors and textual references; that can produce false positives and must not be described as legal certainty.
- Successful visual decisions use the highest sampled score: CSAM ≥0.3 blocks; otherwise maximum score ≥0.7 blocks and ≥0.4 flags. Flagging does not stop downstream verification. This diagram does not assert public visibility merely because processing continues.
- Error handling is uneven. Individual image failures return a flagged result, but the multi-frame reducer derives its final `flagged` value from maximum numeric scores rather than propagating every error flag. Therefore it is **not** correct to advertise this snapshot as universally fail-closed. An empty frame set is flagged; a thumbnail-check error is flagged. Failure to obtain a fallback playback URL exits that path. No known-CSAM hash-matching stage is established by the inspected flow.
- Initialization/storage failures can return API errors; post-processing exceptions release the claim for a later retry. Temporary extraction files are cleaned up by the caller when it has an extraction result. Readiness is not verification completion.

## 2. Evidence, independent model calls, consensus, and future economics

[Open the zoomable SVG](upload-flows-2.svg). The editable Mermaid source follows. The three instruction nodes describe the shared prompt, not extra inference calls before the panel.

![Evidence and verification, two stacked horizontal panels](upload-flows-2.png)

Panel sources: [upper](upload-2-upper.mmd), [lower](upload-2-lower.mmd).

<details>
<summary>Expanded Mermaid source</summary>

```mermaid
---
title: From extracted signals to classification and independent HARM tagging
config:
  theme: neo-dark
---
flowchart TD
  A["From Diagram 1: not blocked<br/>Flagged videos may still be analyzed"] --> B["Available signals:<br/>title and description;<br/>audio transcript; timestamped frame descriptions"]
  A --> BK["In parallel with content analysis:<br/>attempt Storj backup of the asset"]
  B --> C{"Evidence builder available<br/>and transcript or description present?"}
  C -->|Yes| D["Claim extraction model<br/>Identify factual Type A claims<br/>and generate search queries"]
  D --> E["Brave Search for factual claims<br/>Default concurrency one; rate-limit pauses<br/>Individual failed searches skipped"]
  E --> F["Assemble evidence snippets<br/>Rank by configured source trust<br/>Attach heuristic corroboration labels"]
  C -->|No| G["Proceed without external evidence"]
  D -->|Extraction failure| G
  E -->|No usable evidence| G
  F --> H["Build one shared prompt bundle<br/>Bracket supplied text as input data<br/>Transcript capped at 8000 characters<br/>Up to five sources per claim; 150-character snippets"]
  G --> H
    H --> I["Compare title and description with transcript<br/>Compare transcript with frame descriptions<br/>Assess intent, presentation and retrieved evidence"]
    I --> J["Choose FACTUAL, FAKE or ART<br/>Satire and clearly labeled fiction are ART<br/>Return confidence from 0 to 1 and short reasoning"]
    J --> K["Also assess HARM independently<br/>incitement; dehumanization; defamation;<br/>harassment; anti-ai; ambiguous"]
    K --> L["Fan out identical messages<br/>Models do not receive one another's votes"]
    L --> P1["Slot 1: Groq<br/>Llama 3.3 70B"]
    L --> P2["Slot 2: Mistral Large<br/>Together Llama fallback if configured"]
    L --> P3["Slot 3: DeepInfra<br/>DeepSeek V3"]
    L --> P4["Slot 4: DeepInfra MiniMax M2.5<br/>Together Gemma fallback if configured"]
    L --> P5["Slot 5: DeepInfra<br/>Qwen 2.5 72B"]
    P1 --> M["Collect parsed votes using allSettled<br/>Up to two engine attempts per slot<br/>Final failures become null votes plus errors"]
    P2 --> M
    P3 --> M
    P4 --> M
    P5 --> M
    M --> N{"At least three<br/>non-null responses?"}
    N -->|No; also no HARM consensus| U["UNVERIFIED classification<br/>Confidence zero"]
    N -->|Yes| O["Classification thresholds:<br/>FACTUAL: all responding agree<br/>FAKE: at least 60 percent and three votes<br/>ART: at least 60 percent and two votes"]
    O -->|No threshold met| U
    O -->|Threshold met| R["Record winning classification<br/>Mean confidence of votes for that classification<br/>Not a confidence-weighted vote"]
    N -->|Yes| S["Independent HARM threshold:<br/>at least 75 percent and three flagging votes<br/>Full panel: four of five"]
    S --> T["Record HARM boolean and vote counts<br/>If flagged: most-voted subcategory<br/>Alphabetical tie-break"]
  R --> V["Persist quorum result and metadata<br/>Votes, reasoning, confidence, failures, timing, HARM<br/>Write moderation audit; save available transcript"]
  U --> V
  T --> V
  BK -->|Save path if backup succeeds| V
  V --> W["FAKE also flags moderation for admin review<br/>Preserve blocked state<br/>Verification UI exposes verdict and model breakdown"]
  W -.-> X["PHASE 2 - proposed, not implemented here<br/>Use classification and HARM in economic eligibility<br/>Appeals, overrides and payout recalculation<br/>require future integration"]
  F -.-> Y["Evidence warning:<br/>trusted-result counts are not semantic corroboration<br/>Search retrieval does not prove a claim"]
  class A,B,BK,C,E,F,H,M,N,O,S process
  class D,I,J,K,L,P1,P2,P3,P4,P5 model
  class G,U,Y caution
  class R,T,V,W result
  class X future
```

</details>

### What the five votes actually mean

The panel independently evaluates **the same textual representation and evidence bundle**, not five independent downloads, transcriptions or searches. The visual model describes sampled frames; the quorum receives those descriptions rather than the original video. Shared extraction or retrieval mistakes can therefore affect every vote. Title alignment is a prompt instruction, not a separate measured matching score.

The model roster above is the inspected stage default with credentials configured. Missing credentials alter initialization; a nonzero even-sized panel is rejected. Failover occupies one logical slot, not an additional vote. It can also reduce model-family diversity. These historical provider names are not a statement of today's deployment or provider availability.

| Responding voters | FACTUAL | FAKE | ART | HARM |
|---|---|---|---|---|
| 5 | 5 | 3 | 3 | 4 |
| 4 | 4 | 3 | 3 | 3 |
| 3 | 3 | 3 | 2 | 3 |
| Fewer than 3 | Unverified | Unverified | Unverified | No consensus |

Counts are required agreeing votes. Classification priority is FACTUAL, then FAKE, then ART. HARM is separate, so FACTUAL+HARM, FAKE+HARM and ART+HARM are possible; HARM can also reach consensus while the classification remains unverified. Model confidence is self-reported, not calibrated probability or demonstrated accuracy. The winning confidence is an arithmetic mean of that classification's voters only.

The system prompt asks models to evaluate intent and presentation, protect satire and opinion as ART, compare modalities, consider evidence, and avoid treating absence of evidence as automatic falsity. It also contains a good-faith bias toward FACTUAL when uncertain between FACTUAL and FAKE. These are prompting choices, not guarantees of reliable adjudication.

The evidence builder searches factual claims extracted from title, description and transcript. The source-ranking implementation labels two or more trusted results as corroborated without verifying semantic support or distinct source domains; it does not itself produce disputed results. A refuting snippet may still contribute to that heuristic. The quorum is instructed to evaluate the snippets, but the bundle must not be described as pre-verified truth.

HARM instructions distinguish targeted harmful conduct from criticism, satire and analytical quotation. The harassment wording mentions campaign patterns and uploader history, but this upload path does not establish a history-investigation subsystem. HARM tags are recorded for the economic design; recording them does **not** execute a reward penalty, smart contract, or appeal. See the [Phase 2 roadmap](../roadmap/README.md) and the [FAQ](https://parallaxdrift.net/faq).

### Scope and provenance

Inspected private `stage` snapshot: `cba197651a813f1fd76222d5eefd87da6f6b894d`. Source owners: upload route and post-processing service; content-extraction service; NSFW service; moderation engine; fact-check claim extractor, search and evidence builder; quorum engine, parser and consensus reducer. No application source, private infrastructure identifiers or personal identity details are reproduced here. These diagrams are documentation, not execution evidence or a security certification.

Two diagrams are enough for this technical walkthrough. For a short public README, use an overview and link here. If a third detailed diagram is added later, make it **appeals and economic consequences**, with implemented and proposed paths clearly separated, rather than squeezing the unfinished economy into this upload flow.
