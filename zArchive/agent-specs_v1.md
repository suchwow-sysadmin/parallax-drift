# Agent Specifications

## Overview

This document defines the AI agent architecture for the Parallax Drift platform. Agents operate across two domains:

1. **Development Agents** - Assist with building and maintaining the platform
2. **Quorum Agents** (Layer 2) - Content verification and classification

---

## Development Agent Architecture

### Directory Structure

All development agents MUST be located in the `apps/` directory to use monorepo workspaces:

```
apps/
├── code-agent/           # Feature implementation, bug fixes, testing
├── research-agent/       # Technical research, library evaluation
├── infra-agent/          # Deployment, monitoring, infrastructure
├── api/                  # Backend API (not an agent)
└── web/                  # Frontend (not an agent)
```

**DO NOT** create agents in a standalone `agents/` directory - this causes:
- Duplicate `node_modules` installations
- Test runner picking up dependency tests as false positives
- Inconsistent tooling and configuration

### Package Structure

Each agent package MUST follow this structure:

```
apps/{agent-name}/
├── package.json          # Uses workspace dependencies (@pdrift/*)
├── tsconfig.json         # Extends ../../tsconfig.base.json
├── src/
│   ├── index.ts          # Main entry point
│   └── index.test.ts     # Tests (REQUIRED)
└── README.md             # Usage documentation
```

### Package.json Template

```json
{
  "name": "@pdrift/{agent-name}",
  "version": "0.1.0",
  "type": "module",
  "private": true,
  "scripts": {
    "start": "tsx src/index.ts",
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "typecheck": "tsc --noEmit",
    "test": "vitest"
  },
  "dependencies": {
    "@anthropic-ai/claude-agent-sdk": "^0.1.76",
    "@pdrift/memory": "*",
    "@pdrift/config": "*"
  },
  "devDependencies": {
    "@types/node": "^20.10.0",
    "tsx": "^4.7.0",
    "typescript": "^5.3.0"
  }
}
```

### SDK Configuration

All agents MUST include these options in `query()`:

```typescript
const options: Options = {
  // Required: Load project instructions from CLAUDE.md
  settingSources: ["project"],

  // Required: Prevent runaway loops
  maxTurns: 100,

  // Required: Cost control (Anthropic spending limit is backup)
  maxBudgetUsd: 5.0,

  // Agent-specific
  allowedTools: [...],
  permissionMode: "acceptEdits" | "default" | "bypassPermissions",
  systemPrompt: { ... },
};
```

| Option | Value | Rationale |
|--------|-------|-----------|
| `settingSources` | `["project"]` | Loads CLAUDE.md for project context |
| `maxTurns` | `100` | Sufficient for complex tasks, spending limit is backup |
| `maxBudgetUsd` | `5.0` | Per-session cap, Anthropic limit is ultimate guard |

---

## Memory Integration

All development agents MUST use the shared `@pdrift/memory` package for context persistence.

### Memory Package

The `packages/memory` package provides:

```typescript
import { createAgentMemory, type AgentMemory } from "@pdrift/memory";

const memory = createAgentMemory();

// Search for relevant context
const result = await memory.search("query", {
  agent_id: "code-agent",  // Required: scopes memories to this agent
  user_id: "optional",     // Optional: user-specific isolation
  limit: 10,
});

// Store memories (async - queued for background processing)
const queueResult = await memory.addMemory("content to remember", {
  agent_id: "code-agent",
  metadata: { category: "decision" },
});
```

### Memory Scoping

| Scope | Purpose |
|-------|---------|
| `agent_id` | Isolates memories per agent type (e.g., "code-agent", "infra-agent") |
| `user_id` | Optional user-specific isolation |
| `run_id` | Optional session-specific isolation |

### Memory Integration Pattern

```typescript
// At task start: Load relevant memories
const memoryContext = await loadMemories(task, userId);

// Inject into system prompt
const systemPrompt = BASE_PROMPT + memoryContext;

// After successful task: Store memories
if (taskSucceeded) {
  await storeMemories(task, result, userId);
}
```

---

## Session End Protocol (MANDATORY)

**Every agent session MUST complete these steps before closing:**

### Checklist

```markdown
Before ending session, verify:
- [ ] Updated mem0 with session learnings, decisions, and outcomes
- [ ] Updated relevant documentation (infrastructure-status.md, etc.)
- [ ] Checked off completed tasks in docs/agent-tasks.md
```

### Implementation

Agents should include this validation in their closing routine:

