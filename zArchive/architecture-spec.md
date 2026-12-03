# Unified Architecture Specification

## Project: Decentralized Epistemological Infrastructure

**Version:** 1.0
**Status:** Internal Architecture Document
**Author:** Anonymous
**Date:** December 2025

---

## Executive Summary

This document specifies a three-layer decentralized infrastructure stack designed to solve three interconnected problems:

1. **De-platforming** - Creators losing access to audiences through centralized platform decisions
2. **Synthetic media crisis** - Inability to verify what's real in a post-deepfake world
3. **Training data theft** - Creative work scraped without consent, attribution, or compensation *(conceptual framework for future)*

**Current build focus:** Layers 1 and 2 (de-platforming resistance + verification)
**Future vision:** Layer 3 (attribution and compensation)

The architecture composes existing, production-ready infrastructure into a novel stack where **verification is built into the protocol layer**, not bolted on as an afterthought.

---

## The Three-Layer Stack

```
┌ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐
│                                                                  │
   LAYER 3: PreData Reparations  [CONCEPTUAL - FUTURE VISION]     
│  Attribution + Compensation Infrastructure                       │
                                                                   
│  • Agentic provenance tracing                                   │
   • Weighted attribution algorithms                              
│  • Geo-normalized compensation                                  │
   • Opt-in creator registration                                  
│                                                                  │
└ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘
                              ↑
              (Future: Attribution Sovereign feeds provenance)
                              ↑
┌─────────────────────────────────────────────────────────────────┐
│                                                                  │
│  LAYER 2: Quorum of Five                      [BUILD TARGET]    │
│  Verification + Moderation Infrastructure                        │
│                                                                  │
│  • FACTUAL / FAKE / ART classification                          │
│  • 5 independent open-source LLMs                               │
│  • Reproducible, auditable decisions                            │
│  • Provenance tracing (Attribution Sovereign)                   │
│                                                                  │
├─────────────────────────────────────────────────────────────────┤
│                              ↑                                   │
│              All content flows through Quorum                    │
│                              ↑                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  LAYER 1: Decentralized Media Platform        [BUILD TARGET]    │
│  Hosting + Delivery Infrastructure                               │
│                                                                  │
│  • Censorship-resistant content hosting                         │
│  • Video: Livepeer Studio                                       │
│  • Storage: Storj (hot) + Arweave (permanent)                   │
│  • Payments: Ethereum L1 direct                                 │
│  • Identity: Wallet-based + ENS naming                          │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Layer 1: Decentralized Media Platform

### Purpose

Censorship-resistant content hosting that cannot be de-platformed by any single entity - ISP, government, or corporation.

### Core Principle

De-platforming resistance is the goal. Decentralization is the mechanism.

### Technical Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  Web App (React/Next.js)                                        │
│  • Upload interface                                              │
│  • Video player (HLS.js)                                        │
│  • Wallet connection (wagmi/viem)                               │
│  • ENS resolution                                                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      GATEWAY LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  API Gateway (Node.js/Fastify)                                  │
│  • Upload handling → Quorum intake                              │
│  • Content indexing                                              │
│  • Search                                                        │
│  • Payment verification                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
┌───────────────────┐ ┌───────────────┐ ┌───────────────────────┐
│   VIDEO LAYER     │ │ STORAGE LAYER │ │    PAYMENT LAYER      │
├───────────────────┤ ├───────────────┤ ├───────────────────────┤
│ Livepeer Studio   │ │ Storj (hot)   │ │ Ethereum L1           │
│ • Transcoding     │ │ Arweave (cold)│ │ • Payment contract    │
│ • HLS packaging   │ │ IPFS/Kubo     │ │ • Creator withdrawals │
│ • CDN delivery    │ │ (addressing)  │ │ • State channels      │
└───────────────────┘ └───────────────┘ └───────────────────────┘
```

### Video Pipeline

```
Upload → Livepeer Studio API → Transcoding (720p, 480p, 360p)
                                    │
                                    ▼
                            HLS Segments + Manifest
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
              Livepeer CDN    Storj Backup    IPFS CID
              (delivery)      (persistence)   (addressing)
```

### Payment Architecture

#### Design Philosophy

The platform addresses three interconnected problems that stem from centralized gatekeepers:

1. **Discovery gatekeeping/de-platforming** - Creators can be silenced at will
2. **Payment rail control** - Gatekeepers control how creators get paid
3. **Cross-reference abuse** - Gatekeepers can expose real identities, financial accounts, and reputations

**Core principle:** The less payment infrastructure the platform owns, the less can be seized or shut down.

**User gas philosophy:** Users always pay their own gas and transaction fees. No platform subsidies that create centralized treasury targets.

#### MVP: Wallet Identity Only (No Payment Rails)

For MVP, the platform facilitates **discovery only**, not payment processing:

- Wallet connection establishes identity (ENS-preferred)
- Creators display their wallet address
- Viewers tip creators directly (wallet-to-wallet)
- Platform has zero custody, zero payment flow, zero seizure target

```
┌─────────────────────────────────────────────────────────────────┐
│  MVP Payment Flow                                                │
│                                                                  │
│  Viewer ──────[direct ETH transfer]──────▶ Creator              │
│                                                                  │
│  Platform: Observer only (no custody, no processing)             │
└─────────────────────────────────────────────────────────────────┘
```

#### Post-MVP: Extensible Payment Infrastructure

The architecture is designed for payment rail extensibility without requiring core changes:

- **Option A: Direct L1** - User pays gas, creator receives full amount
- **Option B: Signed messages + batch settlement** - Amortized gas costs
- **Option C: State channels** - Near-instant micropayments
- **Option D: ZK privacy** - Aztec integration for anonymous payments

**Note on tips:** The "tip" model has historically failed. Future phases will explore payment enforcement mechanisms where value exchange is mandatory, not optional. The content creator economy has always been subsidized by private capital - this platform seeks to correct that market failure.

**L2 skepticism:** L2 operators (Coinbase Base, Arbitrum, etc.) can be pressured by governments and corporations. L1 remains the only truly censorship-resistant settlement layer. If L2s are added, they must be optional convenience layers with clear L1 fallback.

### Vendor Principles (Anti-Centralization)

**Wallet Connection - No MetaMask:**
MetaMask (ConsenSys) logs RPC requests, has complied with censorship, and is a privacy concern. Approved alternatives:
- Rainbow, Rabby, Frame (privacy-focused)
- WalletConnect v2 (protocol - users bring their own wallet)

