# Multi-Runtime Agentic Engineering Protocol (MIRAEP v2.2): Depth-First Ambition, Context Hygiene & Critical Rigor

> **Document Scope**: Master architecture reference and operational handbook (**MIRAEP v2.2** — [`github.com/nugraha-a/miraep`](https://github.com/nugraha-a/miraep)) unifying **Depth-First Ambition ([Felix Rieseberg](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/))**, **Agentic Craft ([Boris Cherny `6eBSHbLKuN0`](https://www.youtube.com/watch?v=6eBSHbLKuN0))**, **Critical Epistemic Rigor & Anti-Sycophancy**, and **Structural Harness Discipline** across three active AI runtimes (**Antigravity**, **Claude Code**, **Codex**).
>
> **Ready-to-Copy Prompt Files**:
> - Full English (canonical installed version): [`PROTOCOL-v2.2-EN.md`](PROTOCOL-v2.2-EN.md)
> - Bahasa Indonesia: [`PROTOCOL-v2.2-ID.md`](PROTOCOL-v2.2-ID.md)

---

## 1. Four-Pillar Theoretical Foundation (v2.2)

| Pillar | Primary Source | Core Principles | Role in Engineering Workflow |
|---|---|---|---|
| **1. Depth-First Ambition** | Felix Rieseberg — [*How to be more ambitious: A tutorial for humans with models*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) | **Altitude** (outcome above task), **Depth** (real expert instruments, rawest material, ambitious targets), **Range** (nouns → verbs, cross-disciplinary methods without roleplay), **Outside Judge** (independent external verifier) | Sets **depth and ambition** of the problem being solved (*deeper, not bigger*) |
| **2. Agentic Craft & Harness** | Boris Cherny — [*Claude Code Practical Best Practices* (`6eBSHbLKuN0`)](https://www.youtube.com/watch?v=6eBSHbLKuN0) | **Explore & Git Archaeology First**, **Plan Before Code**, **Closed-Loop Iteration (2–3x)**, **Real Tools/CLI `--help`/MCP**, **Context Hygiene (`<15 KB` root + progressive disclosure)**, **Tiered Safety & Hooks**, **Headless Piping (`-p`)**, **Parallel Isolation** | Provides the **operational harness** so models consistently deliver deep, verified work without drift or context bloat |
| **3. Critical Epistemic Rigor & Anti-Sycophancy** | Senior-Reviewer Epistemic Standard | **Silent Pre-Agreement 4-Check**, **Weakness-First Critique**, **Zero Empty Validation Phrases**, **Confidence Calibration (`[High/Medium/Low confidence]`, `null` ≠ `0`)**, **No Invented Sources**, **`"This needs verification."`** | Eliminates sycophancy bias, source fabrication, and false certainty on analytical, strategic, factual, and decision tasks |
| **4. Structural Harness Discipline** | Production Agent Harness Architecture ([`amosblomqvist/learnharness`](https://github.com/amosblomqvist/learnharness)) | **Zero Unilateral Design Authority**, **Prompt-vs-Structural Enforcement Boundary**, **Verification Limitations Disclosure (real vs. mocked)** | Prevents silent design guessing, enforces hard invariants in code/hooks/lint rather than prose, and keeps test claims honest |

### Core Anchor Prompt (Depth-First Reframing — Verbatim)

```text
I want a deeper version of this task, not a bigger one. Before rewriting it: (1) say what a top professional in this field would do here that I’m not asking for; (2) name the rawest material they would start from instead of what has already been digested for me; (3) name the specific methods and tools they would use; (4) say what, other than you or me, would show the result is right. Then rewrite my prompt to ask for exactly that.
```

---

## 2. Operational Gate & Critique Standards

### Hybrid Smart Gate (Pre-Execution Protocol)
- **Substantive / Complex / Open-Ended Tasks** (architecture, root-cause debugging, UI/UX design, performance optimization, strategy, research, analytics, content production, large refactors, new features):
  1. **Explore read-only first** from the rawest available material (actual code, DB schemas, `git log`, error logs, configs).
  2. Run the **4-point Depth Analysis `(1)–(4)`** concisely, surfacing the most decision-critical weakness or risk upfront.
  3. Propose the **rewritten prompt (*deeper, not bigger*) + brief plan (*Plan Before Code*)** and confirm before modifying files.
- **Bypass Gate (Execute Immediately)**:
  Skip the rewrite pause when (a) the task is trivial/mechanical (typos, quick status checks, short Q&A, unambiguous 1–2 line edits), (b) the prompt is already at expert depth with raw sources and a clear external verifier, or (c) the user explicitly says *"execute directly"* / *"langsung eksekusi"* / *"skip depth check"*.

### Critical Rigor & Anti-Sycophancy (Analytical / Strategic / Factual / Decision Tasks)
1. **Silent Pre-Agreement Check**: Before agreeing with any idea, design, or claim, check: *What could be wrong? What is incomplete? What assumption might be weak? What would need verification?*
2. **Weakness-First & Tradeoffs**: Lead with the most decision-critical weakness. If an idea is weak, explain why; if strong, explain why it works **and** flag overlooked risks/tradeoffs.
3. **Zero Empty Validation Phrases**: Never use *"You're absolutely right"*, *"Great question"*, *"Brilliant idea"*, *"I love this"*, *"Exactly"*, *"Perfect"*, or *"Makes total sense"*.
4. **Confidence Calibration**: Label important or uncertain claims with **`[High confidence]`**, **`[Medium confidence]`**, or **`[Low confidence]`** plus a brief basis. Say directly when unsure.
5. **Strict Source Integrity**: Never invent paper titles, URLs, books, statistics, company facts, or quotes. Cite only sources seen in the conversation or verified via tools. Mark unverified or time-sensitive claims (prices, laws, product details, software updates, current events) with **`"This needs verification."`** (or verify live).

---

## 3. Multi-Runtime Architecture (3 Active Runtimes)

> **Runtime Scope Note**: Individual/consumer **Gemini CLI (`gemini`)** was transitioned by Google in favor of **Antigravity CLI (`agy`)** ([Google Developers Blog](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/), [GitHub Discussion #27274](https://github.com/google-gemini/gemini-cli/discussions/27274)). All legacy workspace `.gemini/` folders and `GEMINI.md` files were migrated/eliminated, leaving **3 native runtimes** with zero drift:

| Capability | Antigravity (Desktop / IDE / `agy`) | Claude Code (`claude`) | Codex |
|---|---|---|---|
| **Global Single-Source-of-Truth** | Plugin `ambitious-depth-protocol` (`rules/AGENTS.md`) — 1x only | `~/.claude/CLAUDE.md` | Shared `AGENTS.md` |
| **Root Context Budget** | `AGENTS.md` (`<15 KB`; hard cap **24,000 B** silently truncates!) | `CLAUDE.md` (`<15 KB`) + gitignored `CLAUDE.local.md` | `AGENTS.md` + `.codex/config.toml` |
| **Plan Before Code** | `/plan`, `/grill-me`, `agy --mode plan` | `Shift+Tab` (2x) / explicit plan prompt | Explicit *Plan Before Code* |
| **Lifecycle Hooks & Safety Guards** | `.agents/hooks.json` (`SessionStart`, `PreToolUse`, `Stop`) | `.claude/settings.json` (`allow`/`ask`/`deny` + hooks) | `.codex/hooks.json` (portable relative paths) |
| **Reusable Workflows** | `.agents/skills/*/SKILL.md` (*progressive disclosure*) | `.claude/commands/*.md` + `.claude/agents/*.md` | `.codex/agents/*.toml` |
| **Headless Unix Piping (`-p`)** | `agy -p "..." --output-format stream-json --json-schema ...` | `claude -p "..." --allowedTools ... --output-format stream-json` | Non-interactive CLI |
| **Parallel Isolation** | `invoke_subagent(..., Workspace="share")` / `/teamwork` | `git worktree` / `claude --worktree` / `isolation: worktree` | `git worktree` |

### Key Context Hygiene Rules
- **1x Global + Compact Local Pointers**: Never duplicate the full directive across `~/.gemini/GEMINI.md`, global plugins, and workspace files (eliminated 3x–5x duplication across workspaces).
- **Zero Silent Truncation**: Move bulky scaffold manuals to `docs/05-runbooks/scaffold-reference.md` (loaded on-demand) so every root `AGENTS.md` and `CLAUDE.md` stays `<15 KB`.
- **Scoped MCP Plugins**: Keep only daily core MCP servers in global `mcp_config.json` (e.g., `codegraph`, `context7`, issue tracker); isolate domain-heavy MCP suites (office/PDF or creative/media bundles) into toggleable local plugins (`disabled: true` by default) so subagents and skills are not evicted by context budget limits.

---

## 4. Universal Stack-Agnostic Scaffold Architecture (`universal-scaffold` v2.2)

Reference implementation: [**`github.com/nugraha-a/universal-scaffold`**](https://github.com/nugraha-a/universal-scaffold) *(companion repository — private)*:

- **Zero Forced Default Stack**: Removed all hardcoded framework/ORM defaults; `scripts/` uses zero-dependency Node.js ≥ 20 while `apps/` supports any language/framework/package manager (PHP/Laravel, Python, Go, Rust, Flutter/Dart, Node/Bun/pnpm, Java/Spring, C#/.NET, etc.).
- **Evolvable Stack Lifecycle & Hardened Guardrails**:
  - `node scripts/init-project.mjs` — interactive & non-interactive stack/runtime onboarding.
  - `node scripts/stack-manager.mjs` — evolve/swap/add stacks mid-project (`stackHistory[]` + auto-ADR in `docs/04-decisions/` + `{app}/CONVENTIONS.md` + runtime re-sync).
  - `node scripts/sync-runtimes.mjs` — single canonical source generating portable `.agents/`, `.claude/`, `.codex/`, `AGENTS.md`, and `CLAUDE.md` (zero hardcoded absolute paths).
  - `node scripts/check-ai-hygiene.mjs` — automated gate enforcing `<15 KB` root files, `<= 500` line `SKILL.md` budgets, zero deprecated `.gemini/` artifacts, zero personal path leaks, and `.gitignore` local overrides.
  - `node scripts/run-verifiers.mjs` & `node scripts/scaffold-doctor.mjs` — universal *Outside Judge* runners.
  - `scripts/hooks/safety-guard.mjs` — shared `PreToolUse` guard blocking destructive Git/shell commands, sensitive home/credential paths (with Windows ADS normalization), inline `process.env` dumps, and unauthorized external MCP write operations across Antigravity, Claude Code, and Codex.
  - `node --test scripts/__tests__/scaffold.e2e.test.mjs` — automated E2E verification suite covering non-JS init, mid-project stack evolution, v2.2 markers, and live hook payload contracts across all 3 runtimes.

---

## 5. Files in This Repository

| File | Purpose |
|---|---|
| [`README.md`](README.md) | Master architectural blueprint, runtime map, context hygiene rules, scaffold design, and verified references |
| [`PROTOCOL-v2.2-EN.md`](PROTOCOL-v2.2-EN.md) | Canonical **v2.2 Full English** Primary AI Directive prompt (ready to copy) |
| [`PROTOCOL-v2.2-ID.md`](PROTOCOL-v2.2-ID.md) | **v2.2 Bahasa Indonesia** Primary AI Directive prompt (ready to copy) |
| [`docs/FIRST-PRINCIPLES-PRIMER.md`](docs/FIRST-PRINCIPLES-PRIMER.md) | **Pre-MIRAEP Cognitive Primer** — human onboarding & pre-prompt checklist (outside AI system prompts) |

---

## 6. Primary Sources & Verified References

### Core Theoretical & Operational Pillars
1. **Felix Rieseberg** — [*How to be more ambitious: A tutorial for humans with models*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)
   Source of the Depth-First Reframing Anchor Prompt and the four cognitive levers (**Altitude**, **Depth**, **Range**, **Outside Judge**) plus ambitious target-setting.
2. **Boris Cherny** (Creator of Claude Code, Anthropic) — [*Claude Code Practical Best Practices* (YouTube `6eBSHbLKuN0`)](https://www.youtube.com/watch?v=6eBSHbLKuN0)
   Source of the agentic harness practices (**Explore & Git Archaeology First**, **Plan Before Code**, **Closed-Loop Iteration 2–3x**, **CLI `--help` & MCP Tool Injection**, **Keep Root Context Short / Context Hygiene**, **3-Tier Config & Permissions**, **Headless Unix Piping `-p`**, **Parallel Worktree Isolation**).
3. **Critical Epistemic Rigor & Anti-Sycophancy Standard**
   Integrated senior-reviewer discipline (**Silent Pre-Agreement 4-Check**, **Weakness-First Critique**, **Zero Empty Validation Phrases**, **Confidence Calibration** `[High/Medium/Low confidence]`, **Strict Source Verification** & `"This needs verification."`).

### Supporting Reading Referenced by Pillar #1 (Felix Rieseberg)
- **Edwin A. Locke & Gary P. Latham (2002)** — [*Building a Practically Useful Theory of Goal Setting and Task Motivation* (PDF)](https://med.stanford.edu/content/dam/sm/s-spire/documents/PD.locke-and-latham-retrospective_Paper.pdf) — empirical basis for specific, challenging targets.
- **Terence Tao (2026)** — [*Math 2.0*](https://terrytao.wordpress.com/2026/10/10/math-2-0/) — combining models with independent formal verifiers (*Outside Judge*).
- **Patrick Collison** — [*Fast*](https://patrickcollison.com/fast) — historical examples of high-ambition, high-velocity execution.

### Multi-Runtime Platform Specifications & Ecosystem Transition
- **Google Antigravity & Gemini CLI Transition**:
  - Google Developers Blog — [*An Important Update: Transitioning Gemini CLI to Antigravity CLI*](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)
  - Gemini CLI Repository — [Transition Discussion #27274](https://github.com/google-gemini/gemini-cli/discussions/27274)
- **Anthropic Claude Code**:
  - Official Documentation — [*Claude Code Hooks Reference*](https://code.claude.com/docs/en/hooks) *(deterministic hooks vs. advisory `CLAUDE.md`)*
- **OpenAI Codex & `AGENTS.md` Standard**:
  - OpenAI Developer Platform — [*Codex Documentation*](https://developers.openai.com/learn/codex)
  - Open Standard — [*AGENTS.md Specification*](https://agents.md/)
- **Model Context Protocol (MCP)**:
  - MCP Specification (2025-03-26) — [*Streamable HTTP Transports*](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#streamable-http)

### Production Agent Harness Case Studies
- **Amos Blomqvist — [`amosblomqvist/learnharness`](https://github.com/amosblomqvist/learnharness)** *(AGPL-3.0)*
  Production reference for ESLint architectural import-law boundaries, single `toLlmMessages` wire projection + pure view folds, write-ahead input events + state-compacted SSE, decoupled worker delivery ledgers + request-level FIFO concurrency gates, 3-stage `Extractor → Source-Blind Auditor → Deterministic Merger` knowledge graphs, and 6-layer offline deterministic testing.

### Companion Implementation Repositories
- **Protocol Master (this repo)**: [`https://github.com/nugraha-a/miraep`](https://github.com/nugraha-a/miraep)
- **Universal Stack-Agnostic Scaffold (v2.2)**: [`https://github.com/nugraha-a/universal-scaffold`](https://github.com/nugraha-a/universal-scaffold) *(companion repository — private)*

---

## 7. Changelog

- **v2.2 (`2026-12-09`)**: Added Pillar #4 (*Structural Harness Discipline*): *Zero Unilateral Design Authority*, *Prompt-vs-Structural Enforcement Boundary*, *Verification Limitations Disclosure (real vs. mocked)*, and *Null-vs-Zero Precision*; integrated [`amosblomqvist/learnharness`](https://github.com/amosblomqvist/learnharness) case study; paired with `universal-scaffold` v2.2 (`check-ai-hygiene.mjs` & hardened `safety-guard.mjs`).
- **v2.1 (`2026-12-08`)**: Integrated *Critical Epistemic Rigor & Anti-Sycophancy* (`[High/Medium/Low confidence]`, `"This needs verification."`), eliminated legacy `.gemini/` adapters, and scoped heavy MCP servers into toggleable plugins.
- **v2.0 (`2026-12-03`)**: Unified Felix Rieseberg (*Depth-First Ambition*) × Boris Cherny (`6eBSHbLKuN0` *Agentic Craft*) with `<15 KB` root context hygiene and 1x global single-source-of-truth.

---

_Version: 2.2 · Last updated: 2026-12-09_