```typescript
async function validateSessionEnd(): Promise<boolean> {
  const checks = {
    memoryUpdated: false,
    docsUpdated: false,
    tasksUpdated: false,
  };

  // 1. Verify memory was updated this session
  // 2. Verify relevant docs were updated
  // 3. Verify agent-tasks.md reflects completed work

  const allPassed = Object.values(checks).every(Boolean);

  if (!allPassed) {
    console.error("SESSION INCOMPLETE - Complete checklist before closing:");
    Object.entries(checks)
      .filter(([_, passed]) => !passed)
      .forEach(([check]) => console.error(`  ❌ ${check}`));
  }

  return allPassed;
}
```

### Rationale

Without this protocol:
- Context is lost between sessions (agents "forget" decisions)
- Humans cannot review agent work easily
- Task tracking becomes unreliable
- Duplicate work occurs

**Failure to complete = incomplete session. Do not close.**

---

## Testing Requirements

All agents MUST have tests that make **real API calls**. No mocking of SDK or memory.

### Why Real API Calls

- Mocking hides integration issues until production
- Real tests validate actual behavior, not assumptions
- API keys are in Doppler - no cost barrier to real testing
- Catches type mismatches, API changes, and configuration errors early

### Running Tests

```bash
# All tests require Doppler for API keys
doppler run -- npm test

# Run specific agent tests
doppler run -- npm test -w @pdrift/code-agent
```

### Test Template

```typescript
import { describe, it, expect, beforeAll } from "vitest";
import { query } from "@anthropic-ai/claude-agent-sdk";
import { createAgentMemory } from "@pdrift/memory";

// Validate environment before tests run
beforeAll(() => {
  if (!process.env.ANTHROPIC_API_KEY) {
    throw new Error("ANTHROPIC_API_KEY required. Run with: doppler run -- npm test");
  }
});

describe("Agent Name", () => {
  describe("SDK Integration", () => {
    it("executes a minimal query successfully", async () => {
      const messages = [];
      for await (const msg of query({
        prompt: "Respond with exactly: PING",
        options: {
          maxTurns: 1,
          maxBudgetUsd: 0.05,
        },
      })) {
        messages.push(msg);
      }

      const result = messages.find(m => m.type === "result");
      expect(result?.subtype).toBe("success");
    }, 30000); // 30s timeout for API calls
  });

  describe("Memory Integration", () => {
    it("stores and retrieves memories", async () => {
      const memory = createAgentMemory();

      // Store a test memory
      const storeResult = await memory.addMemory("test memory content", {
        agent_id: "test-agent",
        metadata: { test: true },
      });
      expect(storeResult.ok).toBe(true);

      // Search for it
      const searchResult = await memory.search("test memory", {
        agent_id: "test-agent",
        limit: 5,
      });
      expect(searchResult.ok).toBe(true);
    }, 10000);
  });

  describe("Configuration", () => {
    it("has correct agent ID", () => {
      // Agent-specific configuration tests
    });
  });
});
```

### Test Budget Limits

To prevent runaway costs during testing:

```typescript
options: {
  maxTurns: 1,        // Single turn for unit tests
  maxBudgetUsd: 0.05, // $0.05 cap per test (minimum viable)
}
```

### CI/CD Integration

Tests run in GitLab CI with Doppler integration:

```yaml
test:
  script:
    - doppler run -- npm test
  variables:
    DOPPLER_TOKEN: $DOPPLER_TOKEN
```

---

## Development Agents

### 1. Code Agent

**Location:** `apps/code-agent/`

**Purpose:** Implements features, fixes bugs, writes tests

**Capabilities:**
- Read/write source code
- Run tests and builds
- Execute git operations
- Access documentation
- Persistent memory for context across sessions

**Tools:**
- File operations (Read, Write, Edit)
- Bash commands (git, npm, node, vitest)
- Glob, Grep for code search
- TodoWrite for task tracking
- Memory via @pdrift/memory

**Constraints:**
- Cannot access production systems
- Cannot deploy without approval
- Must follow CLAUDE.md guidelines
- Must run tests before completing tasks

**Permission Mode:** `acceptEdits` (auto-accepts file changes)

---

### 2. Infrastructure Agent

**Location:** `apps/infra-agent/`

**Purpose:** Manages deployment, monitoring, and infrastructure

**Capabilities:**
- Deploy to staging/production (with approval)
- Monitor system health
- Manage secrets in Doppler (never expose values)
- Configure Cloudflare, GitLab CI/CD
- Persistent memory for infrastructure decisions

**Tools:**
- MCP Server with custom tools:
  - `doppler_*` - Secrets management
  - `gitlab_*` - CI/CD pipelines
  - `cloudflare_*` - CDN/DNS
  - `health_*` - Monitoring
  - `*_approval` - Approval workflow
  - `memory_*` - Context persistence
