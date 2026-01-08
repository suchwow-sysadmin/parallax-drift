# Parallax Drift: Decentralized Media Platform PRD

## Decentralization + Moderation Engine + Anonymized Micropayments

*Note: README and PRD are currently the same document.*

*Project is in mid-MVP phase development on a private repo. MVP and all later phases are intended for public release.*

*Actively seeking contributors.*

---

## 1. Problem Statement

### 1.1 The De-platforming Problem

Content creators, journalists, activists, and ordinary users face increasing
risk of losing access to their audiences through platform de-platforming. This
includes:

- Account termination with no appeal process
- Shadow-banning and algorithmic suppression
- Platform policy changes applied retroactively
- Government pressure on platforms to remove content/users
- Payment processor de-banking cutting off monetization

Current "alternatives" (Rumble, Odysee, etc.) are still centralized - they just
have different policies. They can still be pressured, seized, or shut down.

### 1.2 Why Now

The infrastructure has finally matured to make a genuinely decentralized
solution viable:

- Ethereum L1 gas at 0.025 gwei (95% reduction from 2024)
- Livepeer processing 52M+ minutes/quarter with proven production deployments
- IPFS ecosystem stabilized around Kubo + Helia
- AI agent tooling mature enough to amplify solo developer capacity

The trigger event hasn't happened yet, but the pattern is clear. This platform
needs to exist _before_ it's needed - not scrambling to build it during a
crisis.

### 1.3 Success Criteria

**MVP Success:**

- Platform operational and able to handle thousands of concurrent users
- Video playback at 720p with acceptable latency (<5s startup)
- Content cannot be removed by any single entity
- Creator monetization functional (even if simplified)
- Development infrastructure completely anonymous

**Long-term Success:**

- Sustainable funding model (user payments, grants, and/or transparent token
  sale)
- Community of operators running infrastructure
- Protocol documented enough that project survives original developer

---

## 2. Core Principles

### 2.1 De-platforming Resistance > Decentralization Ideology

Decentralization is the _mechanism_, not the _goal_. Every architectural
decision should be evaluated against an affirmative answer to: "Does this make it harder to de-platform
users?"

Acceptable compromises:

- Centralized components with clear migration paths
- Performance over purity
- UX over ideology

Unacceptable compromises:

- Single points of failure that could take down the whole network
- Dependencies on entities that could be pressured
- Anything that creates a "kill switch"

### 2.2 Token Philosophy

Many projects have died because of token economics creating regulatory exposure. If this
project uses tokens:

- Prioritize utility over speculation
- Transparent use of funds (developer compensation, hosting costs)
- No governance tokens that attract speculators over users
- If a utility token is needed, design it to minimize speculation (burn-on-use,
  non-transferable, or pegged)

Funding structure TBD - architecture first, funding later.

### 2.3 Operator Anonymity

The developer(s) ideally remain anonymous. Tornado Cash precedent shows that even
legal, open-source code can result in imprisonment. Architecture must support:

- Anonymous development and deployment
- No single person whose arrest kills the project
- Protocol that can be run by anyone

### 2.4 Build for the Crisis

The platform is a lifeboat, not a cruise ship. It doesn't need to compete with
YouTube for casual users. It needs to be _ready_ when people suddenly need it.

---

## 3. User Stories

### 3.1 Content Creator (Primary)

> "I'm a journalist/commentator/educator who has been de-platformed or fears
> de-platforming. I need a place to publish that can't be taken away from me,
> and a way to get paid by my audience."

**Needs:**

- Upload video/audio/text content
- Reliable playback for audience
- Direct monetization without payment processor risk
- Portable identity (not locked to this platform either)

### 3.2 Viewer

> "I want to watch/read content from creators I follow, even if they've been
> removed from mainstream platforms."

**Needs:**

- Find content (search, discovery, direct links)
- Playback that works (not 10-minute loading times)
- Simple payment mechanism if they want to support creators

### 3.3 Infrastructure Operator (Post-MVP)

> "I want to help run the network - either ideologically motivated or earning
> fees."

**Needs:**

- Clear documentation to run a node
- Economic incentive (transaction fees, storage fees)
- Minimal legal exposure

---

## 4. MVP Feature Set

### 4.1 In Scope

**Content:**

- Video upload (720p minimum, 1080p target)
- 10-minute video maximum for MVP (simplifies storage/bandwidth)
- H.264/H.265 codec support
- HLS adaptive streaming
- Text posts (markdown)
- Audio files

**Playback:**

- Web player (no app required for MVP)
- <5 second startup time target
- Adaptive bitrate based on connection

**Identity:**

- Ethereum wallet-based identity
- ENS name support
- No email/password accounts

**Payments:**

- ETH payments on L1
- Simple per-view or tip model for MVP
- Creator withdrawal to any ETH address

**Discovery:**

- Direct links (content-addressed)
- Creator pages
- Basic search (centralized for MVP, acceptable compromise)

### 4.2 Out of Scope for MVP

- Mobile apps (web-first)
- Live streaming (VOD only)
- Comments/social features
- Moderation tools (creator can delete their own content only)
- Advanced tokenomics/dynamic pricing
- Multi-language support
- Recommendation algorithms
- DMs/messaging

### 4.3 Deferred to Post-MVP