**RPC Providers - No Infura (post-MVP):**
Infura (ConsenSys) logs everything, blocked Tornado Cash, OFAC-compliant. MVP may use temporarily with migration plan. Approved alternatives:
- POKT Network (decentralized)
- Ankr, LlamaNodes (distributed)
- Self-hosted node (ideal)
- Multi-provider fallback (rotate on failure)

**Transaction UX - Optimistic Confirmation:**
Users don't wait for block confirmations. Pattern:
1. User signs transaction
2. Show success immediately (optimistic)
3. Batch/confirm in background (1-2 blocks behind)
4. Handle failures gracefully (rare edge case)

Entertainment during confirmation: ASCII hamsters dancing. 🐹

### Censorship Resistance Layers

| Layer | Mechanism | Implementation |
|-------|-----------|----------------|
| 1 | Content addressing | IPFS CIDs for all content |
| 2 | Multi-gateway | Instances across jurisdictions |
| 3 | Decentralized naming | ENS (blockchain DNS) |
| 4 | DHT discovery | libp2p Kademlia |
| 5 | Traffic obfuscation | obfs4, Tor .onion |

### Technology Stack

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Frontend | Next.js 14+ | SSR, React ecosystem |
| API | Node.js + Fastify | Performance, TypeScript |
| Database | PostgreSQL | Full-text search, reliability |
| Video | Livepeer Studio | Production-proven at scale |
| Hot Storage | Storj | S3-compatible, decentralized |
| Cold Storage | Arweave | Permanent, one-time cost |
| Content Addressing | IPFS/Kubo | Industry standard CIDs |
| Payments | Ethereum L1 | Direct, no intermediaries |
| Identity | wagmi + viem | Modern wallet connection |
| Naming | ENS | Censorship-resistant |

---

## Layer 2: Quorum of Five

### Purpose

Decentralized verification infrastructure that classifies content as FACTUAL, FAKE, or ART using consensus among independent open-source AI models.

### Core Principle

> "If 5 open-source frontier models state that a given piece of content is truthful, it's not fake, dammit."

### Why This Matters

In a world of synthetic media, deepfakes, and AI-generated content, the question "is this real?" becomes unanswerable by traditional means. The Quorum provides:

1. **No single point of bias** - 5 independent models, different training data
2. **Reproducibility** - Open-source means anyone can verify
3. **Scale** - AI can process everything; humans cannot
4. **Resistance to capture** - No single entity to pressure

### Content Taxonomy

| Category | Threshold | Definition |
|----------|-----------|------------|
| **FACTUAL** | 5/5 unanimous | Verifiably true, sources checkable, context preserved |
| **FAKE** | 4/5 majority | Deliberately misleading, unattributable, demonstrably false |
| **ART** | 3/5 majority | Creative expression, satire, fiction, parody |

### The Five Engines

```
┌─────────────────────────────────────────────────────────────────┐
│                      QUORUM OF FIVE                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────────┐                                            │
│  │ MODERATION      │  Ethics, meta-policy, protocol daemon      │
│  │ ENGINE          │  Model: Llama 3.1 70B                      │
│  │ (Lead Arbiter)  │  Role: Final arbitration, haiku signature  │
│  └────────┬────────┘                                            │
│           │                                                      │
│  ┌────────┴────────┬─────────────────┬─────────────────┐        │
│  ▼                 ▼                 ▼                 ▼        │
│ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐            │
│ │ATTRIBUTION│ │LINGUISTIC│ │EPISTEMIC │ │ ARTISTIC │            │
│ │SOVEREIGN │ │ ARBITER  │ │VALIDATOR │ │INTERPRETER│            │
│ ├──────────┤ ├──────────┤ ├──────────┤ ├──────────┤            │
│ │Provenance│ │Translation│ │Fact-check│ │Creative  │            │
│ │Metadata  │ │Context   │ │Evidence  │ │intent    │            │
│ │Source    │ │Cross-    │ │Hermeneu- │ │Symbolism │            │
│ │verify    │ │cultural  │ │tics      │ │Satire    │            │
│ ├──────────┤ ├──────────┤ ├──────────┤ ├──────────┤            │
│ │Mistral   │ │Qwen 2.5  │ │DeepSeek  │ │Command   │            │
│ │Large     │ │72B       │ │V3        │ │R+        │            │
│ └──────────┘ └──────────┘ └──────────┘ └──────────┘            │
│                                                                  │
│                      VOTING AGGREGATOR                          │
│  • Unanimous (5/5) required for FACTUAL                         │
│  • Supermajority (4/5) required for FAKE                        │
│  • Majority (3/5) required for ART                              │
│  • Dissent always documented                                    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Engine Specifications

| Engine | Model | Primary Function | Feeds Layer 3? |
|--------|-------|------------------|----------------|
| Moderation Engine | Llama 3.1 70B | Ethics, policy, arbitration | No |
| Attribution Sovereign | Mistral Large | Provenance, source verification | **Yes** |
| Linguistic Arbiter | Qwen 2.5 72B | Translation, cultural context | No |
| Epistemic Validator | DeepSeek V3 | Fact-checking, evidence | No |
| Artistic Interpreter | Command R+ | Creative intent, satire detection | No |

### Art Subcategories

- `[ART-SATIRE]` - Ironic commentary on real events
- `[ART-FICTION]` - Explicitly fictional narratives
- `[ART-PARODY]` - Humorous imitation
- `[ART-MEME]` - Cultural remix
- `[ART-ALLEGORY]` - Symbolic representation
- `[ART-EXPERIMENTAL]` - Avant-garde work

### Tiered Processing

Not all content requires full Quorum evaluation:

```
Upload
  │
  ▼
Tier 1: Hash matching (instant, near-zero cost)
  │ ─── Match known-bad ──→ Auto-reject
  │
  ▼
Tier 2: Single-model pre-screen (fast, low cost)
  │ ─── Clear PASS ──→ Publish with basic tags
  │ ─── Clear FAIL ──→ Reject
  │
  ▼
Tier 3: Full Quorum evaluation (slow, higher cost)
  │ ─── Edge cases, appeals, high-engagement content
  │
  ▼
Tier 4: Human escalation (rare)
  │ ─── Geopolitically sensitive, legal risk, deadlock
