# Workshop 08: Bundled Skills

**Duration: ~10 minutes**

## What You'll Learn

- What bundled skills are and how they differ from custom skills
- The full list of bundled skills and when to use each one
- Using `/simplify` to clean up code after implementation
- Using `/batch` to orchestrate large-scale parallel changes

---

## What Are Bundled Skills?

In the previous module you created **custom skills** — markdown files you write and maintain. **Bundled skills** ship with Claude Code and are available in every session out of the box.

```
┌─────────────────────────────────────────────────────────────┐
│                    Skills in Claude Code                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Built-in Commands        Bundled Skills     Custom Skills  │
│  (/help, /clear,          (/simplify,        (/fix-issue,   │
│   /compact, /init)         /batch, etc.)      /commit-style)│
│                                                             │
│  Fixed logic,             Prompt-based,      Your markdown, │
│  no customization         ship with Claude   your workflows │
│                           Code, adaptive                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

The key difference: built-in commands execute fixed logic directly, while bundled skills are **prompt-based** — they give Claude a detailed playbook and let it orchestrate the work using its tools. This means bundled skills can spawn parallel agents, read files, and adapt to your codebase.

You invoke them the same way as custom skills: type `/` followed by the name.

---

## Bundled Skills Reference

| Skill | What It Does | When to Use | Value |
|-------|-------------|-------------|-------|
| **`/simplify`** | Spawns three parallel review agents (code reuse, code quality, efficiency), aggregates findings, and applies fixes | After implementing a feature or bug fix — run it as a cleanup pass before committing | Catches duplication, dead code, and inefficiencies you'd miss in manual review |
| **`/batch`** | Researches the codebase, decomposes work into 5–30 independent units, and spawns one agent per unit in isolated git worktrees. Each agent implements, tests, and opens a PR | Large-scale refactors, migrations, or repetitive changes across many files | Turns a multi-day migration into a parallelized operation with reviewable per-unit PRs |
| **`/debug`** | Reads the session debug log and analyzes it for issues | When Claude Code behaves unexpectedly — tool failures, permission errors, or silent mistakes | Surfaces internal errors and misconfigured tools without you digging through logs |
| **`/loop`** | Runs a prompt repeatedly on a configurable interval | Polling deployments, monitoring CI status, or periodically re-running another skill | Hands-off monitoring — no need to keep re-typing the same check |
| **`/claude-api`** | Loads Claude API reference for your project's language (Python, TypeScript, Java, Go, etc.) and Agent SDK docs | When building applications that use the Claude API or Anthropic SDKs | Accurate, up-to-date API usage without searching external docs |

---

## How Bundled Skills Differ from Custom Skills

| | Custom Skills | Bundled Skills |
|---|---|---|
| **Location** | `.claude/skills/` or `~/.claude/skills/` | Built into Claude Code |
| **Editable** | Yes — you write and maintain them | No — shipped as-is |
| **Scope** | Your project or personal use | Every Claude Code session |
| **Parallelism** | You design the workflow | `/simplify` and `/batch` spawn agents automatically |
| **Git worktrees** | Manual setup | `/batch` creates isolated worktrees per unit |

---

## Task 1: Clean Up Code with `/simplify`

After making changes to a codebase, `/simplify` reviews your work across three dimensions in parallel and applies fixes.

### Setup

Make sure you're in the `claude_code_workshop/` directory. First, ask Claude to add a feature so there's something to simplify:

```
Add a helper function to backend/app/api/routes.py that validates
query parameters for the GET /api/products endpoint. Extract the
inline validation logic into this new function. Don't worry about
keeping it clean — just make it work.
```

Wait for Claude to finish, then run:

```
/simplify
```

Watch Claude spawn three parallel agents:

1. **Code reuse** — finds duplicated logic across `routes.py`, `models.py`, and other files
2. **Code quality** — checks naming, structure, and readability
3. **Efficiency** — identifies unnecessary operations or redundant computations

Review the aggregated findings and applied fixes. Compare the code before and after — `/simplify` often catches things like:
- Duplicated validation logic between routes
- Unused imports introduced during the change
- Overly verbose patterns that can be simplified

You can also focus the review on a specific concern:

```
/simplify focus on reducing duplication between the route handlers
```

---

## Task 2: Parallel Refactoring with `/batch`

`/batch` decomposes a large change into independent units and runs them in parallel, each in an isolated git worktree with its own PR.

### Run the Batch

Make sure you're in the `claude_code_workshop/` directory (which is a git repo). Run:

```
/batch Add comprehensive docstrings to every Python module and function
in backend/app/. Each docstring should include a one-line summary,
parameter descriptions, return type, and a usage example. Follow
Google-style docstring format.
```

Watch the workflow:

1. **Research phase** — Claude scans `backend/app/` and identifies all Python files that need docstrings
2. **Decomposition** — it creates independent work units (e.g., one per file: `models.py`, `mock_data.py`, `customization_config.py`, `main.py`, `api/routes.py`)
3. **Plan review** — Claude presents the plan and waits for your approval
4. **Execution** — after approval, one agent per unit runs in an isolated git worktree
5. **Results** — each agent commits its changes and opens a PR

Review the generated PRs. Each one should:
- Touch only the files in its assigned unit
- Have passing tests (the agent runs `cd backend && python -m pytest` before committing)
- Contain a focused, reviewable diff

This is the pattern for any large-scale codebase change: migrations, linting fixes, adding type annotations, updating API response formats, etc.

---

## Key Takeaways

- **Bundled skills** are prompt-based workflows that ship with Claude Code — no setup required
- **`/simplify`** is your post-implementation cleanup pass — run it before committing
- **`/batch`** parallelizes large changes into isolated, reviewable units with per-unit PRs
- **`/debug`** and **`/loop`** help with troubleshooting and monitoring
- Bundled skills spawn agents and use git worktrees automatically — you get parallelism without manual orchestration

---

Continue to: [09_meta_skill.md](./09_meta_skill.md)