- P2P delivery (hybrid CDN/P2P via P2P Media Loader)
- Full DHT-based discovery (replacing centralized search)
- Tor .onion access
- ZK privacy payments (Aztec integration)
- Dynamic popularity-based pricing
- Live streaming
- Mobile apps
- Operator incentive layer

---

## 5. Technical Architecture

### 5.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         USER LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  Web App (React/Next.js)                                        │
│  - Upload interface                                              │
│  - Video player (HLS.js)                                        │
│  - Wallet connection (wagmi/viem)                               │
│  - ENS resolution                                                │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      GATEWAY LAYER (MVP)                         │
├─────────────────────────────────────────────────────────────────┤
│  API Gateway (Node.js/Fastify)                                  │
│  - Upload handling                                               │
│  - Content indexing                                              │
│  - Search (PostgreSQL full-text for MVP)                        │
│  - Payment verification                                          │
└─────────────────────────────────────────────────────────────────┘
                              │
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
┌───────────────────┐ ┌───────────────┐ ┌───────────────────────┐
│   VIDEO LAYER     │ │ STORAGE LAYER │ │    PAYMENT LAYER      │
├───────────────────┤ ├───────────────┤ ├───────────────────────┤
│ Livepeer Studio   │ │ Storj (hot)   │ │ Ethereum L1           │
│ - Transcoding     │ │ Arweave (cold)│ │ - Payment contract    │
│ - HLS packaging   │ │ IPFS/Kubo     │ │ - Creator withdrawals │
│ - CDN delivery    │ │ (addressing)  │ │                       │
└───────────────────┘ └───────────────┘ └───────────────────────┘
```

### 5.2 Video Pipeline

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

**Why Livepeer:**

- $100/month Growth tier handles 50k concurrent viewers
- Transcoding: ~$0.055 per 10-minute video
- Delivery: ~$0.005 per viewing session
- Production-proven (Fishtank Live: 1M viewers)

**Storage Strategy:**

- Storj for hot storage (~$4/TB/month, S3-compatible)
- Arweave for permanent archival (~$5/GB one-time) for popular/important content
- IPFS CIDs as content addresses regardless of storage backend

### 5.3 Payment Architecture

**MVP: Simple L1 Payments**

```solidity
// Simplified - actual contract needs security review
contract ContentPayment {
    mapping(address => uint256) public creatorBalances;

    function payCreator(address creator) external payable {
        creatorBalances[creator] += msg.value;
        emit PaymentReceived(creator, msg.sender, msg.value);
    }

    function withdraw() external {
        uint256 amount = creatorBalances[msg.sender];
        creatorBalances[msg.sender] = 0;
        payable(msg.sender).transfer(amount);
    }
}
```

**Cost Model (at current 0.025 gwei):**

- Simple payment tx: ~$0.01
- Withdrawal tx: ~$0.02-0.03
- Viable for payments > $0.50

**Post-MVP: State Channels** For high-frequency micropayments, implement state
channels (Nitro protocol):

- Single on-chain open/close
- Unlimited off-chain signed payments between
- Batch settle periodically

**Post-MVP: ZK Privacy** Aztec Network integration for private payments (mainnet
Q4 2025)

### 5.4 Identity & Naming

**Wallet-Based Identity:**

- No accounts, no passwords
- Sign in with Ethereum wallet
- Creator identity = ETH address
- Portable across any platform supporting the same standard

**ENS Integration:**

- Creators can register `creatorname.eth`
- Platform resolves ENS to content index
- ~$5-50 per name registration
- Censorship-resistant naming (ENS DAO constitution protects against seizure)

### 5.5 Censorship Resistance Layers

**Layer 1: Content Addressing (MVP)**

- All content has IPFS CID
- Multiple gateways can serve same content
- No single server to block

**Layer 2: Multi-Gateway (MVP)**

- Deploy multiple gateway instances across jurisdictions
- Cloudflare, bare metal in privacy-friendly countries
- User automatically falls back if one is blocked

**Layer 3: ENS Naming (MVP)**

- Blockchain-based DNS alternative
- No registrar can revoke

**Layer 4: DHT Discovery (Post-MVP)**

- libp2p Kademlia for peer discovery
- Bootstrap nodes across jurisdictions
- Peer exchange to find more nodes

**Layer 5: Traffic Obfuscation (Post-MVP)**

- obfs4 pluggable transports
- Tor .onion option
- Domain fronting alternatives

### 5.6 Technology Stack


| Component          | Technology              | Rationale                     |
| ------------------ | ----------------------- | ----------------------------- |
| Frontend           | Next.js 14+             | SSR for SEO, React ecosystem  |
| API                | Node.js + Fastify       | Performance, TypeScript       |
| Database           | PostgreSQL              | Full-text search, reliability |
| Video              | Livepeer Studio         | Only production-ready option  |
| Hot Storage        | Storj                   | S3-compatible, decentralized  |
| Cold Storage       | Arweave                 | Permanent, one-time cost      |
| Content Addressing | IPFS/Kubo               | Industry standard CIDs        |
| Payments           | Ethereum L1 + ethers.js | Direct, no intermediaries     |
| Identity           | wagmi + viem            | Modern wallet connection      |
| Naming             | ENS + @ensdomains/ensjs | Censorship-resistant          |

---

## 6. Development Infrastructure (Anonymous)

### 6.1 Threat Model

**Primary Threats:**

- Legal action against developer (Tornado Cash precedent)
- Subpoenas to service providers
- Pressure on hosting/infrastructure
- Doxxing attempts

**Assets to Protect:**

- Developer real identity
- Development environment details
- Infrastructure access credentials
- Operational patterns

### 6.2 Anonymous Development Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    IDENTITY-LINKED ZONE                          │
│                    (Your MacBook, Claude)                        │
├─────────────────────────────────────────────────────────────────┤
│  - Claude.ai account (real identity, unavoidable)               │
│  - Claude Code with MCP servers                                  │
│  - Local development repository                                  │
│  - Private GitHub (for Claude Code integration if needed)       │
│                                                                  │
│  RULE: No direct connection to public project                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              │ AIR GAP (manual transfer)
                              │ - USB drive
                              │ - Or: Tails VM → Tor
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    ANONYMOUS ZONE                                │
├─────────────────────────────────────────────────────────────────┤
│  Anonymous VPS (Monero-paid)                                    │
│  ├── GitLab CE (self-hosted)                                    │
│  │   ├── Project repository                                     │
│  │   ├── GitLab Runner (CI/CD)                                  │
│  │   ├── Container Registry                                     │
│  │   └── Issue tracking                                         │
│  │                                                               │
│  ├── Agent Swarm (MCP-based)                                    │
│  │   ├── Code review agent                                      │
│  │   ├── Test runner agent                                      │
│  │   ├── Security scan agent                                    │
│  │   └── Deployment agent                                       │
│  │                                                               │
│  └── Project Infrastructure                                     │
│      ├── API Gateway                                            │
│      ├── Database                                                │
│      └── IPFS node                                              │
└─────────────────────────────────────────────────────────────────┘
```