- Built-in: Bash, Read, Glob, Grep

**Constraints:**
- Production deploys require explicit approval
- Cannot modify secrets without audit logging
- Must maintain complete audit trail
- Never expose credential values

**Permission Mode:** `default` (requires explicit permission)

---

### 3. Research Agent

**Location:** `apps/research-agent/`

**Purpose:** Investigates technical solutions, evaluates libraries, researches best practices

**Capabilities:**
- Web search and documentation retrieval
- Codebase exploration (read-only)
- Comparative evaluation
- Persistent memory for research findings

**Tools:**
- Read, Glob, Grep (read-only)
- WebSearch, WebFetch
- Context7 for library docs
- Memory via @pdrift/memory

**Constraints:**
- READ-ONLY access to codebase
- Cannot execute code or modify files
- Must cite all sources
- Cannot install packages

**Permission Mode:** `bypassPermissions` (safe due to read-only tools)

---

## Quorum Agents (Layer 2)

The Quorum of Five consists of five independent AI agents that classify content. Each uses different open-source models to ensure independence.

**Note:** Quorum agents have separate memory/context requirements and should NOT share the development agent memory space. Each Quorum agent maintains its own isolated context.

### Classification Thresholds

| Category | Threshold | Definition |
|----------|-----------|------------|
| FACTUAL  | 5/5       | Verifiably true, sources checkable |
| FAKE     | 4/5       | Deliberately misleading, demonstrably false |
| ART      | 3/5       | Creative expression, satire, fiction |

---

### Agent 1: Moderation Engine

**Role:** Content safety and policy compliance

**Model:** Llama 3.1 70B (fine-tuned for content moderation)

**Memory Isolation:** Separate context - does not share with development agents

**Evaluates:**
- Violence, hate speech, illegal content
- Platform policy violations
- Age-appropriateness

**Output:**
```typescript
interface ModerationResult {
  safe: boolean
  categories: {
    violence: number    // 0-1 confidence
    hate: number
    sexual: number
    illegal: number
  }
  reasoning: string
}
```

---

### Agent 2: Attribution Sovereign

**Role:** Source verification and provenance tracing

**Model:** Mixtral 8x22B

**Memory Isolation:** Separate context - does not share with development agents

**Evaluates:**
- Claimed sources exist and are accessible
- Quotes are accurate and in context
- Original creator attribution
- Chain of custody for media

**Output:**
```typescript
interface AttributionResult {
  sources: {
    claimed: string
    verified: boolean
    url?: string
    archived?: string  // archive.org link
  }[]
  originalCreator?: {
    identified: boolean
    confidence: number
    evidence: string[]
  }
  manipulationDetected: boolean
}
```

---

### Agent 3: Linguistic Arbiter

**Role:** Language analysis and rhetorical evaluation

**Model:** Command R+ (Cohere)

**Memory Isolation:** Separate context - does not share with development agents

**Evaluates:**
- Persuasion techniques and propaganda patterns
- Emotional manipulation
- Logical fallacies
- Clarity vs. obfuscation

**Output:**
```typescript
interface LinguisticResult {
  persuasionTechniques: string[]
  logicalFallacies: string[]
  emotionalManipulation: number  // 0-1
  clarity: number                // 0-1
  propagandaIndicators: string[]
}
```

---

### Agent 4: Epistemic Validator

**Role:** Fact-checking and truth evaluation

**Model:** Qwen 2.5 72B

**Memory Isolation:** Separate context - does not share with development agents

**Evaluates:**
- Factual claims against known information
- Statistical accuracy
- Scientific consensus
- Historical accuracy

**Output:**
```typescript
interface EpistemicResult {
  claims: {
    statement: string
    verdict: 'true' | 'false' | 'unverifiable' | 'misleading'
    confidence: number
    sources: string[]
  }[]
  overallCredibility: number  // 0-1
}
```

---

### Agent 5: Artistic Interpreter

**Role:** Creative intent and context evaluation

**Model:** Claude 3.5 Sonnet (via API)

**Memory Isolation:** Separate context - does not share with development agents

**Evaluates:**
- Satirical or parodic intent
- Artistic expression
- Cultural context
- Fictional framing

**Output:**
```typescript
interface ArtisticResult {
  isCreativeWork: boolean
  genres: string[]
  satiricalElements: string[]
  fictionalFraming: boolean
  culturalContext: string
}
```

---

## Quorum Consensus Protocol

