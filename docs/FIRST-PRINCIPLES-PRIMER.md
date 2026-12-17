# Pre-MIRAEP Cognitive Primer — First Principles Thinking Before Writing Prompts

> **Audience & Context Hygiene Notice**: This document is a **human-facing onboarding and pre-prompt thinking guide**, intentionally kept **outside** AI system prompts (`AGENTS.md`, `CLAUDE.md`, [`PROTOCOL-v2.2-EN.md`](../PROTOCOL-v2.2-EN.md), [`PROTOCOL-v2.2-ID.md`](../PROTOCOL-v2.2-ID.md)).
> Do **not** paste this primer into agent root instructions — let **the human** run these checks *before* framing a task, and let **MIRAEP v2.2** govern the AI agent's execution harness *during* the task.

---

## Why This Primer Exists Alongside MIRAEP v2.2

Copying existing patterns (*reasoning by analogy*) works well for everyday, low-stakes decisions. It fails when a problem is novel, high-stakes, or stuck — because copying also imports hidden, untested assumptions.

However, **first principles thinking alone is not an engineering harness**. This primer covers the *human pre-flight mindset* (isolating facts, clarifying the real goal, challenging inherited habits), while [**MIRAEP v2.2**](../README.md) handles everything required once an AI enters the loop (Git/codebase archaeology, zero unilateral design authority, anti-sycophancy critique, context budgets `<15 KB`, closed-loop *Outside Judge* verification, and structural safety hooks).

```mermaid
flowchart LR
    H["1. Human Pre-Flight (This Primer)"] -->|"Facts vs. Assumptions + Real Goal"| P["2. Framed Prompt"]
    P -->|"Hybrid Smart Gate"| M["3. MIRAEP v2.2 Agent Harness"]
    M -->|"Raw Code + Tools + Outside Judge (2-3x)"| O["4. Verified Engineering Outcome"]
```

---

## 1. Core Pre-Prompt Checklist (High-Leverage Core: Sections 03, 06, 07, 12, 17)

Run through these five checks before opening a complex coding, architecture, or strategy session:

### Check 1 — Decide Whether to Copy or Dig (`12. When Not to Use It`)
> *MIRAEP v2.2 Parallel: Bypass Gate vs. Hybrid Smart Gate*

- **Copy what works (use standard conventions / Bypass Gate)** for routine, low-stakes, easily reversible work (*"do not reason from scratch about how to boil an egg"*).
- **Stop and dig with First Principles (trigger MIRAEP Depth Gate)** only when one of three conditions holds:
  1. You are stuck and standard patterns stopped working.
  2. The decision is expensive, architectural, or hard to reverse.
  3. Everyone follows a rule/workflow without knowing why it exists.

### Check 2 — Separate the Real Goal From the Assumed Solution (`06. Find the Real Goal`)
> *MIRAEP v2.2 Parallel: Pillar #1 Altitude (Outcome Above Task)*

People want a **hole in the wall**, not a **drill**. Once you prompt *"compare three ORMs"* or *"build microservice X"*, you force the AI inside your first guess.

- **Pre-prompt rule**: Write the problem and desired outcome in one sentence **without naming a specific library, UI widget, or implementation mechanism** unless it is an explicit hard constraint.

### Check 3 — Separate Verified Facts From Unchecked Assumptions (`03. Facts vs. Assumptions` + `16. One-Page Breakdown`)
> *MIRAEP v2.2 Parallel: Critical Rigor, Rawest Material & Facts-vs-Hypotheses Split*

Assumptions feel identical to facts from the inside. Before delegating analysis or design:

1. Write the problem in one sentence at the top of a blank note.
2. List every belief you hold about it, one per line.
3. Strike out anything you have not actually verified against primary evidence (source code, schema, logs, measurements, user behavior).
4. Pass **only verified facts** as truth, and explicitly mark the rest as hypotheses to test.

| Statement Example | Classification | How to Pass Into Prompt |
|---|---|---|
| *"Auth table has no index on `tenant_id` (verified in schema)"* | **[FACT]** Verified against primary source | State as observed constraint |
| *"Adding Redis will fix our latency"* | ~~Assumption~~ Untested causal claim | Ask AI to profile bottlenecks in raw logs/traces first |
| *"Users always leave after 3 errors"* | ~~Assumption~~ Unmeasured claim | Do not treat unmeasured values as facts (`null` ≠ `0`) |

### Check 4 — Stress-Test Every Key Belief With Five Questions (`17. Five Questions That Break an Assumption`)
> *MIRAEP v2.2 Parallel: Silent Pre-Agreement Check & Weakness-First Critique*

Run the single belief your plan depends on most through all five questions:

1. **How do I know this is true?** If the answer is *"everyone says so"* or *"an AI summarized it"*, it is an assumption.
2. **Where did this belief come from?** Often a single past incident, vendor pitch, or legacy constraint.
3. **Who gains if I believe it?** Incentives bias defaults (cloud vendors, framework evangelists, tool hype).
4. **What would prove it wrong?** If nothing can falsify it in testing, it is not an engineering claim.
5. **What would I do if it were not true?** Reveals high-leverage alternatives previously ignored.

