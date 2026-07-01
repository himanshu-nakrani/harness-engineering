# Harness Starter Templates

Copy-ready artifacts from the [Learn Harness Engineering resource library](https://walkinglabs.github.io/learn-harness-engineering/en/resources/).

## Quick setup

```bash
cp templates/AGENTS.md templates/init.sh templates/feature_list.json templates/claude-progress.md /path/to/your/project/
chmod +x /path/to/your/project/init.sh
```

Then edit `feature_list.json` with your project's features and customize `init.sh` verification commands.

## Files

| File | Subsystem | Purpose |
|------|-----------|---------|
| `AGENTS.md` | Instructions | Startup workflow, working rules, definition of done |
| `CLAUDE.md` | Instructions | Claude Code variant (can symlink to AGENTS.md) |
| `feature_list.json` | State + Scope | Machine-readable feature backlog with verification steps |
| `claude-progress.md` | State | Session log and current verified status |
| `init.sh` | Verification + Lifecycle | Install, start services, run smoke checks |
| `session-handoff.md` | Lifecycle | Compact handoff for large or interrupted sessions |
| `clean-state-checklist.md` | Lifecycle | Pre-commit checklist for restartable repos |
| `evaluator-rubric.md` | Verification | Score harness quality across five subsystems |

## Source

Templates are sourced from [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering/tree/main/docs/en/resources/templates) (MIT License).