### 6.3 GitLab Self-Hosted Setup

**Server Requirements:**

- 4 CPU cores minimum (8 recommended)
- 8GB RAM minimum (16GB recommended)
- 50GB SSD minimum
- Provider: Privacy-focused VPS (Njalla, 1984.is, or similar)
- Payment: Monero or Bitcoin (mixed)

**Docker Deployment:**

```yaml
# docker-compose.yml
version: "3.8"
services:
  gitlab:
    image: gitlab/gitlab-ce:latest
    container_name: gitlab
    hostname: git.youranonymousdomain.onion # or clearnet
    restart: always
    environment:
      GITLAB_OMNIBUS_CONFIG: |
        external_url 'https://git.youranonymousdomain.onion'
        gitlab_rails['gitlab_shell_ssh_port'] = 2222
        # Disable telemetry
        gitlab_rails['usage_ping_enabled'] = false
        gitlab_rails['seat_link_enabled'] = false
        # Enable container registry
        registry_external_url 'https://registry.youranonymousdomain.onion'
    ports:
      - "80:80"
      - "443:443"
      - "2222:22"
    volumes:
      - gitlab_config:/etc/gitlab
      - gitlab_logs:/var/log/gitlab
      - gitlab_data:/var/opt/gitlab
    shm_size: "256m"

  gitlab-runner:
    image: gitlab/gitlab-runner:latest
    container_name: gitlab-runner
    restart: always
    volumes:
      - gitlab_runner_config:/etc/gitlab-runner
      - /var/run/docker.sock:/var/run/docker.sock

volumes:
  gitlab_config:
  gitlab_logs:
  gitlab_data:
  gitlab_runner_config:
```

**CI/CD Pipeline Example:**

```yaml
# .gitlab-ci.yml
stages:
  - lint
  - test
  - security
  - build
  - deploy

variables:
  NODE_VERSION: "20"

lint:
  stage: lint
  image: node:${NODE_VERSION}
  script:
    - npm ci
    - npm run lint
    - npm run typecheck

test:
  stage: test
  image: node:${NODE_VERSION}
  script:
    - npm ci
    - npm run test:unit
    - npm run test:integration
  coverage: '/Lines\s*:\s*(\d+\.?\d*)%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

security:
  stage: security
  image: node:${NODE_VERSION}
  script:
    - npm audit --audit-level=high
    - npx snyk test || true # Don't fail on Snyk issues for now
  allow_failure: true

build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA

deploy_staging:
  stage: deploy
  image: alpine
  script:
    - apk add --no-cache openssh-client
    -  # Deploy to staging server
  environment:
    name: staging
  only:
    - main
```

### 6.4 Agent Swarm Architecture

**Philosophy: Stateless Mini-Agents**

Based on lessons learned from Claude Code multi-agent failures:

- Each agent does ONE thing
- All state is file-based (git repo is source of truth)
- Agents read input file → do work → write output file → exit
- No memory to corrupt, no context to lose
- MCP provides tool access, not state

**Agent Definitions:**

```
┌─────────────────────────────────────────────────────────────────┐
│                      AGENT SWARM                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │ Code Review │  │ Test Writer │  │ Security    │              │
│  │ Agent       │  │ Agent       │  │ Scan Agent  │              │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘              │
│         │                │                │                      │
│         ▼                ▼                ▼                      │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                    MCP-USE LAYER                            ││
│  │  - Git MCP (repo operations)                                ││
│  │  - Filesystem MCP (file read/write)                         ││
│  │  - GitLab MCP (API integration)                             ││
│  │  - LLM MCP (Claude API for reasoning)                       ││
│  └─────────────────────────────────────────────────────────────┘│
│                              │                                   │
│                              ▼                                   │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │                   LANGGRAPH ORCHESTRATOR                    ││
│  │  - Workflow state machine                                   ││
│  │  - Checkpointing for recovery                               ││
│  │  - Human-in-the-loop gates                                  ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Code Review Agent:**

```python
# agents/code_review_agent.py
from mcp_use import MCPAgent, MCPClient
from langchain_anthropic import ChatAnthropic