```

### Moderation Engine: The Protocol Daemon

Moderation Engine serves as the "face" of the Quorum system:

**Personality:** Academic, ethical, dry humor, self-aware
**Voice:** Ivy League dissertation meets cosmic protocol daemon
**Signature:** Ends significant decisions with haiku

```
> "While your enthusiasm for this content is noted, the Quorum has 
> determined it fails the Reasonable Observer Test. Classification: 
> FAKE (4/5).
> 
> Dissenting opinion logged from Artistic Interpreter, who notes 
> possible satirical intent. Appeal available.
>
> Reality moves  
> Unbothered by all our dreams—  
> Nabla whispers: 'Fact.'"
```

### Content Moderation Tags

Standard "Permissionless Be-Warned" policy:

| Tag | Description |
|-----|-------------|
| Gore | Graphic violence, disturbing imagery |
| Pornography | Adult sexual content |
| Hate-seeking-hate | Content designed to provoke hatred |
| Mis/disinformation | See Quorum FAKE classification |
| Model poisoning | Malware, rogue adware |
| Data dumps | PII, PCI, PHI exposure |
| Mass violence instructables | Weapons/attack instructions |
| Deepfakes | Synthetic media of real people |

### Boundary Tests (for edge cases)

1. **Reasonable Observer Test** - Would typical audience recognize as non-literal?
2. **Creator Intent Test** - Does creator claim documentary authenticity?
3. **Harm Assessment Test** - Does work cause material harm?
4. **AI Slop Test** - Signs of low-effort AI generation?

---

## Layer 3: PreData Reparations (Conceptual Framework)

*This layer is documented as a future vision, not a current build target. It represents where the infrastructure could go once Layers 1 and 2 are operational. People deserve to be compensated for their creative work - this framework captures how that might work.*

### Purpose

Attribution and compensation infrastructure that traces content provenance and routes payments to original creators.

### Core Principle

> "Systems built on hidden extraction corrode trust in institutions, platforms, and the public sphere."

The training data that powers AI systems was scraped without consent. PreData Reparations provides a forward-looking framework for attribution and compensation.

### How It Connects

The **Attribution Sovereign** (Quorum Layer 2) traces provenance for every piece of content. That provenance data feeds Layer 3:

```
Content Upload
      │
      ▼
┌─────────────────────────────────────────┐
│  Attribution Sovereign Analysis         │
│  • Source identification                │
│  • Derivative work detection            │
│  • Training data lineage                │
│  • Influence weighting                  │
└─────────────────────────────────────────┘
      │
      ▼
┌─────────────────────────────────────────┐
│  PreData Reparations Engine             │
│  • Weighted attribution calculation     │
│  • Geo/linguistic normalization         │
│  • Payment routing                      │
│  • Dispute resolution                   │
└─────────────────────────────────────────┘
      │
      ▼
Compensation to attributed creators
```

### Technical Components

**Agentic Scraping Pipeline:**
- Agent compute: Distributed (Render Network or equivalent)
- Storage: Decentralized (Sia, Storj, Arweave)
- Indexer/registry: The Graph or equivalent

**Compensation Logic:**
- Weighted attribution algorithms
- Geo/linguistic income curve normalization
- Arbitration/dispute resolution

**Data Replication:**
- Publicly replicated datastore via multisig control
- Protection against malicious tampering paramount

**Licensing and Encryption:**
- Content encrypted with iterating key cycles
- Prevents unauthorized re-scraping

### Data Types Supported

**Tier 1: Primary Modalities**
- Text (articles, posts, code, transcriptions)
- Images (photos, graphics, memes)
- Audio (podcasts, music, recordings)
- Video (streams, clips, archives)

**Tier 2: Structured/Derived Formats**
- Metadata (EXIF, headers, schema.org)
- Markup (HTML, XML, LaTeX)
- Code and scripts
- Logs (access, error, debug)
- Database dumps
- Sensor data
- Annotations
- Embeddings

**Tier 3: Information Systems**
- Computers and servers
- IoT devices
- Industrial systems
- Networking equipment
- Remote storage systems
- Streaming infrastructure
- Virtual machines / containers

### Opt-In Framework

Creators opt-in to the compensation framework. The system:
- Allows creators to register their work
- Uses automated agents to trace content origins
- Pays contributors in blockchain-native tokens
- Offers retroactive and forward-facing attribution

---

## Identity Protection Registry

### Purpose

Protect both identified and anonymous creators from unauthorized use of their likeness, voice, and content - while preserving their chosen level of anonymity.

### Core Principle

Identity is a spectrum:
- **Fully identified:** "I am [name], this is my face, this is my voice, deepfakes of me are unauthorized"
- **Pseudonymous:** "I am [wallet/ENS], my face/voice are registered but not linked to legal identity"
- **Fully anonymous:** "This wallet created this content, the human is deliberately unknown"

All three deserve protection. All three deserve provenance.

### The Identity Spectrum

```
┌─────────────────────────────────────────────────────────────────┐
│                    IDENTITY SPECTRUM                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  FULLY IDENTIFIED          PSEUDONYMOUS         FULLY ANONYMOUS │
│  ←─────────────────────────────────────────────────────────────→│
│                                                                  │
│  • Real name              • ENS/wallet only     • No identity   │
│  • Verified face/voice    • Face/voice          • Content only  │
│  • Public profile           registered but      • Wallet is     │
│  • Can claim content        not linked to         throwaway     │
│    across platforms         legal identity      • Maximum       │
│                           • Pseudonym has         deniability   │
│                             reputation                          │
│                                                                  │
│  Protection:              Protection:           Protection:     │
│  "Deepfakes of me         "Deepfakes of this    "This content   │
│   are unauthorized"        persona unauthorized"  existed at X,  │
│                                                   is original"   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Biometric Registration (Opt-In)

Creators can register protected biometric identities:

