---
layout: default
title: Project-Based Learning Guide
---

# Project-Based Learning Guide: Harness Engineering

> **Goal:** By the end of this guide, you can design and operate a harness that lets coding agents complete real engineering tasks reliably — across multiple sessions, with verifiable outcomes, and without constant human rescue.

---

## Table of contents

1. [What you are learning](#what-you-are-learning)
2. [Prerequisites](#prerequisites)
3. [The harness mental model](#the-harness-mental-model)
4. [How this guide is organized](#how-this-guide-is-organized)
5. [Capstone product](#capstone-product)
6. [Phase 1 — See the problem](#phase-1--see-the-problem)
7. [Phase 2 — Structure the repository](#phase-2--structure-the-repository)
8. [Phase 3 — Connect sessions](#phase-3--connect-sessions)
9. [Phase 4 — Feedback and scope](#phase-4--feedback-and-scope)
10. [Phase 5 — Verification](#phase-5--verification)
11. [Phase 6 — Full harness (capstone)](#phase-6--full-harness-capstone)
12. [Advanced topics](#advanced-topics)
13. [Evaluation rubric](#evaluation-rubric)
14. [Steering loop (ongoing practice)](#steering-loop-ongoing-practice)
15. [Adapt to your own project](#adapt-to-your-own-project)

---

## What you are learning

Harness engineering is **not** prompt engineering. It is the practice of shaping the system around a model so agents can do dependable work.

The question this guide answers:

> Can a coding agent reliably complete real engineering tasks inside a real repository, over multiple sessions, without constant human supervision?

Today, the honest answer is: **only with a harness.**

### Evidence that the harness matters more than the model

| Source | Experiment | Result |
|--------|------------|--------|
| [Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | Same model (Opus 4.5), same prompt ("build a 2D retro game editor") | Without harness: ~$9 / 20 min, non-working output. With harness (planner + generator + evaluator): ~$200 / 6 hr, playable game. |
| [OpenAI](https://openai.com/index/harness-engineering/) | Codex on a million-line agent-generated codebase | Small team (3→7 engineers) sustained ~3.5 PRs/engineer/day with agents writing all code when the repo was fully harnessed. |
| [LangChain](https://blog.langchain.com/improving-deep-agents-with-harness-engineering/) | Terminal Bench 2.0 | Same model jumped from Top 30 to Top 5 by changing only the harness. |

**The model did not change. The harness did.**

---

## Prerequisites

### Tools

- A coding agent: **Claude Code**, **Codex**, or **Cursor** (pick one and use it consistently for comparisons)
- **Git** for version control and session handoff
- **Node.js 20+** if following the default capstone (Electron app)
- A timer or session log for before/after comparisons

### Mindset

- You will measure **task completion rate**, not lines of code
- You will treat the repository as the **system of record** — if the agent cannot read it, it does not exist
- You will prefer **executable verification** over agent self-assessment

### Optional upstream course

The canonical hands-on implementation lives in [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) with starter/solution code for all six projects. Clone it alongside this guide:

```bash
git clone https://github.com/walkinglabs/learn-harness-engineering.git
```

Interactive lectures: [walkinglabs.github.io/learn-harness-engineering](https://walkinglabs.github.io/learn-harness-engineering/en/)

---

## The harness mental model

### Agent = Model + Harness

From [LangChain's anatomy post](https://blog.langchain.com/the-anatomy-of-an-agent-harness/):

> If you're not the model, you're the harness.

A harness is every piece of code, configuration, and execution logic that is not the model itself: system prompts, tools, sandboxes, orchestration, hooks, skills, and repository artifacts.

### Five subsystems (operational model)

Synthesized from [Walking Labs L02](https://walkinglabs.github.io/learn-harness-engineering/en/), [OpenAI](https://openai.com/index/harness-engineering/), and [Anthropic](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents):

```
┌────────────────────────────────────────────────────────────────┐
│                          THE HARNESS                           │
│                                                                │
│   ┌──────────────┐  ┌──────────────┐  ┌────────────────────┐ │
│   │ Instructions │  │    State     │  │   Verification     │ │
│   │ AGENTS.md    │  │ progress.md  │  │ tests + lint       │ │
│   │ docs/ map    │  │ feature_list │  │ smoke / e2e        │ │
│   └──────────────┘  └──────────────┘  └────────────────────┘ │
│                                                                │
│   ┌──────────────┐  ┌──────────────────────────────────────┐   │
│   │    Scope     │  │         Session Lifecycle            │   │
│   │ one feature  │  │ init.sh → work → handoff → commit    │   │
│   │ definition   │  │ clean state for next session         │   │
│   │ of done      │  │                                      │   │
│   └──────────────┘  └──────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────┘

The MODEL decides what code to write.
The HARNESS governs when, where, how, and whether it counts as done.
```

| Subsystem | Job | Primary artifacts |
|-----------|-----|-------------------|
| **Instructions** | Tell the agent what to read, in what order, and what "done" means | `AGENTS.md`, `CLAUDE.md`, `docs/` |
| **State** | Persist progress across context windows | `feature_list.json`, `claude-progress.md`, git history |
| **Verification** | Require runnable proof before completion | `init.sh`, test commands, browser/observability checks |
| **Scope** | Prevent overreach and under-finish | Feature list priorities, single-active-feature rule |
| **Lifecycle** | Make every session restartable | `init.sh`, `session-handoff.md`, clean-state checklist |

### Feedforward vs. feedback (Martin Fowler)

From [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html):

| Type | When | Examples |
|------|------|----------|
| **Guides (feedforward)** | Before the agent acts | `AGENTS.md`, skills, architecture docs, bootstrap scripts |
| **Sensors (feedback)** | After the agent acts | Tests, linters, review agents, logs, browser validation |

| Execution | Speed | Reliability | Examples |
|-----------|-------|-------------|----------|
| **Computational** | Fast | Deterministic | Type checkers, unit tests, structural tests, `init.sh` |
| **Inferential** | Slower | Probabilistic | AI code review, semantic architecture review |

A strong harness combines both. Feedforward-only harnesses encode rules but never learn if they worked. Feedback-only harnesses repeat the same mistakes.

### The harness pattern (runtime loop)

```text
You → give task → Agent reads harness files → Agent executes
                                                │
                                      harness governs every step:
                                      │
                                      +→ Instructions: what to do, in what order
                                      +→ Scope:        one feature at a time
                                      +→ State:        progress log, feature list, git
                                      +→ Verification: tests, lint, smoke runs
                                      +→ Lifecycle:    init at start, clean state at end
                                      │
                                      v
                                 Agent stops only when
                                 verification passes
```

---

## How this guide is organized

Each phase pairs **concept lectures** (what and why) with a **project** (build and measure).

| Phase | Lectures | Project | Time (part-time) |
|-------|----------|---------|------------------|
| 1 | L01–L02 | P01 | 2–3 days |
| 2 | L03–L04 | P02 | 3–4 days |
| 3 | L05–L06 | P03 | 3–4 days |
| 4 | L07–L08 | P04 | 4–5 days |
| 5 | L09–L10 | P05 | 4–5 days |
| 6 | L11–L12 | P06 | 1 week |

Phases 1–3 can be compressed into a long weekend if you go full-time.

---

## Capstone product

All six projects in the [Walking Labs course](https://github.com/walkinglabs/learn-harness-engineering) evolve the same application: an **Electron personal knowledge base** with document import, indexing, and citation-grounded Q&A.

```
┌──────────────────────────────────────────────────────┐
│             Knowledge Base Desktop App               │
│  ┌──────────────┐  ┌──────────────────────────────┐│
│  │ Document List│  │       Q&A Panel              │  │
│  │ doc-001.md   │  │  Q: What is harness eng?     │  │
│  │ doc-002.md   │  │  A: ... [citation: doc-002]  │  │
│  └──────────────┘  └──────────────────────────────┘│
│  Status: 42 docs | 38 indexed | last sync 3m ago     │
└──────────────────────────────────────────────────────┘
```

**Why this app?** It has enough product complexity to expose harness failures (multi-session drift, premature "done", broken indexing) without requiring a large team.

**Project evolution:** P(N+1) starter = P(N) solution. The app and your harness mature together.

---

## Phase 1 — See the problem

### L01 — Why capable agents still fail

**Core question:** Why do strong models fail on real engineering tasks?

**Key ideas:**
- Benchmark capability ≠ repository reliability
- Agents skip steps, break tests, and declare victory without evidence
- Failures are environmental, not intelligence gaps

**Read:** [L01 on Walking Labs](https://walkinglabs.github.io/learn-harness-engineering/en/) · [HumanLayer: Skill Issue](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents)

### L02 — What a harness actually is

**Core question:** What does "harness" mean beyond a prompt file?

**Key ideas:**
- Five subsystems: instructions, state, verification, scope, lifecycle
- "Give a map, not a manual" — [OpenAI on AGENTS.md as table of contents](https://openai.com/index/harness-engineering/)
- Constrain with invariants; do not micromanage implementation

**Read:** [L02 on Walking Labs](https://walkinglabs.github.io/learn-harness-engineering/en/) · [LangChain anatomy](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)

### Project 01 — Prompt-only vs. rules-first

**Objective:** Run the same task twice and measure the delta.

| Run | Setup | Expected failure modes |
|-----|-------|------------------------|
| A (baseline) | Task prompt only | Skipped verification, incomplete UI, no restart path |
| B (minimal harness) | `AGENTS.md` + `init.sh` + `feature_list.json` | Higher completion rate, recorded evidence |

**Task:** Build a minimal Electron shell — window, document list, Q&A panel, local data directory.

**Starter code:** [`projects/project-01/starter`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/projects/project-01/starter)

**Solution reference:** [`projects/project-01/solution`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/projects/project-01/solution)

**Deliverables:**
- [ ] Side-by-side comparison table (time, features completed, tests run, restartability)
- [ ] Written answer: which failure modes did the harness prevent?
- [ ] Your own minimal `AGENTS.md` adapted from [`templates/AGENTS.md`](../templates/AGENTS.md)

**Success criteria:** Run B completes more features with recorded verification evidence than Run A.

---

## Phase 2 — Structure the repository

### L03 — Repository as system of record

**Core question:** Why must the repo be the single source of truth?

**Key ideas:**
- Slack threads, Google Docs, and tacit knowledge are invisible to agents
- [OpenAI: "What Codex can't see doesn't exist"](https://openai.com/index/harness-engineering/)
- Progressive disclosure via structured `docs/` — not one giant instruction blob

**Target layout (OpenAI-inspired):**

```text
AGENTS.md              # ~100 lines: map, not encyclopedia
ARCHITECTURE.md
docs/
├── design-docs/
├── exec-plans/
│   ├── active/
│   └── completed/
├── product-specs/
└── references/
```

### L04 — Why one giant instruction file fails

**Core question:** Why does a 1,000-line `AGENTS.md` rot and fail?

**Key ideas:**
- Context is scarce; giant files crowd out code and task context
- When everything is "important," nothing is
- Mechanical validation: linters for doc freshness, cross-links, ownership

**Read:** [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) · [Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md)

### Project 02 — Agent-readable workspace

**Objective:** Restructure the repo so an agent can orient in under 2 minutes.

**Harness mechanisms:**
- Short `AGENTS.md` pointing to deeper docs
- `ARCHITECTURE.md` with domain map
- Persistent state files (`feature_list.json`, `claude-progress.md`)
- Explicit verification commands in the instruction layer

**Starter:** [`projects/project-02/starter`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/projects/project-02/starter)

**Deliverables:**
- [ ] `AGENTS.md` under 120 lines with links to all key docs
- [ ] `ARCHITECTURE.md` describing module boundaries
- [ ] Agent cold-start drill: fresh session orients and runs `./init.sh` without chat history

**Success criteria:** A new agent session (no prior context) completes the startup workflow from `AGENTS.md` alone.

---

## Phase 3 — Connect sessions

### L05 — Long-running tasks lose continuity

**Core question:** Why do agents forget across context windows?

**Key ideas:**
- Each session starts with zero memory — like shift workers with no handoff
- [Anthropic's initializer + coding agent pattern](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- `claude-progress.md` + git log = fast orientation

### L06 — Initialization as its own phase

**Core question:** Why verify the environment before new feature work?

**Key ideas:**
- `init.sh` runs install, starts services, runs smoke tests
- If baseline is broken, fix before stacking new work
- Anthropic: always run basic e2e before implementing the next feature

**Typical session startup (from Anthropic):**

```text
1. pwd — confirm working directory
2. read claude-progress.md
3. read feature_list.json — pick highest-priority unfinished feature
4. git log --oneline -20
5. ./init.sh
6. smoke / e2e verification
7. begin feature work
```

### Project 03 — Multi-session continuity

**Objective:** Complete a feature across **three separate agent sessions** without human re-explanation.

**Harness mechanisms:**
- `claude-progress.md` updated every session
- Descriptive git commits
- `session-handoff.md` for blockers and next steps
- `init.sh` smoke gate before new work

**Starter:** [`projects/project-03/starter`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/projects/project-03/starter)

**Exercise protocol:**
1. Session 1: start feature A, commit partial progress, update progress log
2. Session 2: **new context window** — agent must resume feature A from artifacts only
3. Session 3: complete feature A with verification evidence

**Deliverables:**
- [ ] Three-session log with timestamps
- [ ] Git history showing incremental commits (not one giant dump)
- [ ] Proof the agent did not re-implement already-finished work

**Success criteria:** Session 2 agent picks up correct next step without you pasting chat history.

---

## Phase 4 — Feedback and scope

### L07 — Overreach and under-finish

**Core question:** Why do agents try to one-shot the app or stop early?

**Key ideas:**
- Anthropic failure mode #1: attempt entire app in one session
- Anthropic failure mode #2: see partial progress, declare project done
- Fix: one feature at a time + explicit definition of done

### L08 — Feature lists as harness primitives

**Core question:** Why JSON feature lists instead of markdown checklists?

**Key ideas:**
- Machine-readable scope the agent cannot silently rewrite
- Status transitions only with evidence (`passing_requires_evidence`)
- [Anthropic: agents may only flip `passes` field, not delete tests](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

**Feature list entry shape:**

```json
{
  "id": "index-001",
  "priority": 4,
  "title": "Index new documents incrementally",
  "status": "not_started",
  "verification": [
    "Import a new document.",
    "Confirm only the new document is re-indexed.",
    "Confirm search returns results from the new document."
  ],
  "evidence": []
}
```

### Project 04 — Runtime feedback and scope control

**Objective:** Implement incremental document indexing with tight scope boundaries.

**Harness mechanisms:**
- Runtime feedback when agent indexes too much or too little
- Single active feature enforcement
- Progress signals the agent can read mid-task

**Starter:** [`projects/project-04/starter`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/projects/project-04/starter)

**Deliverables:**
- [ ] Feature list with indexing features in priority order
- [ ] Log showing agent corrected course after feedback (not just lucky first try)
- [ ] No scope creep into unrelated features during the sprint

**Success criteria:** Incremental indexing works; agent does not full-reindex on every change.

---

## Phase 5 — Verification

### L09 — Agents declare victory too early

**Core question:** Why is agent confidence ≠ correctness?

**Key ideas:**
- Unit tests passing ≠ feature works end-to-end
- Anthropic: browser automation for web apps; Puppeteer/screenshots as evidence
- Separate "worker" from "evaluator" when possible

### L10 — End-to-end testing changes results

**Core question:** What counts as real verification?

**Key ideas:**
- Full pipeline run: build → start → user-visible behavior → evidence recorded
- [OpenAI: Chrome DevTools MCP for UI validation](https://openai.com/index/harness-engineering/)
- Observability as verification input: logs, metrics, traces

### Project 05 — Grounded Q&A verification

**Objective:** Ship citation-grounded Q&A where the agent must prove answers cite real documents.

**Harness mechanisms:**
- Self-verification checklist before marking features passing
- Grounding rules: every answer links to source document
- E2E Q&A test script in `init.sh` or documented verification path

**Starter:** [`projects/project-05/starter`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/projects/project-05/starter)

**Deliverables:**
- [ ] Q&A returns answers with citations
- [ ] Verification script catches hallucinated citations
- [ ] `feature_list.json` evidence field populated with test output or screenshots

**Success criteria:** Agent cannot mark Q&A features "passing" without running the full verification path.

---

## Phase 6 — Full harness (capstone)

### L11 — Observability inside the harness

**Core question:** If you cannot see what the agent did, can you trust the result?

**Key ideas:**
- [OpenAI: per-worktree observability stack](https://openai.com/index/harness-engineering/) — logs, metrics, traces torn down per task
- Make app behavior legible: boot per worktree, DevTools, PromQL/LogQL queries
- Agents can run 6+ hours when feedback loops are encoded in the harness

### L12 — Clean handoff every session

**Core question:** Why must every session end in a mergeable state?

**Key ideas:**
- Next session's success depends on this session's cleanup
- `clean-state-checklist.md` before commit
- [OpenAI "golden principles" + garbage collection agents](https://openai.com/index/harness-engineering/) for entropy control

### Project 06 — Complete harness + ablation study

**Objective:** Assemble all mechanisms, benchmark weak vs. strong harness, then remove components one at a time.

**Full harness surface:**

```text
AGENTS.md
CLAUDE.md
feature_list.json
init.sh
claude-progress.md
session-handoff.md
clean-state-checklist.md
docs/QUALITY_SCORE.md
scripts/benchmark.sh
scripts/cleanup-scanner.sh
```

**Starter:** [`projects/project-06/starter`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/projects/project-06/starter) — complete app, intentionally weak harness

**Solution reference:** [`projects/project-06/solution`](https://github.com/walkinglabs/learn-harness-engineering/tree/main/projects/project-06/solution)

**Capstone protocol:**

1. **Baseline:** Run multi-feature task set with weak harness; record completion rate
2. **Strong harness:** Run same tasks with full harness; record completion rate
3. **Ablation:** Remove one component at a time (`feature_list.json`, `init.sh`, progress log, etc.) and measure which removal hurts most
4. **Garbage collection:** Run cleanup scanner; open fix-up PRs for drift

**Deliverables:**
- [ ] Benchmark report (weak vs. strong)
- [ ] Ablation table: component → marginal impact
- [ ] Quality document with domain grades
- [ ] Written reflection: which 2 components give 80% of the value *for your setup*?

**Success criteria:** Strong harness measurably outperforms weak baseline; you can defend which components are essential vs. optional.

---

## Advanced topics

After the capstone, deepen along these axes from [Awesome Harness Engineering](./REFERENCES.md):

### Architecture enforcement (OpenAI-style)

- Layered domain architecture with mechanical dependency rules
- Custom linters with remediation messages injected into agent context
- Structural tests (ArchUnit-style) as computational feedback sensors

### Multi-agent specialization (Anthropic future work)

- Separate testing, QA, and cleanup agents
- Evaluator agent distinct from implementer agent
- [Anthropic: harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)

### Context engineering

- Compaction, tool-output offloading, skills with progressive disclosure
- [Manus context engineering lessons](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- [Context-efficient backpressure](https://www.humanlayer.dev/blog/context-efficient-backpressure)

### Long-horizon patterns

- Ralph loops: intercept exit, reinject goal in fresh context ([ghuntley.com/loop](https://ghuntley.com/loop/))
- Execution plans with progress logs ([OpenAI exec plans cookbook](https://cookbook.openai.com/articles/codex_exec_plans))

### Regulation dimensions (Martin Fowler)

| Harness type | Regulates | Maturity |
|--------------|-----------|----------|
| **Maintainability** | Code quality, style, structure | High — existing tooling |
| **Architecture fitness** | Performance, observability, boundaries | Medium |
| **Behaviour** | Functional correctness | Low — hardest open problem |

---

## Evaluation rubric

Use this rubric to score any harness (from [`templates/evaluator-rubric.md`](../templates/evaluator-rubric.md)):

| Dimension | 1 (Weak) | 3 (Adequate) | 5 (Strong) |
|-----------|----------|--------------|------------|
| **Instructions** | No agent entry point | `AGENTS.md` exists but bloated or stale | Short map + linked docs + mechanical freshness checks |
| **State** | No persisted progress | Manual notes in chat only | `feature_list.json` + progress log + git discipline |
| **Verification** | Agent self-reports "done" | Unit tests mentioned | `init.sh` gate + e2e + evidence recorded |
| **Scope** | Unbounded tasks | Informal "one feature" rule | Enforced single-active-feature with priorities |
| **Lifecycle** | Random session starts | Partial startup script | Full init → work → handoff → clean-state checklist |

**Overall reliability score:** average of five dimensions. Track before/after each project.

---

## Steering loop (ongoing practice)

From [Martin Fowler](https://martinfowler.com/articles/harness-engineering.html): whenever an issue happens **twice**, improve the harness.

```text
Agent fails → Human diagnoses → Encode fix in harness → Agent self-corrects next time
                    ↑                                              │
                    └──────────── repeat until sensor fires ───────┘
```

**Encode judgment as:**
1. Documentation update (feedforward)
2. Custom lint rule with fix instructions (computational feedback)
3. Skill or hook (inferential or deterministic)
4. Structural test (computational feedback)

**Garbage collection cadence (OpenAI):** Weekly automated scans for drift → small fix-up PRs → auto-merge when checks pass. Do not let "AI slop" compound for 20% of your week.

---

## Adapt to your own project

You do not need the Electron capstone to learn harness engineering. Apply the same phases to any repo:

| Phase | Your project equivalent |
|-------|-------------------------|
| P01 | Same bugfix prompt-only vs. with `AGENTS.md` + `init.sh` |
| P02 | Add architecture doc + progressive disclosure structure |
| P03 | Multi-session feature with progress artifacts |
| P04 | Tight scope on one endpoint/component with feature list |
| P05 | E2E test proving the feature works for users |
| P06 | Full harness + ablation on your production repo |

**Scaffold a harness in minutes** using the [Walking Labs harness-creator skill](https://github.com/walkinglabs/learn-harness-engineering/tree/main/skills/harness-creator):

```bash
git clone https://github.com/walkinglabs/learn-harness-engineering.git
node learn-harness-engineering/skills/harness-creator/scripts/create-harness.mjs \
  --target /path/to/your/project
```

**Audit an existing harness:**

```bash
node learn-harness-engineering/skills/harness-creator/scripts/validate-harness.mjs \
  --target /path/to/your/project
```

---

## What success looks like

When you finish this guide, you should be able to:

1. **Diagnose** harness failures vs. model failures in under 10 minutes
2. **Design** a five-subsystem harness for any coding-agent workflow
3. **Measure** reliability with before/after benchmarks and ablation studies
4. **Operate** the steering loop: encode human judgment into durable repo artifacts
5. **Explain** to your team why "humans steer, agents execute" changes engineering roles

The goal is not zero human involvement. The goal is directing human attention to judgment calls while agents handle execution inside verifiable boundaries.

---

## Next steps

- Copy [`templates/`](../templates/) into your active project today
- Clone [learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) and start **Project 01**
- Browse the full [reference library](./REFERENCES.md)
- Join the [Walking Labs Discord](https://discord.gg/XU7DQmpqk) for community discussion