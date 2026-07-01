# Harness Engineering — Project-Based Learning Guide

A hands-on curriculum for building the **environment, state, verification, and control systems** that make AI coding agents reliable across real engineering work.

This repository synthesizes the best open resources on harness engineering into a single learning path you can follow with your own agent (Claude Code, Codex, Cursor, etc.).

## Start here

| Resource | What it is |
|----------|------------|
| [**Project-Based Learning Guide**](./docs/PROJECT-BASED-LEARNING-GUIDE.md) | Full curriculum: 12 concepts, 6 projects, checklists, and success criteria |
| [**Reference Library**](./docs/REFERENCES.md) | Curated articles, courses, tools, and benchmarks |
| [**Starter Templates**](./templates/) | Copy-ready `AGENTS.md`, `feature_list.json`, `init.sh`, and more |

## Primary inspiration

This guide is built on and extends:

- [Learn Harness Engineering](https://walkinglabs.github.io/learn-harness-engineering/en/) — the project-based course by [Walking Labs](https://github.com/walkinglabs/learn-harness-engineering)
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) — agent-first development at scale
- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Martin Fowler: Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html)
- [LangChain: The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)
- [Awesome Harness Engineering](https://github.com/walkinglabs/awesome-harness-engineering)

## Core idea

```
Agent = Model + Harness

The model decides what code to write.
The harness governs when, where, how, and whether it counts as done.
```

**Humans steer. Agents execute.** Your job shifts from writing every line to designing environments, specifying intent, and building feedback loops.

## Quick win (15 minutes)

Drop these four files into any existing project:

```
your-project/
├── AGENTS.md           # startup path + definition of done
├── init.sh             # install, verify, start
├── feature_list.json   # machine-readable scope
└── claude-progress.md  # session log
```

Templates are in [`templates/`](./templates/). Then run your next agent task and compare stability against prompt-only sessions.

## Learning path at a glance

| Phase | Focus | Project |
|-------|-------|---------|
| 1 | See the problem | P01 — Prompt-only vs. rules-first |
| 2 | Structure the repo | P02 — Agent-readable workspace |
| 3 | Connect sessions | P03 — Multi-session continuity |
| 4 | Feedback & scope | P04 — Runtime feedback and scope control |
| 5 | Verification | P05 — Self-verification and grounded completion |
| 6 | Full harness | P06 — Capstone + ablation study |

See the [full guide](./docs/PROJECT-BASED-LEARNING-GUIDE.md) for lecture topics, deliverables, and evaluation rubrics.

## License

MIT — learn, adapt, and share.