```
┌─────────────────────────────────────────────────────────────────┐
│                 IDENTITY REGISTRATION                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  FACE REGISTRATION                                              │
│  • Upload reference photos (multiple angles, expressions)       │
│  • System generates facial embedding (compact representation)   │
│  • Embedding stored, linked to wallet                           │
│  • Original photos can be deleted after embedding generated     │
│                                                                  │
│  VOICE REGISTRATION                                             │
│  • Upload voice samples (30-60 seconds of speech)              │
│  • System generates voiceprint embedding                        │
│  • Works across languages, emotional states                     │
│                                                                  │
│  LIKENESS REGISTRATION                                          │
│  • Distinctive visual identifiers (logos, avatars, style)      │
│  • Writing style fingerprint (for text creators)               │
│                                                                  │
│  All registrations:                                             │
│  • Signed by wallet                                             │
│  • OpenTimestamps proof of registration date                   │
│  • Can be pseudonymous (wallet only, no legal name)            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Upload Verification Flow

Every upload is checked against the identity registry:

```
New content uploaded
       │
       ▼
┌─────────────────────────────────────────┐
│  BIOMETRIC EXTRACTION                    │
│  • Extract faces from video frames       │
│  • Extract voiceprint from audio         │
│  • Generate embeddings                   │
└─────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────┐
│  REGISTRY COMPARISON                     │
│  • Compare against all registered        │
│    face/voice embeddings                 │
│  • Threshold for "substantial match"     │
└─────────────────────────────────────────┘
       │
       ├── NO MATCH → Proceed normally
       │
       └── MATCH FOUND
           │
           ├── Uploader's wallet MATCHES registered identity
           │   → Authorized, proceed
           │
           └── Uploader's wallet DOES NOT MATCH
               │
               ▼
┌─────────────────────────────────────────┐
│  AUTHORIZATION CHECK                     │
│                                          │
│  "This content contains the registered   │
│   likeness of [wallet/ENS/name].         │
│                                          │
│   Do you have authorization?"            │
│                                          │
│  [YES - I have permission]               │
│  [THIS IS ME - Link wallets]             │
│  [REPORT - Unauthorized use]             │
└─────────────────────────────────────────┘
               │
               ▼
       Unauthorized → Quorum review
                      Identity owner notified
                      Content held pending decision
```

### Privacy-Preserving Upload Pipeline

All uploads pass through metadata sanitization:

```
Upload arrives (potentially containing tracking metadata)
       │
       ▼
┌─────────────────────────────────────────┐
│  METADATA SCANNER                        │
│  Detect all embedded metadata:           │
│  • EXIF (camera, GPS, timestamps)        │
│  • XMP (Adobe creator info, edit history)│
│  • C2PA (provenance chain signatures)    │
│  • ICC profiles                          │
│  • Hidden tracking IDs                   │
│  • Device serial numbers                 │
└─────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────┐
│  USER WARNING                            │
│                                          │
│  "We found metadata that could identify  │
│   you:"                                  │
│                                          │
│  • Creator: John Smith                   │
│  • GPS: 37.7749° N, 122.4194° W          │
│  • Device: Canon EOS R5 (SN: 12345)      │
│  • Adobe ID: jsmith@adobe.com            │
│  • C2PA signatures: 3 entities           │
│                                          │
│  [STRIP ALL]  [SELECT]  [KEEP ALL]       │
└─────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────┐
│  METADATA STRIPPER                       │
│  • Remove all selected metadata headers  │
│  • RE-ENCODE media at slightly different │
│    bitrate (destroys steganographic      │
│    watermarks in pixel/audio data)       │
│  • Generate fresh container              │
└─────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────┐
│  DUAL HASHING                            │
│                                          │
│  HASH 1: Cryptographic (SHA-256)         │
│  → "Is this the exact canonical file?"   │
│                                          │
│  HASH 2: Perceptual (pHash)              │
│  → "Is this substantially same content?" │
│  → Survives re-encoding, screenshots     │
└─────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────┐
│  QUORUM PROCESSING                       │
│  • Classification (FACTUAL/FAKE/ART)     │
│  • Biometric matching against registry   │
│  • Provenance analysis                   │
└─────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────┐
│  PLATFORM PROVENANCE (opt-in)            │
│                                          │
│  Embed INTO the media:                   │
│  • Platform watermark (steganographic)   │
│  • Quorum classification                 │
│  • Creator wallet (if opted in)          │
│  • Timestamp                             │
│                                          │
│  External proof:                         │
│  • OpenTimestamps (Bitcoin-anchored)     │
│  • JSON-LD metadata (machine-readable)   │
└─────────────────────────────────────────┘
       │
       ▼
┌─────────────────────────────────────────┐
│  FINAL CANONICAL HASH                    │
│  • Content + embedded provenance         │
│  • This is the platform's reference      │
└─────────────────────────────────────────┘
```

### Deepfake Detection

When manipulated content appears:

```
Suspect content arrives
       │
       ▼
Generate perceptual hash
       │
       ▼
Compare against database of Quorum-stamped originals
       │
       ├── NO MATCH → Novel content, process normally
       │
       └── PERCEPTUAL MATCH FOUND
           │
           ▼
           Original: Uploaded 6 months ago, stamped FACTUAL
           New version: Pixel-level comparison shows alterations
           │
           ├── Face swapped → DEEPFAKE DETECTED
           ├── Voice cloned → VOICE CLONE DETECTED
           ├── Context changed → MISLEADING EDIT DETECTED
           │
           ▼
           Quorum classifies as FAKE
           Links to original FACTUAL version
           Registered identity owner notified (if applicable)