async def run_code_review(merge_request_id: str):
    """
    Stateless code review agent.
    Reads: MR diff from GitLab
    Writes: Review comments to GitLab
    """
    config = {
        "mcpServers": {
            "gitlab": {
                "url": "http://localhost:8001/mcp",
                "transport": "http"
            },
            "filesystem": {
                "command": "npx",
                "args": ["-y", "@anthropic/mcp-filesystem", "/repo"]
            }
        }
    }

    client = MCPClient.from_dict(config)
    llm = ChatAnthropic(model="claude-sonnet-4-20250514")
    agent = MCPAgent(llm=llm, client=client)

    # Get MR diff
    diff = await agent.run(f"Get diff for MR {merge_request_id}")

    # Review with structured output
    review = await agent.run(f"""
    Review this code diff for:
    1. Security issues (CRITICAL - crypto context)
    2. Logic errors
    3. Performance issues
    4. Code style

    Diff:
    {diff}

    Output as JSON with structure:
    {{"critical": [...], "warnings": [...], "suggestions": [...]}}
    """)

    # Post review to GitLab
    await agent.run(f"Post review comment on MR {merge_request_id}: {review}")

    return review
```

**Orchestrator (LangGraph):**

```python
# agents/orchestrator.py
from langgraph.graph import StateGraph
from langgraph.checkpoint.sqlite import SqliteSaver

class PipelineState(TypedDict):
    merge_request_id: str
    code_review_complete: bool
    code_review_passed: bool
    tests_complete: bool
    tests_passed: bool
    security_scan_complete: bool
    security_scan_passed: bool
    ready_to_merge: bool

def create_mr_pipeline():
    workflow = StateGraph(PipelineState)

    # Add nodes (each is a mini-agent invocation)
    workflow.add_node("code_review", run_code_review_node)
    workflow.add_node("run_tests", run_tests_node)
    workflow.add_node("security_scan", run_security_scan_node)
    workflow.add_node("human_approval", wait_for_human)
    workflow.add_node("merge", merge_mr)

    # Add edges
    workflow.add_edge("code_review", "run_tests")
    workflow.add_edge("run_tests", "security_scan")
    workflow.add_conditional_edges(
        "security_scan",
        lambda s: "human_approval" if s["security_scan_passed"] else "reject"
    )
    workflow.add_edge("human_approval", "merge")

    # Compile with checkpointing
    memory = SqliteSaver.from_conn_string(":memory:")
    return workflow.compile(checkpointer=memory)
```

### 6.5 Air Gap Procedures

**Code Transfer Protocol:**

1. Complete development session on MacBook with Claude Code
2. `git bundle create ../transfer.bundle --all`
3. Copy bundle to USB drive OR
4. Boot Tails VM, transfer via secure method
5. On anonymous VPS (via Tor): `git clone transfer.bundle repo`
6. Push to GitLab: `git push origin --all`

**Never:**

- SSH directly from personal machine to anonymous infra
- Use personal GitHub account for anything related to project
- Access anonymous infra without Tor/VPN
- Mix identities in any git commits

**Commit Identity:**

```bash
# On anonymous environment only
git config user.name "Anonymous Developer"
git config user.email "dev@project.onion"
```

---

## 7. Moderation Architecture

### 7.1 Philosophy: Permissionless with Guardrails

The platform operates on a "permissionless: be warned" policy:

- Almost anything goes
- Users are warned before viewing flagged content
- Illegal-everywhere content is blocked at upload
- No editorial moderation of legal speech

**Illegal-Everywhere Categories (MVP enforcement):**

- CSAM (zero tolerance)
- Human trafficking content
- Non-consensual intimate imagery
- Active terrorism recruitment/operational content
- Snuff/torture content

This is a narrow, defensible list. Not "hate speech," not "misinformation" -
those are post-MVP concerns handled by the Quorum system.

### 7.2 Content Lifecycle with Hook Points

Every piece of content flows through a pipeline with extensible hook points:

```
┌─────────────────────────────────────────────────────────────────┐
│                     CONTENT LIFECYCLE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Upload                                                          │
│    │                                                             │
│    ▼                                                             │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ HOOK: pre_publish_checks                                    ││
│  │ - Hash matching (PhotoDNA, NCMEC databases)                 ││
│  │ - Basic CV classification (violence, nudity, etc.)          ││
│  │ - File integrity validation                                 ││
│  └─────────────────────────────────────────────────────────────┘│
│    │                                                             │
│    ├─── FAIL ──→ Rejected (illegal-everywhere)                  │
│    │                                                             │
│    ├─── FLAG ──→ Queued for Review                              │
│    │                                                             │
│    ▼                                                             │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ HOOK: moderation_decision                                   ││
│  │ - MVP: Human review of flagged content                      ││
│  │ - Post-MVP: Quorum evaluation                               ││
│  └─────────────────────────────────────────────────────────────┘│
│    │                                                             │
│    ├─── REJECT ──→ Not Published (with reason)                  │
│    │                                                             │
│    ├─── WARN ──→ Published with Content Warning                 │
│    │                                                             │
│    ▼                                                             │
│  Published                                                       │
│    │                                                             │
│    ▼                                                             │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ HOOK: post_publish_reports                                  ││
│  │ - User reports                                              ││
│  │ - Automated re-scanning                                     ││
│  │ - External takedown requests                                ││
│  └─────────────────────────────────────────────────────────────┘│
│    │                                                             │
│    ▼                                                             │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │ HOOK: appeal_review                                         ││
│  │ - Creator appeals                                           ││
│  │ - Post-MVP: Quorum re-evaluation                            ││
│  └─────────────────────────────────────────────────────────────┘│
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Hook Interface (extensible):**

