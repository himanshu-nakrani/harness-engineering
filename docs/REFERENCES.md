---
layout: default
title: Reference Library
---

# Harness Engineering Reference Library

Curated resources for project-based learning. Synthesized from [Awesome Harness Engineering](https://github.com/walkinglabs/awesome-harness-engineering) and the [Learn Harness Engineering](https://walkinglabs.github.io/learn-harness-engineering/en/) course.

---

## Courses and hands-on learning

| Resource | Description |
|----------|-------------|
| [Learn Harness Engineering](https://walkinglabs.github.io/learn-harness-engineering/en/) | 12 lectures + 6 projects on an Electron knowledge-base app |
| [learn-harness-engineering (GitHub)](https://github.com/walkinglabs/learn-harness-engineering) | Starter/solution code, templates, PDF build, harness-creator skill |
| [Anthropic autonomous-coding quickstart](https://github.com/anthropics/claude-quickstarts/tree/main/autonomous-coding) | Reference implementation for long-running agent harness |
| [This guide](./PROJECT-BASED-LEARNING-GUIDE.md) | Synthesized curriculum with evaluation rubrics |

---

## Foundations (read first)

| Resource | Author | Key contribution |
|----------|--------|------------------|
| [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) | OpenAI | Repo as system of record, layered architecture, observability, garbage collection |
| [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | Anthropic | Initializer agent, feature lists, `init.sh`, incremental progress |
| [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) | Anthropic | Evaluator design, task state for app generation |
| [The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | LangChain | Agent = Model + Harness; filesystem, bash, sandboxes, compaction |
| [Harness engineering for coding agent users](https://martinfowler.com/articles/harness-engineering.html) | Thoughtworks | Guides vs. sensors; computational vs. inferential; harness templates |
| [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | Anthropic | Workflows, tools, when structure beats raw prompting |
| [Skill Issue: Harness Engineering for Coding Agents](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) | HumanLayer | Weak results are often harness problems |
| [Your Agent Needs a Harness, Not a Framework](https://www.inngest.com/blog/your-agent-needs-a-harness-not-a-framework) | Inngest | State, retries, traces as first-class infrastructure |

---

## Context, memory, and working state

| Resource | Topic |
|----------|-------|
| [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Context window as working memory budget |
| [Context Engineering for Coding Agents](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html) | Grounding agents in real repos |
| [Advanced Context Engineering for Coding Agents](https://www.humanlayer.dev/blog/advanced-context-engineering) | Reducing context drift |
| [Context-Efficient Backpressure](https://www.humanlayer.dev/blog/context-efficient-backpressure) | Preventing noisy context burn |
| [Writing a good CLAUDE.md](https://www.humanlayer.dev/blog/writing-a-good-claude-md) | Durable repo-local instructions |
| [Context Engineering for AI Agents (Manus)](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) | KV-cache, tool masking, filesystem memory |

---

## Specs, agent files, and workflow design

| Resource | Topic |
|----------|-------|
| [AGENTS.md spec](https://github.com/agentsmd/agents.md) | Open format for repo-local agent instructions |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | Spec-driven development toolkit |
| [12 Factor Agents](https://www.humanlayer.dev/blog/12-factor-agents) | Production agent operating principles |
| [12-Factor AgentOps](https://www.12factoragentops.com/) | Context discipline and reproducible workflows |
| [Codex exec plans cookbook](https://cookbook.openai.com/articles/codex_exec_plans) | Execution plans as first-class artifacts |
| [ARCHITECTURE.md pattern](https://matklad.github.io/2021/02/06/ARCHITECTURE.md.html) | Top-level architecture map for agents |

---

## Constraints, guardrails, and safe autonomy

| Resource | Topic |
|----------|-------|
| [Claude Code sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing) | Security without approval friction |
| [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) | Tool interfaces agents can call correctly |
| [Claude Code best practices](https://code.claude.com/docs) | Repo structure, checkpoints, validation |
| [Assessing internal quality while coding with an agent](https://martinfowler.com/articles/exploring-gen-ai/ccmenu-quality.html) | Quality checks in the loop |
| [Humans and Agents in Software Engineering Loops](https://martinfowler.com/articles/exploring-gen-ai/humans-and-agents.html) | Where humans strengthen the harness |
| [Greenfield vs. brownfield AI codebases](https://sawinyh.com/blog/greenfield-vs-brownfield-ai-codebases) | Installing harnesses on inherited code |

---

## Evals, observability, and benchmarks

| Resource | Topic |
|----------|-------|
| [Improving Deep Agents with harness engineering](https://blog.langchain.com/improving-deep-agents-with-harness-engineering/) | Harness-only benchmark improvements |
| [Demystifying Evals for AI Agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | What to measure for multi-trajectory agents |
| [Testing Agent Skills with Evals](https://developers.openai.com/blog/eval-skills/) | Trace → eval pipeline |
| [Terminal Bench 2.0](https://www.tbench.ai/leaderboard/terminal-bench/2.0) | Coding agent benchmark stressing harness quality |
| [Sensors for coding agents](https://martinfowler.com/articles/sensors-for-coding-agents.html) | Practical sensor experiments |
| [OpenTelemetry GenAI conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) | Portable agent trace instrumentation |

---

## Patterns and loops

| Resource | Pattern |
|----------|---------|
| [The Ralph Loop](https://ghuntley.com/loop/) | Intercept agent exit; reinject goal in fresh context |
| [Stripe minions](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) | Shift feedback left; blueprints with integrated sensors |
| [Parse, don't validate](https://lexi-lambda.github.io/blog/2019/11/05/parse-don-t-validate/) | Boundary invariants (OpenAI uses this for agent constraints) |
| [Approved fixtures pattern](https://lexler.github.io/augmented-coding-patterns/patterns/approved-fixtures/) | Behaviour harness via trusted test fixtures |

---

## Tools and reference implementations

| Tool | Use case |
|------|----------|
| [harness-creator skill](https://github.com/walkinglabs/learn-harness-engineering/tree/main/skills/harness-creator) | Scaffold and audit harnesses |
| [Inspect AI](https://inspect.aisi.org.uk/) | Reproducible agent eval framework |
| [agenttrace](https://github.com/luoyuctl/agenttrace) | Local session trace auditing |
| [LangChain deepagents](https://docs.langchain.com/oss/python/deepagents/overview) | Harness building library |

---

## Community

- [Awesome Harness Engineering](https://github.com/walkinglabs/awesome-harness-engineering) — contribute new resources via PR
- [Walking Labs Discord](https://discord.gg/XU7DQmpqk) — course discussion
- [HN discussion on Learn Harness Engineering](https://news.ycombinator.com/item?id=48178652)