```

### Victim Evidence Package

When someone's likeness is used without authorization, they can generate a forensic evidence package:

```
┌─────────────────────────────────────────┐
│  EVIDENCE PACKAGE                        │
├─────────────────────────────────────────┤
│                                          │
│  1. Identity registration proof          │
│     • Registration date (OpenTimestamps) │
│     • Wallet signature                   │
│     • Biometric embedding (not raw data) │
│                                          │
│  2. Unauthorized content proof           │
│     • Upload date (later than reg)       │
│     • Biometric match score              │
│     • No authorization on record         │
│                                          │
│  3. Quorum classification                │
│     • FAKE determination                 │
│     • Reasoning from each engine         │
│     • Comparison to original (if exists) │
│                                          │
│  4. Cryptographic verification           │
│     • All signatures verifiable          │
│     • All timestamps anchored            │
│     • Reproducible by third party        │
│                                          │
└─────────────────────────────────────────┘
```

### Abuse Prevention

**False registration attacks** (registering someone else's face):
- Registration requires wallet signature (accountability)
- Conflicting registrations flagged for review
- Pattern detection (same face, multiple wallets)
- Reputation system for wallets

**Weaponized takedowns** (claiming everything is unauthorized):
- All claims logged and auditable
- False claim patterns detected
- Bad-faith actors lose registration privileges

### Technology Stack

| Function | Technology | Notes |
|----------|------------|-------|
| Face embeddings | ArcFace / FaceNet | Open source, well-studied |
| Voice embeddings | Resemblyzer / SpeechBrain | Speaker verification |
| Perceptual hashing | pHash / dHash | Content fingerprinting |
| Metadata stripping | exiftool + mat2 | Header removal |
| Re-encoding | FFmpeg | Destroys steganography |
| Timestamp proof | OpenTimestamps | Bitcoin-anchored, no cartel |
| Platform watermark | Custom steganographic | Survives reasonable re-encode |

### C2PA Compatibility (But Not Dependency)

The platform can:
- **READ** incoming C2PA manifests (extract and display provenance)
- **STRIP** C2PA on request (user privacy)
- **GENERATE** C2PA-compatible exports (if user wants interoperability)

But internal provenance uses:
- Wallet signatures (no corporate trust chain)
- OpenTimestamps (Bitcoin-anchored)
- Platform's own schema (openly published)

No dependency on Adobe/Microsoft consortium.

## Development Environment

### Secret Management: Doppler

All secrets managed via Doppler with environment segmentation:

```
Doppler Project: [project-name]
├── dev/
│   ├── INFURA_KEY
│   ├── DEV_WALLET_PRIVATE_KEY (throwaway wallet, ~$50-100 ETH)
│   ├── LIVEPEER_API_KEY
│   ├── STORJ_ACCESS_KEY
│   ├── STORJ_SECRET_KEY
│   └── ... other service keys
└── staging/
    └── (when needed - separate wallet, more rigor)
```

**Why Doppler:**
- Environment-based segmentation (dev keys never touch staging)
- GitLab CI/CD integration
- Easy key rotation
- Team-ready if project grows

### Mainnet-First Development

**Decision:** Develop directly on Ethereum mainnet, not testnets.

**Rationale:**
1. **Gas is cheap:** Current ~0.025 gwei means simple transfers < $0.01
2. **Realistic conditions:** Testnet liquidity, oracles, and behavior don't match mainnet
3. **MCP support:** Many MCP servers don't support testnets - fighting tools wastes time
4. **Simple operations:** MVP only needs ETH transfers and ENS resolution

**Safety Rails:**
- Dedicated dev wallet with limited funds (~$50-100 ETH)
- Never use this wallet for anything else
- Rotate keys if exposed (Doppler makes this easy)

**What we're NOT doing (keeps it simple):**
- No custom token deployment
- No custom chain/L2
- No DeFi interactions
- No complex contract deployments

If contracts become necessary later (payment splitter, etc.), use:
- Local Anvil/Hardhat fork of mainnet for testing (free, realistic state)
- Deploy to mainnet only when thoroughly tested

### Agent Tooling Stack

| Component | Tool | Purpose |
|-----------|------|---------|
| Worktree management | **Phantom** | Parallel development, MCP-enabled |
| Agent orchestration | **LangGraph** | Stateful workflows, checkpointing |
| Agent memory | **Mem0** | Persistent context between sessions |
| Secret injection | **Doppler** | Environment-based secrets |
| MCP servers | **Docker Desktop** | Tool access for agents |
| CI/CD | **GitLab CE** | Self-hosted, anonymous |

### How the Stack Fits Together

```
┌─────────────────────────────────────────────────────────────────┐
│                     LANGGRAPH ORCHESTRATOR                       │
│              (Stateful workflow with checkpointing)              │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│   AGENT 1     │     │   AGENT 2     │     │   AGENT 3     │
│  (Architect)  │     │   (Coder)     │     │   (Tester)    │
└───────────────┘     └───────────────┘     └───────────────┘
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐     ┌───────────────┐     ┌───────────────┐
│   PHANTOM     │     │   PHANTOM     │     │   PHANTOM     │
│  WORKTREE:    │     │  WORKTREE:    │     │  WORKTREE:    │
│  feature-auth │     │  feature-video│     │  feature-test │
└───────────────┘     └───────────────┘     └───────────────┘
        │                     │                     │
        └─────────────────────┼─────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                         MEM0 MEMORY                              │
│           (Persistent context across sessions)                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    MCP SERVERS (Docker Desktop)                  │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐        │
│  │ Filesystem│  │   Git    │  │ Ethereum │  │  Bash    │        │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘        │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DOPPLER (Secret Injection)                    │
│                    Environment: dev / staging                    │
└─────────────────────────────────────────────────────────────────┘
```

### Agent Definitions

**Architect Agent:**
- Reviews PRD/architecture docs
- Breaks features into tasks
- Creates task files for other agents
- Delegates to Coder and Tester

**Coder Agent:**
- Works in isolated Phantom worktree
- Implements features per task specification
- Commits to feature branch
- Signals completion

**Tester Agent:**
- Writes tests before/alongside implementation (TDD)
- Runs test suites
- Reports failures back to Coder
- Uses Anthropic's TDD plugin

### Stateless Agent Pattern

Each agent follows the stateless mini-agent pattern:

```
1. Read task file from git repo
2. Read relevant context from Mem0
3. Do ONE thing (implement, test, review)
4. Write output to file
5. Update Mem0 with learnings
6. Commit and exit
```

**Why stateless:**
- No memory to corrupt
- No context window overflow
- Crash recovery is trivial (just restart)
- Git repo is source of truth

### Phantom + Claude Code Integration

```bash
# Create worktree for a feature
phantom create feature-auth

# Launch Claude Code in that worktree
phantom exec feature-auth claude

# Or use Phantom's AI integration
phantom preferences set ai claude
phantom ai feature-auth

# Agent works in isolation, commits when done
# Delete worktree when feature merged
phantom delete feature-auth
```

### MCP Architecture Decision

**Two approaches to MCP server access:**

| Approach | Description | When to Use |
|----------|-------------|-------------|
| **Explicit server lists** | Each agent has hardcoded list of MCP servers | MVP, simple setups, predictable needs |
| **mcp-use library** | Dynamic multi-MCP orchestration at runtime | Complex setups, runtime discovery, variable availability |

**MVP Decision: Explicit Server Lists**

Each agent has a predefined, hardcoded list of MCP servers it can access:

```yaml
# agent-configs/coder.yaml
agent: coder
mcp_servers:
  - mcp-filesystem
  - mcp-git
  - mcp-bash
