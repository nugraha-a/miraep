# Multi-Runtime Agentic Engineering Protocol (v2.1): Depth-First Ambition, Context Hygiene & Critical Rigor

> **Document Scope**: Master architecture reference and operational handbook unifying **Depth-First Ambition (Felix Rieseberg)**, **Agentic Craft (Boris Cherny `6eBSHbLKuN0`)**, and **Critical Epistemic Rigor & Anti-Sycophancy** across three active AI runtimes (**Antigravity**, **Claude Code**, **Codex**).
>
> **Ready-to-Copy Prompt Files**:
> - Full English (canonical installed version): [`PROTOCOL-v2.1-EN.md`](PROTOCOL-v2.1-EN.md)
> - Bahasa Indonesia: [`PROTOCOL-v2.1-ID.md`](PROTOCOL-v2.1-ID.md)

---

## 1. Three-Pillar Theoretical Foundation (v2.1)

| Pillar | Primary Source | Core Principles | Role in Engineering Workflow |
|---|---|---|---|
| **1. Depth-First Ambition** | Felix Rieseberg — [*How to be more ambitious: A tutorial for humans with models*](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) | **Altitude** (outcome above task), **Depth** (real expert instruments, rawest material, ambitious targets), **Range** (nouns → verbs, cross-disciplinary methods without roleplay), **Outside Judge** (independent external verifier) | Sets **depth and ambition** of the problem being solved (*deeper, not bigger*) |
| **2. Agentic Craft & Harness** | Boris Cherny — *Claude Code Practical Best Practices* (`6eBSHbLKuN0`) | **Explore & Git Archaeology First**, **Plan Before Code**, **Closed-Loop Iteration (2–3x)**, **Real Tools/CLI `--help`/MCP**, **Context Hygiene (`<15 KB` root + progressive disclosure)**, **Tiered Safety & Hooks**, **Headless Piping (`-p`)**, **Parallel Isolation** | Provides the **operational harness** so models consistently deliver deep, verified work without drift or context bloat |
| **3. Critical Epistemic Rigor & Anti-Sycophancy** | Senior-Reviewer Epistemic Standard | **Silent Pre-Agreement 4-Check**, **Weakness-First Critique**, **Zero Empty Validation Phrases**, **Confidence Calibration (`[High/Medium/Low confidence]`)**, **No Invented Sources**, **`"This needs verification."`** for unverified/time-sensitive claims | Eliminates sycophancy bias, source fabrication, and false certainty on analytical, strategic, factual, and decision tasks |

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

> **Runtime Scope Note**: Individual/consumer **Gemini CLI (`gemini`)** was sunsetted by Google on **June 18, 2026** in favor of **Antigravity CLI (`agy`)**. All legacy workspace `.gemini/` folders and `GEMINI.md` files were migrated/eliminated, leaving **3 native runtimes** with zero drift:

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
- **Scoped MCP Plugins**: Keep only daily core MCP servers in global `mcp_config.json` (`atlassian-mcp-server`, `codegraph`, `context7`, `pencil`, `whatsapp_business_tools`); isolate domain-heavy MCP suites into toggleable local plugins (`craft-office-mcp`, `craft-creative-mcp`) so subagents and skills are not evicted by context budget limits.

---

## 4. Universal Stack-Agnostic Scaffold Architecture (`universal-scaffold` v2)

Applied to `nugraha-a/universal-scaffold` (`d:\laragon\www\personal\universal-scaffold-me`) and synced across active YAB repositories (`yabcore`, `erp`, `rkat`, `procurement`):

- **Zero Forced Default Stack**: Removed all hardcoded `NestJS + Prisma + Next.js + TypeScript + npm` defaults; `scripts/` uses zero-dependency Node.js ≥ 20 while `apps/` supports any language/framework/package manager (PHP/Laravel, Python, Go, Rust, Flutter/Dart, Node/Bun/pnpm, Java/Spring, C#/.NET, etc.).
- **Evolvable Stack Lifecycle**:
  - `node scripts/init-project.mjs` — interactive & non-interactive stack/runtime onboarding.
  - `node scripts/stack-manager.mjs` — evolve/swap/add stacks mid-project (`stackHistory[]` + auto-ADR in `docs/04-decisions/` + `{app}/CONVENTIONS.md` + runtime re-sync).
  - `node scripts/sync-runtimes.mjs` — single canonical source generating portable `.agents/`, `.claude/`, `.codex/`, `AGENTS.md`, and `CLAUDE.md` (zero hardcoded absolute paths).
  - `node scripts/run-verifiers.mjs` & `node scripts/scaffold-doctor.mjs` — universal *Outside Judge* runners.
  - `scripts/hooks/safety-guard.mjs` — shared `PreToolUse` guard blocking destructive Git/shell commands (`git push --force`, `git reset --hard`, `rm -rf`), `.env*`/secret reads, and unauthorized external MCP write operations across Antigravity, Claude Code, and Codex.
  - `node --test scripts/__tests__/scaffold.e2e.test.mjs` — automated E2E verification suite covering non-JS init, mid-project stack evolution, v2.1 markers, and live hook payload contracts across all 3 runtimes.

---

## 5. Files in This Directory

| File | Purpose |
|---|---|
| [`README.md`](README.md) | Master architectural blueprint, runtime map, context hygiene rules, and scaffold design |
| [`PROTOCOL-v2.1-EN.md`](PROTOCOL-v2.1-EN.md) | Canonical **v2.1 Full English** Primary AI Directive prompt (ready to paste) |
| [`PROTOCOL-v2.1-ID.md`](PROTOCOL-v2.1-ID.md) | **v2.1 Bahasa Indonesia** Primary AI Directive prompt (ready to paste) |

---

_Version: 2.1 · Last updated: 2026-12-08_