### Check 5 — Audit Real Limits vs. Inherited Habits (`07. Real Limits vs. Inherited Limits` + `08. Compare It to the Minimum`)
> *MIRAEP v2.2 Parallel: Rawest Material vs. Legacy Cargo-Culting*

- Ask of any constraint or process rule: **who first decided this, and does that physical/business limit still exist today?** (The "small oven pan" test: three generations cutting ends off a ham for a pan that no longer exists.)
- Estimate the **simplest viable version** (`08`) solely to expose inherited process waste and unnecessary complexity.

> [!IMPORTANT]
> **Friction Warning Against MIRAEP v2.2**: Comparing to a "minimum" is strictly for **stripping useless habit/bloat** — never use it to lower technical standards into *"barely works"* code. Once non-essential constraints are removed, pair with MIRAEP's **Ambitious Targets** and **Outside Judge** to build a top-tier, verified solution.

---

## 2. Full 17-Step Cognitive Map & Mapping to MIRAEP v2.2

For completeness, here is how all 17 steps from the First Principles framework map cleanly onto the MIRAEP v2.2 engineering lifecycle:

| # | First Principles Concept | Core Question / Rule | MIRAEP v2.2 / Harness Counterpart |
|---|---|---|---|
| **01** | Copying vs. Reasoning | Are others' reasons actually true for your case? | Depth-First Reframing over template copy-pasting |
| **02** | What a First Principle Is | Question every layer except bottom-most true facts | Inspect rawest primary artifacts (`code`, `git log`, DB) |
| **03** | **Facts vs. Assumptions** | Mark every belief `[FACT]` vs. `assumption` | Facts vs. Hypotheses + `"This needs verification."` |
| **04** | Five Whys | Ask *why* (~5 rounds) to reach directly changeable cause | Root-cause exploration read-only before fixing symptoms |
| **05** | Break It Into Parts | Split whole problem; inspect true cost/bottleneck per part | Modular decomposition & profiling before optimization |
| **06** | **Find the Real Goal** | Define the goal without naming your first assumed solution | **Altitude** (outcome above surface ask) |
| **07** | **Real vs. Inherited Limits** | Verify if legacy rule's original reason still holds | Challenge stale specs, configs, & legacy constraints |
| **08** | Compare to the Minimum | Spot gap between smallest workable core and habit bloat | Eliminate bloat/churn *(guard against "barely works")* |
| **09** | Rebuild Ground Up | Design cleanly from verified facts before comparing norms | Architecture from real domain invariants, not hype |
| **10** | Explain Simply (Feynman) | Jargon hides the exact spot where understanding stops | Concrete technical reasoning, zero hand-waving prose |
| **11** | Test Before You Trust | Run a small cheap test on the single load-bearing belief | **Outside Judge** (executable test / prototype / probe) |
| **12** | **When Not to Use It** | Copy everyday routines; dig deep when stuck/high-stakes | **Bypass Gate** vs. **Hybrid Smart Gate** |
| **13** | Case: *No Time to Get Fit* | Strip false packaging (`gym`, `1 hr`) to biological mechanism | Separate mechanism requirements from default stack |
| **14** | Case: *Unneeded Course* | Employers wanted proof of skill, not the $40k proxy | Prioritize verifiable evidence over credential proxies |
| **15** | Why It Feels Uncomfortable | Asking *"why do we do it this way?"* often reveals nobody knows | **Anti-Sycophancy** (challenge consensus respectfully) |
| **16** | One-Page Breakdown | Visual 1-page strike-through of unchecked beliefs | Pre-session problem brief before writing agent prompts |
| **17** | **Five Assumption Questions** | Run the key belief through 5 falsification questions | **Silent Pre-Agreement 4-Check** & Weakness-First |

---

## 3. Practical Limits & Epistemic Notes (MIRAEP v2.2 Standard)

Applying MIRAEP v2.2's own **Critical Epistemic Rigor** rules to the original First Principles essay:

1. **Human Mindset ≠ Agent Harness**: This primer has **zero** enforcement mechanisms on an LLM (no `<15 KB` context budget, no anti-sycophancy guard, no confidence calibration, no `null` vs `0` rule, no *Zero Unilateral Design Authority*, and no structural hook/linter checks). Always keep **MIRAEP v2.2** active for agent sessions.
2. **"Checked Yourself" vs. Objective Verification (`#16`)**: In software and scientific work, "verified fact" does not mean relying solely on personal intuition — it means verified directly against **primary raw artifacts or executable instruments** (`git blame`, schema inspection, profilers, failing/passing tests).
3. **Unverified Historical Anecdotes in the Source Text**: Specific historical illustrations commonly retold in *First Principles* essays (such as SpaceX raw rocket materials costing *"about 2 percent"* of market price, Richard Feynman's freshman lecture anecdote, and the three-generation oven-pan ham story) are used here strictly as **pedagogical parables**, not primary empirical citations. If numerical claims from secondary stories ever enter an engineering or financial decision, flag them with **`"This needs verification."`** and check primary data first.

---

_Role: Human Onboarding & Pre-Prompt Cognitive Primer (outside AI system prompts) · Companion to [MIRAEP v2.2](../README.md)_