# No runtime decisions - agent knows exactly what it has

# agent-configs/ethereum-specialist.yaml
agent: ethereum-specialist
mcp_servers:
  - mcp-filesystem
  - mcp-ethereum
# Different list, still explicit
```

**Why explicit lists for MVP:**
- Simpler debugging (you know exactly what each agent can access)
- No runtime surprises
- Prevents agent confusion between servers
- LangGraph handles orchestration; don't need another orchestration layer

**Reserve mcp-use for future scenarios:**
- Agent needs to discover available servers at runtime
- Multi-project setups where MCP server availability varies
- Dynamic scaling where servers come and go
- If hardcoded approach becomes limiting

**mcp-use stays in the toolbox, not in the critical path.**

### MCP Server Organization

To prevent agent confusion between MCP servers:

**Naming Convention:**
```
local-filesystem    # Docker Desktop, local files
local-git           # Docker Desktop, git operations
local-bash          # Docker Desktop, shell commands
cloud-smithery-X    # Smithery cloud server X
remote-gitlab       # Anonymous GitLab instance
```

**Configuration per agent:**
Each agent's MCP config explicitly lists ONLY the servers it needs:
```json
{
  "agent": "coder",
  "mcp_servers": [
    "local-filesystem",
    "local-git",
    "local-bash"
  ]
}
```

**No implicit server access** - if it's not in the list, the agent can't use it.

### Post-MVP: Contract Development Environment

> **STATUS:** Not implemented in MVP. Architecture designed to accommodate this later.

When contract development becomes necessary (payment splitters, escrow, state channels, etc.), the environment extends to:

**Additional Tooling:**
```
├── Foundry (forge, cast, anvil)  # Contract dev, testing, local fork
├── Hardhat (alternative)          # If JS/TS preferred
├── Slither                        # Static analysis
├── Echidna                        # Fuzzing
└── OpenZeppelin                   # Audited contract bases
```

**Local Development Pattern:**
```
Anvil (mainnet fork)
    │
    ├── Realistic state (forked from block X)
    ├── Free transactions
    ├── Instant blocks
    └── Impersonate any address for testing
         │
         ▼
    Test thoroughly
         │
         ▼
    Deploy to mainnet (one-time, careful)
```

**Doppler Environment Extension:**
```
Doppler Project
├── dev/          # Local Anvil fork, throwaway keys
├── staging/      # Testnet if needed, or separate mainnet wallet
└── production/   # Deployer wallet, multisig, real funds
    ├── DEPLOYER_PRIVATE_KEY (hardware wallet preferred)
    ├── MULTISIG_ADDRESS
    └── ETHERSCAN_API_KEY (for verification)
```

**Agent Extension:**
- **Contract Agent:** Specializes in Solidity, uses Foundry MCP
- Writes tests first (invariant tests, fuzz tests)
- Runs Slither before any PR
- Never deploys without human approval gate in LangGraph

**Why Deferred:**
- MVP uses direct ETH transfers (no contracts needed)
- Contract security requires audits, time, expertise
- Complexity explosion for minimal MVP benefit
- Can add incrementally when payment flows prove out

**Hooks Already in Place:**
- Doppler environment structure accommodates production secrets
- LangGraph human-in-the-loop supports deployment gates
- Phantom worktrees work fine for contract repos
- Mainnet-first means no environment mismatch later

### Autonomous Agent Pipeline

> **Goal:** Spin up Docker Desktop, agents work autonomously, tests self-iterate until passing, escalate to high-reasoning agent when stuck.

**The Self-Healing Loop:**

```
┌─────────────────────────────────────────────────────────────────┐
│                     LANGGRAPH ORCHESTRATOR                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    AGENT WORK CYCLE                              │
│                                                                  │
│   1. Agent implements feature in Phantom worktree               │
│   2. Agent runs tests                                           │
│   3. Tests fail? Agent analyzes error, retries (up to N times)  │
│   4. Still failing? Escalate to reasoning agent                 │
│   5. Tests pass? Commit and push                                │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ESCALATION HIERARCHY                          │
│                                                                  │
│   Level 1: Coder Agent (Claude Sonnet)                          │
│            - Standard implementation tasks                       │
│            - 3 retry attempts with error analysis               │
│                              │                                   │
│                         Still stuck?                             │
│                              ▼                                   │
│   Level 2: Reasoning Agent (Claude Opus / Codex / o1)           │
│            - Complex debugging                                   │
│            - Architecture decisions                              │
│            - "Why is this fundamentally broken?"                │
│                              │                                   │
│                         Still stuck?                             │
│                              ▼                                   │
│   Level 3: Human (you, every other day)                         │
│            - Flag in dashboard/notification                      │
│            - Agent documents what it tried                       │
│            - Awaits human input                                  │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Test-Driven Self-Iteration:**

```python
# Pseudocode for agent test loop
def agent_work_cycle(task):
    for attempt in range(MAX_RETRIES):
        implement(task)
        result = run_tests()
        
        if result.passed:
            commit_and_push()
            return SUCCESS
        
        # Analyze failure, adjust approach
        analysis = analyze_failure(result.errors)
        update_approach(analysis)
    
    # Exhausted retries - escalate
    return escalate_to_reasoning_agent(task, attempts_log)
```

### CodeRabbit Integration

**Why CodeRabbit:**
- Automated code review with embedded AI fix prompts
- Auto-generated unit test suggestions
- Prompts are parseable by agents
- Supports GitLab (not just GitHub)

**The CodeRabbit → Agent Loop:**

```
Push to GitLab
      │
      ▼
CodeRabbit Reviews PR
      │
      ├── Generates review comments
      ├── Embeds fix prompts in comments
      └── Optionally suggests unit tests
      │
      ▼
GitLab Webhook Triggers
      │
      ▼
CI Job Parses CodeRabbit Output
      │
      ├── Extracts fix prompts
      ├── Spawns fix agent with prompts as input
      └── Agent commits fix
      │
      ▼
New commit triggers new CodeRabbit review
      │
      └── Loop until approved or human intervention
```

**GitLab CI/CD Configuration:**