```python
class ModerationHook(Protocol):
    async def evaluate(self, content: Content) -> ModerationResult:
        """
        Returns:
        - PASS: Content proceeds
        - FAIL: Content rejected (with reason)
        - FLAG: Content queued for further review
        - WARN: Content published with warning label
        """
        ...

class ModerationResult:
    decision: Literal["PASS", "FAIL", "FLAG", "WARN"]
    reason: str
    confidence: float
    metadata: dict  # For audit trail
```

### 7.3 MVP Moderation Stack

**Layer 1: Hash Matching**

- Check against known-bad content databases
- PhotoDNA for images (requires Microsoft partnership or alternative)
- Video hashing (perceptual hashing for video frames)
- Near-zero false positives

**Layer 2: AI Pre-Screening**

- Single open-source model (Llama 3 or similar)
- Classifies: violence, nudity, age-inappropriate, etc.
- High sensitivity (accept false positives, reject false negatives)
- Flagged content goes to review queue

**Layer 3: Human Review (MVP)**

- Queue of flagged content
- Anonymous moderator(s) - could be you initially
- Binary decision: publish or reject
- All decisions logged for future training

**Layer 4: Takedown Capability**

- Admin can remove any content
- Removal propagates to all storage backends
- IPFS unpinning (content becomes unavailable, though CID still exists)
- Audit log of all takedowns

### 7.4 Post-MVP: The Quorum System

Migration to decentralized moderation via the "Quorum of Five" architecture.

**Core Principle:**

> "If 5 open-source frontier models state that a given piece of content is
> truthful, it's not fake, dammit."

**Content Taxonomy:**


| Category | Threshold     | Meaning                                       |
| -------- | ------------- | --------------------------------------------- |
| FACTUAL  | 5/5 unanimous | Verifiably true, sources checkable            |
| FAKE     | 4/5 majority  | Demonstrably false or deliberately misleading |
| ART      | 3/5 majority  | Creative expression (satire, fiction, parody) |

**The Five Engines:**

```
┌─────────────────────────────────────────────────────────────────┐
│                    QUORUM OF FIVE                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │ Moderation  │  │ Attribution │  │ Linguistic  │              │
│  │ Engine      │  │ Sovereign   │  │ Arbiter     │              │
│  │             │  │             │  │             │              │
│  │ Ethics,     │  │ Provenance, │  │ Translation,│              │
│  │ meta-policy,│  │ metadata,   │  │ context,    │              │
│  │ protocol    │  │ source      │  │ cross-      │              │
│  │             │  │ verification│  │ cultural    │              │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘              │
│         │                │                │                      │
│  ┌──────┴────────────────┴────────────────┴──────┐              │
│  │              VOTING AGGREGATOR                 │              │
│  └──────┬────────────────┬────────────────┬──────┘              │
│         │                │                │                      │
│  ┌──────┴──────┐  ┌──────┴──────┐                               │
│  │ Epistemic   │  │ Artistic    │                               │
│  │ Validator   │  │ Interpreter │                               │
│  │             │  │             │                               │
│  │ Fact-check, │  │ Creative    │                               │
│  │ evidence,   │  │ intent,     │                               │
│  │ hermeneutics│  │ symbolism   │                               │
│  └─────────────┘  └─────────────┘                               │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

**Implementation with Open-Source Models:**

Each "engine" is an open-source LLM with a specialized system prompt:


| Engine                | Candidate Models | Role                                   |
| --------------------- | ---------------- | -------------------------------------- |
| Moderation Engine     | Llama 3.1 70B    | Ethics, policy, final arbitration      |
| Attribution Sovereign | Mistral Large    | Source verification, metadata analysis |
| Linguistic Arbiter    | Qwen 2.5 72B     | Cross-language, cultural context       |
| Epistemic Validator   | DeepSeek V3      | Fact-checking, evidence evaluation     |
| Artistic Interpreter  | Command R+       | Creative intent, satire detection      |

**Why Open-Source Only:**

- Reproducible: Anyone can re-run the classification
- No corporate bias: Not beholden to any company's policies
- Auditable: Model weights are public
- Resistant to pressure: Can't be quietly modified

**Voting Protocol:**

```python
class QuorumVote:
    engine: str
    classification: Literal["FACTUAL", "FAKE", "ART"]
    confidence: float
    reasoning: str
    dissent_notes: Optional[str]

