# AI Foundation

Personal notes on AI agents and Devin CLI.

- [1. Core Concepts](#1-core-concepts)
- [2. Choosing the Right Mechanism](#2-choosing-the-right-mechanism)
- [3. Configuration](#3-configuration)
- [4. AGENTS.md](#4-agentsmd)
- [5. Triggered Rules](#5-triggered-rules)
- [6. Skills](#6-skills)
- [7. Hooks](#7-hooks)
- [8. Cost: Tokens & ACU](#8-cost-tokens--acu)
- [9. Writing Good Prompts](#9-writing-good-prompts)

---

## 1. Core Concepts

### Glossary

| Term | Meaning |
|---|---|
| **LLM** | The "brain": a text-prediction model trained on massive data (Claude, GPT, Gemini). Can only produce text on its own. |
| **AI agent** | LLM + tools + a loop. Tools (read files, run commands, search web) let it *act*, not just talk. Devin, Cursor, Claude Code are agents. |
| **Token** | The unit LLMs process text in (~3-4 characters). Everything costs tokens. |
| **ACU** | Agent Compute Unit — Devin's billing unit. Bundles token usage + tool calls + compute time. |
| **Context** | All the info the AI has access to right now (chat history, files, code). |
| **Context window** | The max amount of that info the AI can hold at once — its memory limit. |
| **Context engineering** | Choosing **what** info/files to feed the AI. |
| **Prompt engineering** | Choosing **how** to word your instructions. |
| **RAG** | Retrieval-Augmented Generation. Retrieve relevant info first, then generate an answer based on it. Grounds answers in real data instead of guessing. |
| **MCP** | Model Context Protocol. A standard for connecting agents to external tools (Jira, Confluence, DBs, wikis). |
| **Tool** | One specific action an agent can perform (`read`, `edit`, `exec`, `grep`, `glob`, or an MCP call). |

### Models vs Tools

**Models** = the brain. **Tools** = the hands (file access, terminal, git, browser).

Most tools let you swap the model. "Devin running Claude Opus" and "Cursor running Claude Opus" use the *same brain* but different *hands* and different *system prompts*.

| Company | Models | Agent tools |
|---|---|---|
| OpenAI | GPT-4, GPT-5 | Codex CLI |
| Anthropic | Claude (Opus, Sonnet, Haiku) | Claude Code |
| Google | Gemini | — |
| Cognition | SWE-1.x | Devin, Windsurf |
| Anysphere | — | Cursor |
| GitHub / Microsoft | — | Copilot |

**Autonomy levels:**

```
Autocomplete only              ->  GitHub Copilot (original)
Chat + edit in IDE             ->  Cursor, Windsurf, Copilot Chat
Autonomous agent in terminal   ->  Devin CLI, Claude Code, Codex CLI
Autonomous agent in cloud      ->  Devin (cloud sessions)
```

### Selecting a Model in Devin

Short names always resolve to the latest version in that family: `opus`, `sonnet`, `swe`, `codex`, `gemini`.

```bash
devin --model opus -- refactor this module   # at launch
```

```
/model opus        # switch during a session
/model             # no argument = open the model selector
```

Set a default in `%APPDATA%\devin\config.json`:

```json
{
  "agent": { "model": "swe-1-6-fast" }
}
```

**Adaptive** is Devin's intelligent model router — it automatically picks the best model per task. Recommended for most users.

| Task | Model |
|---|---|
| Complex refactoring, architecture, deep reasoning | `opus` or `gpt` |
| Quick edits, bug fixes, questions (fast + cheap) | `swe` |

> Devin's docs note that model preference varies wildly person-to-person. They recommend trying at least `swe`, `gpt`, and `opus` to find what fits your style.

### Thinking Levels

Some models support configurable **reasoning levels** — how much compute the model spends "thinking" before responding. This is hidden internal reasoning, like scratch work on paper before writing the final answer.

```
LOW THINKING
  You ask -> model answers immediately

HIGH THINKING
  You ask -> model reasons internally:
               "if I do X then Y breaks... actually the root
                cause is Z... let me verify..."
          -> then answers
```

**Cycle the level with `Alt+T`** (macOS: `Opt+T`) during a session.

| Level | Analogy |
|---|---|
| Low | Answering off the top of your head |
| Medium | Thinking for a few seconds first |
| High | Working it out on paper before answering |

#### Reading the model name

Names like `Claude Opus 5 Low` / `Medium` / `High` are **one model plus a reasoning-effort suffix** — not three different models, and not three different context window sizes.

```
Claude Opus 5   Medium
+-----------+   +----+
   model         thinking level
```

Same weights, same context window, same capabilities. The only difference is the thinking budget.

**Tradeoff:**

| | More thinking |
|---|---|
| Accuracy on hard problems | Better |
| Speed | Slower |
| Token / ACU cost | Higher |
| Accuracy on easy problems | **No real gain** |

**When to use what:**

| Task | Level |
|---|---|
| "What does this file do?" | Low / Medium |
| "Fix this typo" | Low |
| "Why is this test failing?" | Medium / High |
| "Refactor this module across 8 files" | High |
| "Design the architecture for X" | High |

**Practical habit:** default to Medium. Bump to High only when the model gets something wrong that needs careful multi-step reasoning. Drop to Low for simple lookups and edits.

### Q&A

**Q: If the context window reaches 200k, does the size increase?**
No. The context window is a **fixed** limit set by the model. When approaching it, Devin *compacts* (summarizes) older context to free space — which means losing detail.

**Q: Is the thinking level (Low/Medium/High) related to the context window?**
No — they're separate dials.

| | Thinking level | Context window |
|---|---|---|
| Controls | How many tokens the model spends reasoning *before* answering | How much input + output the model can hold at once |
| Changes with the Low/Medium/High suffix | Yes | No — same model, same window |
| Cost driver | Higher level = more output tokens billed | Bigger prompt = more input tokens billed |
| You control it by | `Alt+T` | What you feed it (`/clear`, file scope) |

The one place they overlap: thinking tokens are written **into** the context, so a High-effort session eats the window faster and hits compaction sooner. But the window's *size* belongs to the model, not the level.

**Q: What does `/clear` do?**
Resets the conversation context in the current session. Everything from before is removed, including files Devin had read. Use it as a task boundary to save tokens.

**Q: Do I need to install RAG separately for Devin?**
No. Devin already does retrieval natively via `read`/`grep`/`glob` and MCP servers. External RAG (vector DB) is only needed for very large knowledge bases that don't fit in the context window.

---

## 2. Choosing the Right Mechanism

There are four ways to influence Devin's behavior. Pick based on **when it should load** and **how strictly it must apply**.

| Mechanism | Loads when | Token cost | Enforcement | Best for |
|---|---|---|---|---|
| **Root `AGENTS.md`** | Always | HIGH | Advisory | Tech stack, architecture, build commands — keep it SMALL |
| **Subdir `AGENTS.md`** | Working in that directory | MEDIUM | Advisory | Module-specific conventions |
| **`.devin/rules/*.md`** | Glob match or model decision | LOW | Advisory | File-type constraints ("all `.sh` must use LF") |
| **Skill** | Invoked with `/name` or model-picked | LOWEST | Manual/opt-in | Multi-step **tasks** (scaffold, review, deploy) |
| **Hook** | On a lifecycle event | Near zero | **ENFORCED** | Hard policy, guaranteed side effects |

### Rules of thumb

```
"Never do X" / "Always do Y" for certain files  ->  glob rule
"Perform these steps" / "Generate this"         ->  skill
Universal project facts (stack, build cmds)     ->  root AGENTS.md
"NEVER allow Y, no exceptions"                  ->  hook
"Always run Z after editing files"              ->  hook
```

### Devin's official recommendation

> To improve coding ability, speed of completion, and lower cost, we highly recommend using Skills instead whenever possible. Rules and AGENTS should be kept as small as possible.

The recommended pattern is a **small rule that references a skill**:

```
When creating a new feature package, use the /new-feature skill.
```

The rule stays tiny; the detail lives in the skill.

### Key distinction: advisory vs enforced

| | Analogy |
|---|---|
| Rule / AGENTS.md | A sign saying "Please don't run" |
| Hook | A locked door that physically stops you |

Rules *ask* the AI to behave. Hooks *control* what happens — the AI has no say.

---

## 3. Configuration

### Overview

Three config levels. All three support these same sections:

| Section | Purpose |
|---|---|
| `permissions` | allow, deny, and ask rules |
| `mcpServers` | MCP server definitions |
| `read_config_from` | import settings from Cursor, Windsurf, Claude |
| `hooks` | lifecycle hooks |

### Precedence (highest wins)

| # | Source | Shared? |
|---|---|---|
| 1 | Organization / Team settings | Yes (enterprise, cannot be overridden) |
| 2 | Session grants (interactive approvals) | No (in-memory) |
| 3 | `.devin/config.local.json` | No (gitignored) |
| 4 | `.devin/config.json` | Yes (committed) |
| 5 | `%APPDATA%\devin\config.json` | No (personal) |

> Permissions are **merged** across levels. MCP servers are merged **by name** — higher priority wins for the same server name.

### 3.1 User config (global)

**Path:** `%APPDATA%\devin\config.json`
**Expands to:** `C:\Users\<you>\AppData\Roaming\devin\config.json`

- Applies across **all** projects
- Personal defaults, not committed to git
- The **only** place you can set: `agent` (model), `theme_mode`, `unicode_mode`, `show_path`, `sandbox`, and other display/behavior options

```json
{
  "agent": { "model": "claude-sonnet-4.5" },
  "permissions": {
    "allow": ["Read(**)", "Exec(git)"]
  }
}
```

> **Watch out:** `C:\Users\<you>\.devin\` is **NOT** the config directory. That's Devin Desktop IDE internals (extensions, IDE settings). Don't edit it.

### 3.2 Project config (team-shared)

**Path:** `<project-root>\.devin\config.json`
**Example:** `C:\Users\<you>\Projects\my-project\.devin\config.json`

- Shared team configuration, **committed** to version control
- Use for project-specific MCP servers, permission policies, imports
- **Never put secrets here**

```json
{
  "permissions": {
    "allow": ["Exec(npm run)", "Read(src/**)"],
    "deny":  ["Exec(sudo)"]
  },
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"]
    }
  }
}
```

### 3.3 Local project config (personal)

**Path:** `<project-root>\.devin\config.local.json`
**Example:** `C:\Users\<you>\Projects\my-project\.devin\config.local.json`

- Personal overrides for **this** project
- Automatically gitignored
- Use for secrets, API keys, personal preference overrides

```json
{
  "mcpServers": {
    "github": {
      "env": { "GITHUB_TOKEN": "ghp_your_token" }
    }
  }
}
```

### 3.4 Handling secrets in MCP config

**Problem:** you want to share an MCP server config with the team, but it needs an API key / password / private key.

#### Option 1 — Split config (recommended)

Devin merges the two files by server name.

```json
// .devin/config.json  (committed, no secrets)
{
  "mcpServers": {
    "oracle-db": {
      "command": "npx",
      "args": ["-y", "@company/db-mcp-server"]
    }
  }
}
```

```json
// .devin/config.local.json  (gitignored, secrets only)
{
  "mcpServers": {
    "oracle-db": {
      "env": { "DB_PASSWORD": "my-actual-password" }
    }
  }
}
```

#### Option 2 — Environment variable reference

Safe to commit. Each person sets the var on their own machine.

```json
{
  "mcpServers": {
    "oracle-db": {
      "command": "npx",
      "args": ["-y", "@company/db-mcp-server"],
      "env": { "DB_PASSWORD": "${env:DB_PASSWORD}" }
    }
  }
}
```

Set it on Windows (permanent, user-level):

```powershell
[Environment]::SetEnvironmentVariable("DB_PASSWORD", "my-secret", "User")
```

Temporary (current PowerShell session only):

```powershell
$env:DB_PASSWORD = "my-secret"
$env:DB_PASSWORD          # verify
```

Restart the terminal **and** Devin for permanent vars to take effect.

#### Option 3 — File reference

Best for private keys, certs, long secrets.

```json
{
  "mcpServers": {
    "oracle-db": {
      "command": "npx",
      "args": ["-y", "@company/db-mcp-server"],
      "env": {
        "PRIVATE_KEY": "${file:C:/Users/<you>/keys/db-key.pem}"
      }
    }
  }
}
```

#### Which to use

| Scenario | Option |
|---|---|
| Team project, each person has own creds | 1 (config.local.json) |
| Team project + CI/CD needs to run it | 2 (env vars) |
| Private keys, certs, long secrets | 3 (file refs) |

Verify your local config is gitignored:

```bash
git check-ignore .devin/config.local.json
```

If it prints the path, you're safe.

---

## 4. AGENTS.md

A markdown file that tells Devin (and other AI tools) how to behave. Like `.editorconfig` but for AI. Loaded **automatically** — no config needed.

### 4.1 Where to place it

| Scope | Path | Loading |
|---|---|---|
| **Global** (all projects) | `%APPDATA%\devin\AGENTS.md` | Every session, any project |
| **Project root** | `<project-root>\AGENTS.md` | Session start in that project |
| **Subdirectory** | `<project-root>\src\main\java\AGENTS.md` | **Lazily** — only when Devin accesses files there |
| **Personal** | `<project-root>\AGENTS.local.md` | Same as AGENTS.md, but gitignore it manually |

Use global for personal preferences and universal habits. Use project root for tech stack, architecture, build commands. Use subdirectories for module-specific conventions — this **saves tokens** since it isn't loaded unless relevant.

### 4.2 Compatible file names

Devin reads all of these identically:

| File | Notes |
|---|---|
| `AGENTS.md` | Recommended |
| `AGENTS.local.md` | Personal rules (gitignore it) |
| `AGENT.md` | Singular alternative |
| `CLAUDE.md` | Claude Code compatibility |
| `.windsurfrules` | Legacy Windsurf compatibility |
| `.cursorrules` | Cursor compatibility |

### 4.3 Token-saving strategy

Don't put everything in one big root `AGENTS.md` — it loads on **every** message. Split it:

```
/AGENTS.md                  Always loaded - architecture, build, key rules
/src/main/java/AGENTS.md    Loaded only when working on Java source
/src/test/java/AGENTS.md    Loaded only when working on tests
```

> A **glob-triggered rule** (section 5) is often even better than a subdirectory `AGENTS.md` — same automatic enforcement, but you control the trigger precisely.

### 4.4 Example: Spring Boot project, 3-file split

#### File 1 of 3 — `/AGENTS.md`

```markdown
# Project Rules

## Tech Stack
- Java 17 (records, pattern matching, text blocks)
- Spring Boot 3.x (Web, Data JPA, Security)
- Maven (pom.xml)
- Oracle SQL
- Testing: JUnit 5, Mockito

## Architecture
Package-by-Feature. Never mix unrelated domains into generic global packages.

    src/main/java/com/example/app/
    +-- config/                   # Global config (Security, OpenAPI, Jackson)
    +-- exception/                # Global exception handling
    +-- [feature-name]/           # e.g. 'order', 'customer', 'inventory'
        +-- controller/           # REST endpoints + DTOs
        +-- service/              # Business logic
        +-- repository/           # Spring Data JPA repositories
        +-- model/                # JPA entities
        +-- exception/            # Feature-specific exceptions

## Build Commands
- Build:        mvn clean compile
- Test:         mvn clean test
- Run:          mvn spring-boot:run
- Dependencies: mvn dependency:tree

## Prohibited Patterns
1. No Lombok @Data on entities -- destroys JPA lazy-loading hashes.
   Use @Getter / @Setter selectively.
2. No raw types -- always use explicit generics (e.g. List<OrderResponse>).
3. No catch-all exceptions -- never use catch (Exception e) without logging
   the full trace.
4. No field injection -- never use @Autowired on fields.
5. No auto-mapping tools (e.g. ModelMapper) unless explicitly instructed.
```

#### File 2 of 3 — `/src/main/java/AGENTS.md`

```markdown
# Java Coding Conventions

## Dependency Injection
- ALWAYS use constructor-based injection.
- Use final fields + @RequiredArgsConstructor or explicit constructors.

## REST Controllers
- Return ResponseEntity<T> from all endpoints.
- Use Java record types for all request/response DTOs.
- Place DTOs inside the controller/ package of each feature.
- Validate DTOs with jakarta.validation.constraints
  (@NotNull, @Size, @Email, etc.).

## Exception Handling
- Business failures throw custom unchecked exceptions extending
  RuntimeException.
- Map exceptions globally with a @RestControllerAdvice class.
- Error response format:

      {
        "timestamp": "...",
        "status": 400,
        "error_code": "CUSTOMER_NOT_FOUND",
        "message": "..."
      }

## Data Mapping
- Write manual static mapping methods or dedicated mapping classes.
- No implicit auto-mapping tools.

## Persistence
- Repositories extend ListCrudRepository or JpaRepository.
- Define explicit constraints on entities (nullable = false, unique = true).
- Use FetchType.LAZY for all relational associations
  (@OneToMany, @ManyToMany).
```

#### File 3 of 3 — `/src/test/java/AGENTS.md`

```markdown
# Testing Conventions

## General Rules
- Every new service or controller must have a matching test suite.
- Test files must end with Test.java.

## Test Structure
Use given/when/then BDD structure:

    @Test
    void shouldReturnCustomerWhenIdExists() {
        // given
        var customer = new Customer("John", "john@example.com");
        when(customerRepository.findById(1L))
            .thenReturn(Optional.of(customer));

        // when
        var result = customerService.findById(1L);

        // then
        assertThat(result.name()).isEqualTo("John");
    }

## Controller Tests
- Use @WebMvcTest with Mockito for isolated controller testing.

## Integration Tests
- Use Testcontainers with Oracle for database integration tests.
- Alternatively use a dedicated Oracle test schema.

## Commands
- Run all tests:         mvn clean test
- Run single test class:  mvn test -Dtest=CustomerServiceTest
```

### 4.5 Tips

- Keep it **concise** — agents have limited context windows
- Focus on things the agent **cannot infer** from code alone
- **Don't** add a persona line ("You are an expert engineer...") — Devin already has its own system prompt; it gets ignored or conflicts
- Update it when the agent keeps making the same mistake
- Use subdirectory `AGENTS.md` to save tokens

### 4.6 Q&A

**Q: Do I need to create the AGENTS.md file myself?**
Yes. Devin reads it automatically if present, but doesn't generate it.

**Q: What if I have both AGENTS.md and CLAUDE.md?**
Both are loaded and both apply. They're treated identically.

**Q: Does the global AGENTS.md conflict with project AGENTS.md?**
No. Both load and both apply at the same time.

---

## 5. Triggered Rules

`.devin/rules/*.md` with `trigger` frontmatter — loaded **only when relevant**, unlike root `AGENTS.md` which always loads.

### 5.1 Location

**Path:** `<project-root>\.devin\rules\<name>.md`
**Example:** `C:\Users\<you>\Projects\my-project\.devin\rules\line-endings.md`

Devin also reads rules from other tools' locations:

```
.cursor/rules/*.md    and  .cursor/rules/*.mdc
.windsurf/rules/*.md  and  .windsurf/global_rules.md
.claude/              directory
```

### 5.2 Activation types

Set via `trigger` in the YAML frontmatter:

| Trigger | Behavior | Cost |
|---|---|---|
| `always_on` | Active in every session, no user action needed | Same as AGENTS.md — use sparingly |
| `glob` | Active only when the agent touches matching files | **Best for file-type constraints** |
| `model_decision` | Agent reads the `description` and decides when to apply | Low |
| `manual` | Only active when explicitly triggered by you | Lowest |

Prefer the **narrowest** trigger: `glob` > `model_decision` > `always_on`.

### 5.3 Example: glob-triggered rule

`.devin/rules/line-endings.md`

```markdown
---
trigger: glob
globs: **/*.sh, **/*.sh.j2
---
# Line Endings Rule

## Shell Scripts (.sh, .sh.j2) Must Use LF

All `.sh` and `.sh.j2` files in this repository **must** use Unix-style
LF (`\n`) line endings, never Windows-style CRLF (`\r\n`).

### Why
These scripts are deployed into Linux containers (K8s Jobs, Logstash
pods). CRLF causes `\r` to appear in commands, breaking:
- Shebang lines (`#!/bin/sh\r` -> interpreter not found)
- Variable assignments (trailing `\r` in values)
- Every command in the script

### What to do
- After editing any `.sh` or `.sh.j2` file, verify it has LF endings
- If the file has CRLF, convert it:
  python -c "p='<path>'; d=open(p,'rb').read().replace(b'\r\n',b'\n'); open(p,'wb').write(d)"
- The `edit` tool on Windows may introduce CRLF. Always check after editing.

### Files affected
- `ansible/roles/<role>/templates/*.sh.j2`
- Any `.sh` scripts in the repo
```

**Why this is a good rule:**

- Narrow trigger (only `.sh` files) → costs nothing when working on SQL/Java
- Explains **why**, not just what → agent understands the reasoning
- Gives the exact fix command → no guessing
- Lists affected files → agent knows where to look

### 5.4 More rule patterns

`.devin/rules/sql-deployment.md`

```markdown
---
trigger: glob
globs: db/migrations/**/*.sql
---
# SQL Deployment Script Rules

- Scripts run in ALPHABETICAL order - prefix with a number (e.g. 0210_)
- Always check if object exists before CREATE:
  SELECT COUNT(*) INTO v_count FROM user_tables WHERE table_name = 'X';
- Use EXECUTE IMMEDIATE for DDL inside PL/SQL blocks
- Never modify files under archive/ or baseline/
```

`.devin/rules/no-secrets.md`

```markdown
---
trigger: always_on
---
# Never Commit Secrets

- No passwords, tokens, or API keys in any committed file
- Secrets live in the CI credential store or a secrets manager
- Never log or echo passwords in scripts
```

`.devin/rules/oracle-sql-style.md`

```markdown
---
trigger: glob
globs: **/*.sql, **/*.pks, **/*.pkb
---
# Oracle SQL Conventions

- Oracle syntax ONLY - never PostgreSQL/MySQL syntax
- Schemas prefixed with APP_ or REPORTING
- Uppercase keywords, lowercase identifiers
```

### 5.5 Controlling imports

Enable/disable reading rules from other tools' formats, in `.devin/config.json` or `%APPDATA%\devin\config.json`:

```json
{
  "read_config_from": {
    "agents_standard": true,
    "cursor": true,
    "windsurf": true,
    "claude": true
  }
}
```

`agents_standard` covers `AGENTS.md`, `AGENTS.local.md`, `AGENT.md`, `.windsurfrules`. Set to `false` to disable importing them.

### 5.6 Best practices

- **Keep rules concise** — long verbose rules dilute the agent's attention
- **Be specific** — "Use pnpm" beats "use the right package manager"
- **Include examples** — show the pattern you want, don't just describe it
- **Explain why** — the agent follows rules better when it understands the reasoning
- **Use the narrowest trigger** — fewer tokens = cheaper
- **Version control them** — keep in repo so the whole team benefits
- **Reference skills from rules** — keeps the rule tiny while pointing to detail

### 5.7 Q&A

**Q: Are rules from `.devin/rules/` the same as AGENTS.md?**
No. AGENTS.md is always-on. `.devin/rules/*.md` can have triggers, so they load conditionally — much cheaper.

**Q: Should I move my Java coding conventions from AGENTS.md to a rule?**
Yes, a glob rule is better:

```yaml
trigger: glob
globs: src/main/java/**/*.java
```

Same automatic enforcement, but only loads when touching Java files.

**Q: Do global rules conflict with project rules?**
No. Both load and both apply simultaneously.

---

## 6. Skills

Reusable **task** templates, invoked with `/skill-name`.

```
Rules   = passive constraints, auto-loaded      ("how to write code")
Skills  = active procedures, invoked on demand  ("do this task")
```

### 6.1 Location

| Scope | Path |
|---|---|
| **Project** (committed to git) | `<project-root>\.devin\skills\<skill-name>\SKILL.md` |
| **Global** (all projects, not committed) | `%APPDATA%\devin\skills\<skill-name>\SKILL.md` |

The **directory name** is the skill identifier — folder `deploy-check` → invoke with `/deploy-check`. You must create the directories yourself.

### 6.2 SKILL.md format

YAML frontmatter (config) + prompt body (instructions).

```markdown
---
name: review
description: Review staged changes for issues
argument-hint: "[file]"
model: sonnet
subagent: true
allowed-tools:
  - read
  - grep
  - glob
  - exec
permissions:
  allow:
    - Exec(git diff)
  ask:
    - Write(**)
triggers:
  - user
  - model
---

Review the staged Git changes for:
1. Bugs and logic errors
2. Security issues (hardcoded secrets, SQL injection)
3. Missing error handling

!`git diff --staged`
```

### 6.3 Frontmatter fields

| Field | Default | Description |
|---|---|---|
| `name` | directory name | Display name |
| `description` | none | Shown in slash completions |
| `argument-hint` | none | Hint after cmd, e.g. `[filename]` |
| `model` | current model | Override model (`opus`/`sonnet`/`swe`/`codex`) |
| `subagent` | `false` | Run as subagent instead of inline |
| `agent` | none | Run as a specific custom subagent profile |
| `allowed-tools` | all tools | Restrict tools (`read`/`edit`/`grep`/`glob`/`exec`) |
| `permissions` | inherit | `allow` / `deny` / `ask` overrides |
| `triggers` | `[user, model]` | `user` = you invoke it; `model` = agent can pick it itself |

### 6.4 Dynamic content in the prompt body

| Syntax | What it does |
|---|---|
| `$ARGUMENTS` | All user input after the slash command |
| `$1`, `$2`, `$3` | Positional arguments |
| `@file.md` | Include a file's content into the prompt |
| ``!`command` `` | Include the output of a shell command |

### 6.5 Permissions

| Key | Effect |
|---|---|
| `allow` | Auto-approved during skill execution |
| `deny` | Blocked during skill execution |
| `ask` | Always prompts you |

Skill permissions are **additive** to session permissions. A skill **cannot** grant something denied at project/org level.

### 6.6 Running as a subagent (experimental)

By default a skill runs **inline** in the current conversation. Run it as a subagent (own context window) instead:

| Field | Effect |
|---|---|
| `subagent: true` | Uses the default `subagent_general` profile |
| `agent: reviewer` | Uses your custom subagent profile |

- If both are set, `agent` wins
- The skill's `model` overrides the subagent profile's model
- Subagent skills never spawn nested subagents — they run inline instead

### 6.7 Orchestration pattern

Define focused subagent skills, then a regular skill that calls them.

```
/research-changes   (subagent: true)  \
                                       >  called by  ->  /health-check
/validate-tests     (subagent: true)  /
```

Orchestrator body:

```
1. Use the /research-changes skill to understand recent changes
2. Use the /validate-tests skill to verify the test suite
3. Synthesize both into a summary with risks and action items
```

Always **one level deep** — the orchestrator spawns subagents, and those run everything else inline.

### 6.8 Example: deploy check

`.devin/skills/deploy-check/SKILL.md`

```markdown
---
name: deploy-check
description: Pre-deployment validation for SQL migrations
allowed-tools:
  - read
  - grep
  - glob
  - exec
permissions:
  allow:
    - Exec(git)
---

Run pre-deployment checks on the migration scripts:

1. Verify all new .sql scripts are numbered correctly (e.g. 0210_)
2. Check no scripts reference blacklisted dirs (archive/, baseline/)
3. Ensure no passwords or tokens are hardcoded in any SQL file
4. Validate every CREATE statement has an existence check first
5. Confirm all .sh / .sh.j2 files use LF line endings (not CRLF)

Changed SQL files:
!`git diff master...HEAD --name-only -- "*.sql"`

Report each check as PASS or FAIL. Stop and explain if anything fails.
```

### 6.9 Tips

- One skill = one task. Multiple small skills beat one mega-skill
- **Always** set `allowed-tools` — safer, cheaper, more predictable
- Use a lighter model (`swe` / `sonnet`) for simple tasks to save ACU
- Use `@file.md` to pull in reference docs only when the skill runs
- Use `subagent: true` for long or exploratory tasks (keeps main chat clean)
- Test with `/skill-name` and iterate on the prompt

### 6.10 Q&A

**Q: Do I need to create the skill directories myself?**
Yes. Devin discovers them if present, but doesn't generate them.

**Q: How do I invoke a skill?**
Type `/skill-name`. Or if `triggers` includes `model`, the agent may pick it automatically.

**Q: Should I put coding conventions in a skill?**
No. Those are **constraints** that must always apply — use a glob rule. You'd forget to invoke a skill, and Devin would violate them.

**Q: Can a skill grant itself permissions it doesn't have?**
No. Additive only — cannot override project/org denials.

---

## 7. Hooks

Actual **code** that runs automatically at specific points in Devin's lifecycle. Can block, modify, or log what the agent does. The AI has no say in a hook's decision.

**What hooks can do:**

| Capability | Example |
|---|---|
| Enforce policies | Block dangerous commands, restrict file access |
| Add context | Inject instructions when certain tools are called |
| Run side effects | Execute scripts, notifications, audit logging |
| Modify permissions | Dynamically grant/restrict based on situation |

### 7.1 What "tool" means

**Tool** = one specific action the agent performs. **Not** the agent itself.

| Tool | Action |
|---|---|
| `read` | Read a file |
| `edit` | Modify a file |
| `write` | Create / overwrite a file |
| `exec` | Run a shell command |
| `grep` | Search file contents |
| `glob` | Find files by name pattern |
| `mcp__<server>__<tool>` | An MCP tool, e.g. `mcp__github__list_issues` |

**Flow:**

```
You: "delete the old logs"
  -> Devin decides: I need to run `rm -rf logs/`
  -> Devin calls the `exec` tool        <-- PreToolUse FIRES HERE
  -> Your hook script inspects, allows or blocks
  -> Command actually runs
  ->                                    <-- PostToolUse FIRES HERE
```

### 7.2 The 7 events

| Event | When it fires |
|---|---|
| `SessionStart` | Session begins |
| `UserPromptSubmit` | You hit Enter on a message |
| `PreToolUse` | **Before** a tool executes — most useful |
| `PermissionRequest` | When a permission decision is needed |
| `PostToolUse` | **After** a tool finishes — 2nd most useful |
| `Stop` | The agent wants to stop / finish |
| `SessionEnd` | Session ends |

### 7.3 Location

**Recommended** — standalone file, where the hooks object **is** the whole file (no wrapper key):

```
<project-root>\.devin\hooks.v1.json
```

**Alternative** — nested under a `"hooks"` key in a settings file:

| Path | Scope |
|---|---|
| `.devin\config.json` | Team-shared |
| `.devin\config.local.json` | Personal, gitignored |
| `%APPDATA%\devin\config.json` | Global / user-level |
| `.claude\settings.json` | Claude Code format (auto-read) |
| `~\.claude\settings.json` | Claude Code format (auto-read) |

Project-level hook files are discovered in the working directory **and** its ancestor directories up to the repo root (same as skills and rules). Claude hooks are loaded when `read_config_from.claude` is `true` (the default).

### 7.4 Format

`.devin/hooks.v1.json`

```json
{
  "PreToolUse": [
    {
      "matcher": "exec",
      "hooks": [
        {
          "type": "command",
          "command": "./scripts/validate.sh",
          "timeout": 10
        }
      ]
    }
  ]
}
```

| Field | Description |
|---|---|
| `matcher` | Regex matched against `tool_name`. Empty string or omitted = matches ALL tools |
| `type` | `"command"` = run a shell command; `"prompt"` = evaluate an LLM prompt |
| `command` | Shell command to run (for `type: command`) |
| `prompt` | LLM prompt to evaluate (for `type: prompt`) |
| `timeout` | Timeout in seconds (optional) |

**Matcher examples:**

| Pattern | Matches |
|---|---|
| `"exec"` | Only shell commands |
| `"edit"` | Only file edits |
| `"read\|grep"` | Regex — multiple tools |
| `""` | Everything |
| `"mcp__github__.*"` | All GitHub MCP tools |

### 7.5 Input (what your script receives on STDIN)

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "exec",
  "tool_input": {
    "command": "rm -rf /"
  },
  "session_id": "3f8d1c2a-...",
  "prompt_id": "b71e9d40-..."
}
```

| Field | Description |
|---|---|
| `session_id` | Stable id for the whole agent session |
| `prompt_id` | Per-turn id, rotated on every user prompt. All hooks in the same turn share one. Absent for events before the first prompt (e.g. `SessionStart`) |

The `DEVIN_PROJECT_DIR` environment variable is automatically set to the project root.

### 7.6 Output (what your script returns on STDOUT)

**Block or approve:**

```json
{
  "decision": "block",
  "reason": "Destructive command blocked by policy"
}
```

**Inject context into the agent:**

```json
{
  "hookSpecificOutput": {
    "hookEventName": "UserPromptSubmit",
    "additionalContext": "Deploys require an approved change ticket."
  }
}
```

**Silently rewrite the tool input** (`PreToolUse` only). Fields in `updatedInput` are **merged** into the tool's arguments, so you can update just a subset:

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "updatedInput": { "command": "rtk git status" }
  }
}
```

| Output field | Description |
|---|---|
| `decision` | `"approve"` or `"block"` |
| `reason` | Explanation shown to the agent |
| `hookSpecificOutput.hookEventName` | Which event this applies to |
| `hookSpecificOutput.additionalContext` | Text injected into context (`UserPromptSubmit`, `SessionStart`, `PostToolUse`) |
| `hookSpecificOutput.updatedInput` | Merged into tool args (`PreToolUse`) |

### 7.7 Exit codes (simpler alternative to JSON output)

| Code | Meaning |
|---|---|
| `0` | Success — hook continues normally |
| `2` | **Block** — action is denied |
| other | Error — logged but does **not** block |

### 7.8 Example: auto-fix CRLF after editing .sh files

**Why this one matters:** the line-endings *rule* only **asks** the agent to check. This *hook* actually does it, every time, no exceptions. The `edit` tool on Windows introduces CRLF, which breaks K8s deployments.

`.devin/hooks.v1.json`

```json
{
  "PostToolUse": [
    {
      "matcher": "edit|write",
      "hooks": [
        {
          "type": "command",
          "command": "python .devin/hooks/fix-line-endings.py"
        }
      ]
    }
  ]
}
```

`.devin/hooks/fix-line-endings.py`

```python
import sys, json, os

event = json.load(sys.stdin)
path = event.get("tool_input", {}).get("file_path", "")

if path.endswith((".sh", ".sh.j2")) and os.path.exists(path):
    with open(path, "rb") as f:
        data = f.read()
    if b"\r\n" in data:
        with open(path, "wb") as f:
            f.write(data.replace(b"\r\n", b"\n"))
        print(json.dumps({
            "hookSpecificOutput": {
                "hookEventName": "PostToolUse",
                "additionalContext":
                    f"Auto-converted {path} from CRLF to LF."
            }
        }))
```

### 7.9 Verify hooks are loaded

```
/hooks
```

Shows all currently loaded hooks and which file each came from.

### 7.10 Honest tradeoff

Hooks are powerful but add complexity — you write and maintain scripts. Most people don't need them. Use them only when:

- A rule keeps getting ignored **and** it matters (security, data loss)
- You need a guaranteed side effect (auto-format, audit log)
- You need hard policy enforcement for a team

### 7.11 Q&A

**Q: Does "tool" in PreToolUse mean Devin itself?**
No. Tool = one specific action (`exec`, `edit`, `read`, `grep`, MCP call). Devin is the agent that **calls** the tools.

**Q: Can a hook stop the agent completely?**
It can block individual tool calls (exit `2` or `decision: block`). The agent then sees the block reason and adapts.

**Q: Do hooks cost tokens?**
The hook script itself doesn't (it's plain code, not the LLM). But `additionalContext` that you inject **does** add tokens.

**Q: Where do I put hooks so my team gets them too?**
`.devin/hooks.v1.json` — commit it to git. Keep personal-only hooks in `.devin/config.local.json`.

---

## 8. Cost: Tokens & ACU

### 8.1 Understanding the units

**Token** — the basic unit of text that AI models process:

```
1 token           ~ 3-4 characters in English
"Hello world"     ~ 2 tokens
A line of code    ~ 10-20 tokens
```

Everything costs tokens: your prompts, the AI's responses, MCP tool definitions, file contents it reads, command outputs.

**ACU (Agent Compute Unit)** — Devin's billing unit. Bundles together:

- Token usage (input + output across all models)
- Tool calls (subagents, MCP, etc.)
- Compute time

| Concept | Analogy |
|---|---|
| Token | Liters of fuel |
| ACU | Your total fuel bill |

### 8.2 How to reduce usage

**1. Reduce MCP servers loaded**
All MCP tool definitions load into **every** session, even if unused.
→ Move project-specific servers (e.g. CI, message-broker tooling) from global into project-level `.devin/config.local.json`
→ Keep only universally needed ones (github, jira) in global config

**2. Use AGENTS.md effectively**
Clear rules = fewer wrong attempts = less back-and-forth. Tell Devin your build commands, conventions, and architecture upfront so it doesn't waste tokens exploring.

**3. Be specific in prompts**

```
GOOD: "Fix the null check in src/utils/parser.ts line 42"
BAD:  "there's a bug somewhere in the parser"
```

**4. Use Plan mode**
`/mode plan` before complex tasks — Devin explores and plans without making changes. Review the plan, then approve. Avoids wasted tokens from wrong implementations.

**5. Use subagents wisely**
`subagent_explore` (read-only) is cheaper than `subagent_general`. Custom subagents with restricted `allowed-tools` and a lighter model (sonnet instead of opus) cost less.

**6. Keep sessions focused**
Long sessions accumulate context = more tokens per message. Start a new session (or `/clear`) for unrelated tasks instead of continuing a bloated one.

**7. Use Skills for repetitive tasks**
A well-written skill with a lighter model (`model: sonnet`) avoids re-explaining the same task every time.

### 8.3 Q&A

**Q: Which costs more — a long prompt or a long session?**
A long session. Your prompt is sent once; the accumulated session context is re-sent with **every** message.

**Q: Is pasting error messages a good idea?**
Yes. It saves Devin from reproducing the error itself. Paste the full stack trace when available, but trim hundreds of lines of noise.

**Q: Do the MCP servers I never use still cost me?**
Yes. Their tool definitions sit in context for the entire session. 12 servers configured = 12 servers' worth of schemas on every message.

---

## 9. Writing Good Prompts

### 9.1 Be specific, not vague

| Bad | Good |
|---|---|
| "fix the bug" | "fix the NullPointerException in `UserService.java` line 85" |
| "add a feature" | "add a retry mechanism to the Kafka consumer in `KafkaListener.java`" |
| "check the database scripts" | "check if `0210_CREATE_TABLE.sql` has existence checks before CREATE" |

### 9.2 Give context upfront

Instead of letting Devin spend tokens exploring, tell it what you already know:

```
The config is in src/config/app.ts.
The API routes are in src/routes/.
Add a new GET endpoint /api/health that returns { status: "ok" }.
```

### 9.3 Break big tasks into steps

| Instead of | Try |
|---|---|
| "Refactor the whole authentication system" | "Let's refactor auth. Start by reading `src/auth/` and propose a plan before making changes." |

### 9.4 Use references

- Mention file paths, function names, class names
- **Paste error messages directly** — saves Devin reproducing the error
- Reference ticket numbers if `AGENTS.md` has that context

Example:

```
the build is failing with this error:

ERROR in src/services/UserService.ts:42:5
Property 'email' does not exist on type 'UserDTO'
```

Full stack traces are even better — they show the call chain. **Exception:** trim extremely long logs to just the relevant error.

### 9.5 Use modes and tools

| Tool | Purpose |
|---|---|
| `/mode plan` | Make Devin plan first, then execute |
| `AGENTS.md` | Put recurring instructions there instead of repeating them |
| Skills | Create `/slash-commands` for tasks you do often |
| `/clear` | Reset context at task boundaries |

### 9.6 One thing at a time

Instead of "Fix the login bug, add dark mode, update the README, and run tests" — do them one by one. Devin handles focused tasks much better than a laundry list.

### The golden rule

> The more context you give upfront, the fewer tokens Devin spends figuring things out.