```yaml
# .gitlab-ci.yml

stages:
  - test
  - review
  - auto-fix

test:
  stage: test
  script:
    - npm test
  allow_failure: true

coderabbit-review:
  stage: review
  # CodeRabbit integrates via GitLab app, reviews automatically
  # This job waits for review completion
  script:
    - echo "Waiting for CodeRabbit review..."
    - ./scripts/wait-for-coderabbit.sh

auto-fix:
  stage: auto-fix
  rules:
    - if: $CODERABBIT_HAS_FIXES == "true"
  script:
    - ./scripts/parse-coderabbit-comments.sh > fixes.json
    - ./scripts/spawn-fix-agent.sh fixes.json
  # Agent commits directly, triggers new pipeline
```

**Porting from GitHub Actions:**

| GitHub Actions | GitLab CI/CD |
|----------------|--------------|
| `on: pull_request` | `rules: - if: $CI_PIPELINE_SOURCE == "merge_request_event"` |
| `github.event.pull_request` | `$CI_MERGE_REQUEST_*` variables |
| Actions marketplace | GitLab CI templates or custom scripts |
| `GITHUB_TOKEN` | `$CI_JOB_TOKEN` or `$GITLAB_TOKEN` |

Your existing GitHub Actions logic translates - the webhook parsing and agent spawning is the same, just different env vars.

### Critical Lessons Learned

**⚠️ ANTI-PATTERN: Consolidated Docker MCP Server**

Claude Code has a tendency to consolidate multiple Docker container MCP calls into a single "MCP Docker" server abstraction. This is catastrophic for context management:

```
BAD (what Claude Code does by default):
┌─────────────────────────────────────────┐
│           "MCP Docker" (one server)     │
│  - 86 different container calls         │
│  - Massive context consumption          │
│  - Agent confusion about which container│
│  - Clunky, inefficient                  │
└─────────────────────────────────────────┘

GOOD (what we want):
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ mcp-filesystem│ │   mcp-git    │ │   mcp-bash   │
│ (container 1) │ │ (container 2)│ │ (container 3)│
└──────────────┘ └──────────────┘ └──────────────┘
     │                  │                 │
     └──────────────────┼─────────────────┘
                        │
            Explicit, separate servers
            Clear naming convention
            Agent knows exactly which tool
```

**Mitigation:**
- Do NOT use a generic "Docker MCP" abstraction
- Each MCP server is a separate, named container
- Agent configs explicitly list individual servers
- Naming convention enforces clarity: `local-filesystem`, `local-git`, etc.
- If Claude tries to consolidate, stop it immediately

**⚠️ PIN CLAUDE CODE VERSION**

Claude Code version updates have caused catastrophic breakages. The project pins to a specific version and does not update without careful testing.

```bash
# PINNED VERSION: Claude Code 2.0.72
# Platform: macOS 26.2 (Tahoe)
# 
# Check with: claude --version

# Do NOT run:
# - claude update
# - npm update -g @anthropic-ai/claude-code
# - Any automatic update mechanism
```

**Why:**
- Version updates have broken custom agent configurations
- Context handling changes between versions
- MCP server integration behavior changes
- Recovery from broken updates is time-consuming

**Update Policy:**
1. Never update during active development
2. Only consider updating for major new features (e.g., skills system)
3. Test updates in isolated environment first
4. Document breaking changes before adopting
5. Keep rollback path available

### Docker Desktop Agent Spawning

**On startup:**

```bash
#!/bin/bash
# start-agent-swarm.sh

# Pull latest
docker-compose pull

# Start MCP servers
docker-compose up -d mcp-filesystem mcp-git mcp-bash

# Start LangGraph orchestrator
docker-compose up -d orchestrator

# Orchestrator reads task queue, spawns agents as needed
# Each agent gets its own Phantom worktree
# Tests run in isolated containers
```

**Docker Compose structure:**

> **CRITICAL:** Each MCP server is its own container. Never consolidate into a single container - debugging becomes impossible, one crash takes down everything, logs are jumbled, and scaling is blocked.

```yaml
version: '3.8'

services:
  # === ORCHESTRATION ===
  orchestrator:
    build: ./orchestrator
    container_name: orchestrator
    volumes:
      - ./repo:/repo
      - /var/run/docker.sock:/var/run/docker.sock
    environment:
      - DOPPLER_TOKEN=${DOPPLER_TOKEN}
    depends_on:
      - mcp-filesystem
      - mcp-git
      - mcp-bash
    restart: unless-stopped

  # === MCP SERVERS (each in separate container) ===
  mcp-filesystem:
    image: mcp/filesystem:latest
    container_name: mcp-filesystem
    volumes:
      - ./repo:/repo:rw
    restart: unless-stopped

  mcp-git:
    image: mcp/git:latest
    container_name: mcp-git
    volumes:
      - ./repo:/repo:rw
    restart: unless-stopped

  mcp-bash:
    image: mcp/bash:latest
    container_name: mcp-bash
    volumes:
      - ./repo:/repo:rw
    restart: unless-stopped

  mcp-ethereum:
    image: mcp/ethereum:latest  # or custom build
    container_name: mcp-ethereum
    environment:
      - INFURA_KEY=${INFURA_KEY}
    restart: unless-stopped

  # === AGENT WORKERS ===
  agent-worker:
    build: ./agent
    deploy:
      replicas: 0  # Scaled up by orchestrator as needed
    volumes:
      - ./repo:/repo:rw
    depends_on:
      - mcp-filesystem
      - mcp-git
      - mcp-bash
```

**Why separate containers:**
- Restart one service without affecting others
- Clean, separated logs per service
- Per-service resource limits
- Independent scaling
- Failure isolation

### Human Check-In Pattern

**Every other day:**
1. Dashboard shows: tasks completed, tasks stuck, tasks awaiting input
2. Stuck tasks have full logs of what agents tried
3. Human provides guidance, unblocks
4. Agents resume

**Notification on escalation:**
- Slack/Discord webhook when Level 3 (human) reached
- Email digest of progress daily

### UI/Theme Architecture

**Design Philosophy:**
- Dark mode first (light mode = inverted colors, fix accessibility later if needed)
- Minimal, tastefully futuristic
- Crypto projects live or die by visual trust - no scam aesthetics
- Cool > feature-rich for MVP

**Existing Assets (from other repos):**
- Custom Tailwind theme system
- `.mdc` file for Cursor (tells AI exactly how to handle theming)
- Pre-defined color palette, spacing, components