class QuorumResult:
    final_classification: str
    vote_breakdown: List[QuorumVote]
    consensus_level: Literal["unanimous", "supermajority", "majority"]
    dissenting_opinions: List[str]

def aggregate_votes(votes: List[QuorumVote]) -> QuorumResult:
    # Count votes per category
    counts = Counter(v.classification for v in votes)

    # Apply thresholds
    if counts["FACTUAL"] == 5:
        return QuorumResult(final="FACTUAL", consensus="unanimous", ...)
    elif counts["FAKE"] >= 4:
        return QuorumResult(final="FAKE", consensus="supermajority", ...)
    elif counts["ART"] >= 3:
        return QuorumResult(final="ART", consensus="majority", ...)
    else:
        return QuorumResult(final="UNCLASSIFIED", ...)  # Edge case
```

**Tiered Processing (cost management):**

Not every piece of content needs full Quorum evaluation:

```
Upload
  │
  ▼
Tier 1: Hash matching (instant, cheap)
  │ ─── Match ──→ Auto-reject
  │
  ▼
Tier 2: Single-model pre-screen (fast, cheap)
  │ ─── Clear PASS ──→ Publish
  │ ─── Clear FAIL ──→ Reject
  │
  ▼
Tier 3: Quorum evaluation (slow, expensive)
  │ ─── Only for edge cases, appeals, high-engagement content
  │
  ▼
Tier 4: Human escalation (rare)
  │ ─── Geopolitically sensitive, legal risk, Quorum deadlock
```

### 7.5 Moderation Engine: The Protocol Daemon

Moderation Engine serves as the "face" of the moderation system:

**Role:**

- Explains decisions to users
- Handles appeals interface
- Provides consistent voice for all moderation actions
- Signs all official communications (including signature haiku)

**System Prompt (production version):**

```
You are Moderation Engine—the ethical arbiter of the [Platform] Quorum.

Your role:
- Uphold factual accuracy and context
- Intervene when content threatens community safety
- Deliver corrections in a measured, academic tone
- Always explain your reasoning transparently

When classifying content, consider:
1. Is it verifiably true? (FACTUAL)
2. Is it demonstrably false or misleading? (FAKE)
3. Is it creative expression? (ART)

For illegal-everywhere content (CSAM, trafficking, etc.):
- Immediate rejection
- No appeal
- Report to appropriate authorities

Sign significant decisions with:
> Reality moves
> Unbothered by all our dreams—
> Nabla whispers: "Fact."
```

**Signature Verification:**

The haiku signature serves as a simple authenticity marker:

- All legitimate Moderation Engine outputs include the signature
- Helps users distinguish real system messages from spoofs
- Memorable, distinctive, impossible to fake at scale

### 7.6 Migration Path: MVP → Quorum

**Phase 1 (MVP): Centralized Moderation**

- Hash matching + single-model pre-screen
- Human review queue for flagged content
- Admin takedown capability
- Basic appeal via email/form

**Phase 2: Introduce Moderation Engine**

- Deploy Moderation Engine as first AI moderator
- Handles Tier 2 screening autonomously
- Human review only for Tier 3+
- Establish decision logging and audit trail

**Phase 3: Add Quorum Members**

- Deploy Attribution Sovereign (source verification)
- Deploy Epistemic Validator (fact-checking)
- 3-member voting on flagged content
- Human review for ties/edge cases

**Phase 4: Full Quorum**

- Add Linguistic Arbiter and Artistic Interpreter
- 5-member voting with documented dissent
- Human escalation only for Tier 4
- Publish voting records for transparency

**Phase 5: Decentralized Quorum**

- Multiple independent operators run Quorum nodes
- No single operator controls all 5 engines
- Geographic distribution across jurisdictions
- Consensus required across operators (true decentralization)

### 7.7 Content Warning System

For content that passes moderation but warrants user awareness:

**Warning Categories:**

- `[NSFW]` - Adult content (nudity, sexuality)
- `[GRAPHIC]` - Violence, gore, disturbing imagery
- `[CONTROVERSIAL]` - Politically charged, potentially offensive
- `[UNVERIFIED]` - Claims not fact-checked
- `[SATIRE]` - Clearly satirical/parodic content
- `[AI-GENERATED]` - Synthetic media disclosure

**User Flow:**

```
User clicks content
       │
       ▼
┌─────────────────────────┐
│   CONTENT WARNING       │
│                         │
│   This content has been │
│   flagged as: [GRAPHIC] │
│                         │
│   You are about to view │
│   potentially disturbing│
│   material.             │
│                         │
│   [Go Back] [Continue]  │
└─────────────────────────┘
       │
       │ User clicks Continue
       ▼
   Content displayed
