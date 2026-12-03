# Parallax Drift MVP

# Set Up Worktrees Using Phantom CLI




# Agents

## Agent Tooling Stack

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
remote-gitlab       # Anonymous GitLab instance - only self-hosted, cloud Gitlab uses Gitlab CLI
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
                        |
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

## Configure

- /sdk
- tag spec document
    - See docs/agent-specs.md

** MUST be located in /apps not /agents **

## Mem0 Setup for Shared Agent Memory Context

### Create Shared Agent Memory Package

### Ensure Spec Contains Instructions on Updates/Retrieval - Including Default Agent/CLAUDE.md

### Coderabbit Auto-Fixing

## Run

FROM WORKTREE:

doppler run -- npm start -w @<mem-pkg-name>/<agent-name> "<tasks+descriptions>"