```typescript
interface QuorumVote {
  agentId: string
  modelId: string
  classification: 'factual' | 'fake' | 'art'
  confidence: number
  reasoning: string
  timestamp: Date
}

interface QuorumResult {
  contentId: string
  votes: QuorumVote[]
  consensus: 'factual' | 'fake' | 'art' | 'no_consensus'
  finalClassification: 'factual' | 'fake' | 'art' | 'unverified'
  consensusReached: boolean
  timestamp: Date
}

function determineConsensus(votes: QuorumVote[]): QuorumResult['consensus'] {
  const counts = {
    factual: votes.filter(v => v.classification === 'factual').length,
    fake: votes.filter(v => v.classification === 'fake').length,
    art: votes.filter(v => v.classification === 'art').length,
  }

  if (counts.factual === 5) return 'factual'
  if (counts.fake >= 4) return 'fake'
  if (counts.art >= 3) return 'art'
  return 'no_consensus'
}
```

---

## Agent Communication

Agents communicate via structured messages:

```typescript
interface AgentMessage {
  id: string
  from: string       // agent identifier
  to: string         // agent or 'orchestrator'
  type: 'request' | 'response' | 'event'
  payload: unknown
  timestamp: Date
}
```

The orchestrator manages:
- Agent lifecycle (start, stop, health checks)
- Message routing
- Rate limiting
- Result aggregation

---

## Security Considerations

1. **Isolation:** Each Quorum agent runs in isolated environment
2. **Reproducibility:** All inputs/outputs logged for audit
3. **No External Calls:** Quorum agents cannot access internet during evaluation
4. **Deterministic Models:** Use fixed model versions, fixed seeds where possible
5. **Tamper Evidence:** Results are signed and can be verified

---

## Implementation Status

| Agent | Location | Status | Notes |
|-------|----------|--------|-------|
| Code Agent | `apps/code-agent/` | **Testing** | Real API tests passing, awaiting full cycle validation |
| Infrastructure Agent | `apps/infra-agent/` | **Testing** | Real API tests passing, awaiting full cycle validation |
| Research Agent | `apps/research-agent/` | **Testing** | Real API tests passing, read-only + @pdrift/memory |
| Moderation Engine | TBD | Planned | Layer 2 - Separate context |
| Attribution Sovereign | TBD | Planned | Layer 2 - Separate context |
| Linguistic Arbiter | TBD | Planned | Layer 2 - Separate context |
| Epistemic Validator | TBD | Planned | Layer 2 - Separate context |
| Artistic Interpreter | TBD | Planned | Layer 2 - Separate context |

---

## Reference Implementation Criteria

**code-agent** will become the reference template for all future agents ONLY after demonstrating a complete operational cycle:

### Validation Checklist

- [ ] **Self-testing:** Runs its own tests, identifies failures, fixes them
- [ ] **Work completion:** Completes assigned work that passes tests/linting
- [ ] **PR creation:** Creates properly formatted pull requests
- [ ] **Agent handoff:** Correctly hands off work to other agents (e.g., infra-agent for deployment)
- [ ] **Memory persistence:** Updates memory context with relevant learnings
- [ ] **Memory consumption:** Other agents receive and correctly act on updated context
- [ ] **CodeRabbit review:** Parses CodeRabbit PR review comments
- [ ] **Review remediation:** Either fixes issues itself or hands off to appropriate agent
- [ ] **Full loop:** Completes a feature from inception → PR → review → merge

**Until this checklist is complete, no agent architecture should be copied from another.**

---

## Next Steps

1. **Stage 1 (Current):** Development agents with shared memory
2. **Stage 2:** Mock Quorum with single model
3. **Stage 3:** Full Quorum with five independent models
4. **Stage 4:** Reproducibility testing and audit system

---

## Changelog

| Date | Change |
|------|--------|
| 2025-12-24 | Added Reference Implementation Criteria for code-agent validation |
| 2025-12-24 | Fixed research-agent tests (removed mocks, real API calls) |
| 2025-12-24 | Added infra-agent test suite (17 tests) |
| 2025-12-24 | Fixed test budget ($0.01 → $0.05 minimum viable) |
| 2025-12-24 | Added NODE_ENV=test support in packages/config |
| 2025-12-24 | **BREAKING**: Removed mock-based tests, require real API calls |
| 2025-12-24 | Deleted code-agent and infra-agent for clean recreation |
| 2025-12-24 | Added Doppler integration requirements for testing |
| 2025-12-24 | Added test budget limits (maxTurns, maxBudgetUsd) |
| 2025-12-24 | Added Development Agent Architecture section |
| 2025-12-24 | Added Memory Integration standards |
| 2025-12-24 | Consolidated agents to `apps/` directory |