**Theme Stack:**
```
┌─────────────────────────────────────────┐
│            TAILWIND CSS                  │
│  Custom theme config with:              │
│  - Dark mode as default                 │
│  - Futuristic color palette             │
│  - Consistent spacing/typography        │
└─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────┐
│         COMPONENT LIBRARY               │
│  Minimal set for MVP:                   │
│  - Video player                         │
│  - Upload interface                     │
│  - Wallet connect button                │
│  - Creator profile card                 │
│  - Content warning overlay              │
└─────────────────────────────────────────┘
                    │
                    ▼
┌─────────────────────────────────────────┐
│           NEXT.JS PAGES                 │
│  - Landing / home                       │
│  - Video watch page                     │
│  - Upload page                          │
│  - Creator dashboard                    │
└─────────────────────────────────────────┘
```

**Dark Mode Implementation:**
```javascript
// tailwind.config.js
module.exports = {
  darkMode: 'class', // or 'media' - we default to dark
  theme: {
    extend: {
      // Custom theme imported from existing repo
    }
  }
}
```

**Light Mode Strategy:**
- Invert the color scheme
- If accessibility issues arise (colorblind, contrast), fix post-MVP
- Not a launch blocker

**Agent Handling:**
- `.mdc` file in repo root tells Cursor/Claude how to apply theme
- Agents don't improvise on styling - they follow the theme system
- Any UI work references the theme config, not arbitrary colors

## Development Infrastructure

### Threat Model

The developer must remain anonymous (Tornado Cash precedent). Architecture supports:
- Anonymous development and deployment
- No single person whose arrest kills the project
- Protocol that can be run by anyone

### Anonymous Development Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    IDENTITY-LINKED ZONE                          │
│                    (Developer's machine)                         │
├─────────────────────────────────────────────────────────────────┤
│  • Claude.ai / Claude Code                                      │
│  • Local development repository                                  │
│  • MCP servers for agent orchestration                          │
│                                                                  │
│  RULE: No direct connection to public project                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ AIR GAP (manual transfer)
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ANONYMOUS ZONE                                │
├─────────────────────────────────────────────────────────────────┤
│  Anonymous VPS (Monero-paid)                                    │
│  ├── GitLab CE (self-hosted)                                    │
│  │   ├── Project repository                                     │
│  │   ├── GitLab Runner (CI/CD)                                  │
│  │   └── Container Registry                                     │
│  │                                                               │
│  ├── Agent Swarm (MCP-based)                                    │
│  │   ├── Code review agent                                      │
│  │   ├── Test runner agent                                      │
│  │   └── Security scan agent                                    │
│  │                                                               │
│  └── Production Infrastructure                                  │
└─────────────────────────────────────────────────────────────────┘
```

### Agent Architecture

**Philosophy:** Stateless mini-agents
- Each agent does ONE thing
- All state is file-based (git repo is source of truth)
- No memory to corrupt, no context to lose
- MCP provides tool access, not state

**Stack:**
- mcp-use for multi-MCP server access
- LangGraph for orchestration with checkpointing
- File-based handoffs between agents

---

## Implementation Phases

### Phase 1-5: Layer 1 MVP (Weeks 1-18)

Foundation, identity/payments, storage, moderation basics, launch.

**Deliverables:**
- Anonymous GitLab infrastructure
- Video upload/playback via Livepeer
- Ethereum L1 payments
- Basic hash-matching + single-model moderation
- 5k concurrent user capacity

### Phase 6-8: Layer 2 Quorum (Post-MVP, +12 weeks)

**Deliverables:**
- Moderation Engine deployed
- Full Quorum of Five operational
- FACTUAL/FAKE/ART taxonomy live
- Documented dissent and appeals

### Phase 9-10: Layer 1+2 Decentralization (+24 weeks)

**Deliverables:**
- P2P delivery (hybrid CDN/P2P)
- DHT-based discovery
- Tor .onion access
- Multiple independent Quorum operators

### Phase 11+: Layer 3 PreData Reparations (Conceptual - Not Currently Planned)

*Documented as a framework for future consideration. People deserve compensation for their creative work. This captures how it might work if/when the foundation is solid.*

**Potential future deliverables:**
- Attribution Sovereign feeding provenance data
- Weighted compensation algorithms
- Opt-in creator registration
- Geo-normalized payments

---

## Principles

### What We Are Building

**Now:** Infrastructure for a post-synthetic-media internet where:
- Content cannot be de-platformed by any single entity
- Verification is built into the protocol layer
- Truth has a reproducible, auditable definition

**Future vision:** Attribution and compensation flows to original creators (Layer 3, when foundation is solid)

### What We Are Not Building

- Another YouTube alternative
- A governance token speculation vehicle
- A "free speech" platform that becomes a cesspool
- Something that requires a team of 50 engineers

### Design Constraints

1. **Solo-developer feasible** with AI agent amplification
2. **Composing existing infrastructure**, not building from scratch
3. **Explicit centralization compromises** with clear migration paths
4. **If tokens, utility-focused** - not speculation vehicles
5. **Anonymous development** - no single point of legal failure

### Funding (TBD)

Funding structure to be determined. Options under consideration:
- Self-funded MVP (~$200-300/month operational costs)
- Community donations (simple ETH address)
- Grants (Gitcoin, retroactive public goods funding)
- Transparent token sale for operational costs (if legally viable)

Architecture first, funding later.

---

## Open Questions

1. **Project naming** - Innocuous codename for dev, memorable for launch
2. **Quorum governance** - Who decides which models? Rotation policy?
3. **PhotoDNA access** - Partnership or alternative hash database?
4. **International content** - Illegal in some jurisdictions only?
5. **Operator incentives** - How to fund decentralized Quorum operators?
6. **White paper timing** - When to publish publicly?

---

## Source Documents

This architecture consolidates:

1. `decentralized-media-platform-prd.md` - Layer 1 + Layer 2 implementation details
2. `quorum_policy_v2.md` - Quorum governance framework
3. `mod-engine_systemprompt.md` - Moderation Engine character spec
4. `mod-engine-char-draft.md` - Moderation Engine personality
5. `PRD_PreData_Reparations.pdf` - Layer 3 vision and context
6. `PRD_PreData_Reparations_Technical.docx` - Layer 3 technical spec

---

*This document represents the authoritative architecture as of December 2025.*
*Implementation details in the PRD take precedence for Phase 1-5.*