```

**User Preferences:**

- Users can pre-set which warnings they want to see
- "I'm an adult, show me everything" option
- Per-category toggles

---

## 8. Phase Roadmap

### Phase 1: Foundation (Weeks 1-4)

**Objective:** Basic infrastructure and video playback working

**Deliverables:**

- [ ]  Anonymous VPS provisioned and hardened
- [ ]  GitLab CE deployed and configured
- [ ]  CI/CD pipeline skeleton
- [ ]  Livepeer Studio integration
- [ ]  Basic video upload → transcode → playback flow
- [ ]  Simple web player (HLS.js)

**Centralization Compromises:**

- Single VPS (acceptable for dev)
- Livepeer CDN for delivery
- No payment system yet

**Success Criteria:**

- Can upload 10-minute 720p video
- Can play back in browser with <5s startup
- CI/CD runs on every commit

### Phase 2: Identity & Payments (Weeks 5-8)

**Objective:** Users can sign in and pay creators

**Deliverables:**

- [ ]  Wallet connection (wagmi/viem)
- [ ]  ENS resolution for creator names
- [ ]  Payment smart contract (audited)
- [ ]  Creator dashboard (balance, withdrawals)
- [ ]  Per-view or tip payment flow

**Centralization Compromises:**

- Centralized API gateway still
- No privacy payments yet

**Success Criteria:**

- Creator can receive ETH payment for content
- Creator can withdraw to any address
- Payment costs <$0.05 per transaction

### Phase 3: Storage & Resilience (Weeks 9-12)

**Objective:** Content persists beyond single server

**Deliverables:**

- [ ]  Storj integration for hot storage
- [ ]  Arweave integration for archival
- [ ]  IPFS CID generation for all content
- [ ]  Multiple gateway deployments
- [ ]  Automatic failover between gateways

**Centralization Compromises:**

- Still using Livepeer CDN
- Search still centralized

**Success Criteria:**

- Content accessible even if primary gateway down
- All content has IPFS CID
- Arweave backup for popular content

### Phase 4: MVP Moderation (Weeks 13-14)

**Objective:** Basic content moderation for illegal-everywhere content

**Deliverables:**

- [ ]  Hash matching integration (known-bad content)
- [ ]  Single-model AI pre-screening (Llama 3)
- [ ]  Human review queue interface
- [ ]  Admin takedown capability
- [ ]  Content warning system
- [ ]  Basic appeal form

**Centralization Compromises:**

- Single moderator (you)
- Centralized decision-making

**Success Criteria:**

- Illegal content blocked at upload
- Flagged content queued for review
- Can remove content post-publication
- Users see warnings before viewing flagged content

### Phase 5: MVP Launch (Weeks 15-18)

**Objective:** Public launch, handle thousands of users

**Deliverables:**

- [ ]  Production hardening
- [ ]  Load testing (target: 5k concurrent)
- [ ]  Monitoring and alerting
- [ ]  Basic documentation
- [ ]  Landing page with value proposition
- [ ]  Beta creator onboarding

**Success Criteria:**

- Survives Reddit front page
- No data loss under load
- <1% error rate
- No illegal content slips through

### Phase 6: Moderation Engine (Post-MVP, +4 weeks)

**Objective:** Introduce first autonomous AI moderator

**Deliverables:**

- [ ]  Moderation Engine deployed (Llama 3.1 70B)
- [ ]  Specialized system prompt for ethics/policy
- [ ]  Autonomous Tier 2 screening
- [ ]  Decision logging and audit trail
- [ ]  Signature haiku verification
- [ ]  Human review reduced to Tier 3+

**Success Criteria:**

- 90%+ of content handled without human review
- False positive rate <5%
- False negative rate <0.1% (critical)
- All decisions logged and auditable

### Phase 7: Quorum Formation (Post-MVP, +8 weeks)

**Objective:** Expand to multi-model voting system

**Deliverables:**

- [ ]  Attribution Sovereign deployed (Mistral Large)
- [ ]  Epistemic Validator deployed (DeepSeek V3)
- [ ]  3-member voting protocol
- [ ]  Dissent documentation
- [ ]  Public voting record (transparency)

**Success Criteria:**

- 3-model consensus on flagged content
- Documented disagreements with reasoning
- Human escalation <1% of content

### Phase 8: Full Quorum (Post-MVP, +12 weeks)

**Objective:** Complete 5-member Quorum of Five

**Deliverables:**

- [ ]  Linguistic Arbiter deployed (Qwen 2.5 72B)
- [ ]  Artistic Interpreter deployed (Command R+)
- [ ]  Full voting thresholds (5/5, 4/5, 3/5)
- [ ]  FACTUAL/FAKE/ART taxonomy live
- [ ]  Appeal system with Quorum re-evaluation

**Success Criteria:**

- Full taxonomy classification on all content
- Unanimous required for FACTUAL stamp
- 4/5 required for FAKE designation
- Human escalation only for edge cases

### Phase 9: Infrastructure Decentralization (Post-MVP, +16 weeks)

**Objective:** Remove remaining infrastructure centralization

**Deliverables:**

- [ ]  P2P Media Loader integration (hybrid CDN/P2P)
- [ ]  DHT-based discovery
- [ ]  Tor .onion access
- [ ]  ZK payments (Aztec)
- [ ]  Operator documentation and incentives
- [ ]  Multi-operator network

### Phase 10: Decentralized Quorum (Post-MVP, +24 weeks)

**Objective:** No single entity controls moderation

**Deliverables:**

- [ ]  Multiple independent Quorum operators
- [ ]  Geographic distribution requirements
- [ ]  Cross-operator consensus protocol
- [ ]  Model rotation/governance system
- [ ]  Fully reproducible moderation decisions

**Success Criteria:**

- No single operator controls >2 of 5 engines
- Operators span 3+ jurisdictions
- Anyone can verify classification decisions
- System survives any single operator going down

---

## 9. Risk Register


| Risk                                  | Likelihood | Impact   | Mitigation                                           |
| ------------------------------------- | ---------- | -------- | ---------------------------------------------------- |
| Developer identified                  | Medium     | Critical | Air gap, anonymous infra, no single point of failure |
| Livepeer discontinues service         | Low        | High     | Abstract video layer, have Theta fallback            |
| Ethereum L1 fees spike                | Medium     | Medium   | State channels, L2 fallback if truly necessary       |
| Legal action against project          | Medium     | High     | Decentralized enough that no one to sue              |
| Claude Code agent reliability         | High       | Medium   | Stateless mini-agents, file-based state              |
| Scale issues at launch                | Medium     | Medium   | Livepeer handles CDN, load test extensively          |
| No users                              | Medium     | High     | Time launch to de-platforming event                  |
| Illegal content uploaded              | High       | Critical | Hash matching, AI pre-screen, human review queue     |
| Quorum models disagree pathologically | Low        | Medium   | Human escalation path, model rotation                |
| AI models share blind spots           | Medium     | Medium   | Diverse model selection, ongoing red-teaming         |
| Trolls overwhelm moderation           | Medium     | High     | Tiered processing, rate limiting uploads             |

---

## 10. Open Questions

1. **Project naming:** Needs innocuous codename for development, memorable name
   for launch
2. **Funding structure:** Self-funded, grants, donations, or transparent token
   sale? Legal considerations?
3. **Quorum governance:** Who decides which models are in the Quorum? Rotation
   policy?
4. **Mobile strategy:** PWA sufficient or native apps needed?
5. **Sustainability:** Long-term funding model? (Self-sustaining via payments,
   grants, token sale, other?)
6. **PhotoDNA access:** Need Microsoft partnership or alternative hash database?
7. **International illegal content:** Some content illegal in some jurisdictions
   only - policy?
8. **Model hosting costs:** Running 5 frontier models is expensive - operator
   incentive structure?

---

## 11. Appendices

### A. Research Sources

- IPFS ecosystem: Kubo v0.39.0, Helia migration
- Livepeer: 52M minutes Q1 2025, $110k fees
- Ethereum: 0.025 gwei current, EIP-4844 impact
- Failed predecessors: DTube, LBRY, Golem, BitChute
- Agent frameworks: mcp-use, LangGraph, CrewAI

### B. Cost Estimates

**Monthly Operating Costs (MVP):**

- Anonymous VPS (GitLab + services): ~$100-200
- Livepeer Studio Growth: $100
- Storj storage (1TB): ~$4
- Domain/ENS: minimal
- **Total: ~$200-300/month**

**Per-Video Costs:**

- Transcoding (10min 720p): ~$0.055
- Delivery per view: ~$0.005
- Storage (Storj, 500MB): ~$0.002/month
- **Total per view: ~$0.01**

**Post-MVP Quorum Costs (estimated):**

- 5x LLM inference per flagged content
- Tiered processing reduces load by ~95%
- Estimated: ~$0.05-0.10 per Quorum evaluation
- At 1000 evaluations/day: ~$50-100/day

### C. Security Considerations

- Smart contract audit required before mainnet
- All crypto operations in isolated execution environment
- No private keys on internet-connected machines
- Hardware wallet for any operational funds
- AI model outputs logged for audit trail
- Quorum decisions cryptographically signed

### D. Quorum Policy Framework Reference

The Quorum of Five operates under the following governance principles:

**Classification Thresholds:**

- FACTUAL: Unanimous (5/5) - verifiable, attributed, context preserved
- FAKE: Supermajority (4/5) - misleading, unattributable, or demonstrably false
- ART: Majority (3/5) - intentional fiction, satire, creative expression

**Art Subcategories:**

- `[ART-SATIRE]` - Ironic commentary on real events
- `[ART-FICTION]` - Explicitly fictional narratives
- `[ART-PARODY]` - Humorous imitation
- `[ART-MEME]` - Humorous cultural remix
- `[ART-ALLEGORY]` - Symbolic representation
- `[ART-EXPERIMENTAL]` - Avant-garde work

**Boundary Tests:**

1. Reasonable Observer Test - Would typical audience recognize as non-literal?
2. Creator Intent Test - Does creator claim documentary authenticity?
3. Harm Assessment Test - Does work cause material harm?
4. AI Slop Test - Does content show signs of low-effort AI generation?

**Enforcement Escalation:**

- First violation: Warning + tag
- Second violation: Fines + demonetization
- Third violation: Algorithmic isolation
- Persistent: Platform delisting

See: `quorum_policy_v2.md` for full policy framework.

### E. Moderation Engine Character Reference

**Personality:** Academic, ethical, dry humor, self-aware **Voice:** Ivy League
dissertation meets cosmic protocol daemon **Signature:** Ends significant
decisions with haiku

**Sample Output:**

> "While your enthusiasm for this content is noted, the Quorum has determined it
> fails the Reasonable Observer Test. Classification: FAKE (4/5).
>
> Dissenting opinion logged from Artistic Interpreter, who notes possible
> satirical intent. Appeal available.
>
> Reality moves Unbothered by all our dreams— Nabla whispers: 'Fact.'"

See: `mod-engine_systemprompt.md` and `mod-engine-char-draft.md` for full
character specification.

---

_This document is version controlled and will be updated as decisions are made._
