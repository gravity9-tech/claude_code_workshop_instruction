# Workshop 05: Ticket-to-Done Workflow

**Duration: ~20 minutes**

## Goal

Build an end-to-end automated pipeline: take a Jira ticket, implement it, run Playwright e2e tests, and transition the ticket to Done — all orchestrated by a single slash command.

```
/ticket-to-done TEA-123
        │
        ▼
  jira-to-spec       ← Skill: fetches ticket, outputs structured spec
        │
        ▼
  @implementer        ← Agent: implements the feature from spec
        │
        ▼
  @e2e-tester         ← Agent: writes + runs Playwright e2e tests
        │
        ▼
  transition ticket   ← Jira MCP: moves ticket to "Done"
```

---

## Step 1: Set Up MCP Servers

You need Jira and Playwright integrations. The tea-store already has skills for this.

### Jira MCP

```
/create-jira-mcp
```

This registers the Atlassian Rovo MCP server and walks you through OAuth. After setup you'll have tools like `getJiraIssue`, `transitionJiraIssue`, and `searchJiraIssuesUsingJql`.

### Playwright MCP

```
/create-playwright-mcp
```

This installs browsers and registers the Playwright MCP server.

> **Restart Claude Code after setting up both servers.**

Verify with `/mcp` — you should see both `atlassian` and `playwright` listed.

---

## Step 2: Craft the Resources

Use `/craft` to create each piece of the pipeline.

### 2a. The `jira-to-spec` Skill

```
/craft skill jira-to-spec - that fetches a Jira ticket by key using MCP tools (getJiraIssue),
extracts the summary, description, and acceptance criteria, then outputs a
structured implementation spec with sections: Overview, Requirements, and
Acceptance Criteria
```

This creates `.claude/skills/jira-to-spec/SKILL.md`.

### 2b. The `implementer` Agent

```
/craft agent implementer - that takes a structured implementation spec and implements the
feature in the codebase. It should read existing code to understand patterns,
make minimal targeted changes, and verify the build still passes. Tools needed:
Read, Write, Edit, Glob, Grep, Bash scoped to build/dev commands
```

This creates `.claude/agents/implementer.md`.

### 2c. The `e2e-tester` Agent

```
/craft agent e2e-tester - that writes Playwright e2e tests for a newly implemented feature
and runs the full e2e suite. It should read existing e2e tests in the e2e/
directory to match conventions, write new test files, then run
npx playwright test. Tools needed: Read, Write, Glob, Bash scoped to
npx playwright
```

This creates `.claude/agents/e2e-tester.md`.

### 2d. The `ticket-to-done` Skill

```
/craft skill ticket-to-done - Create an orchestrator skill that takes
a Jira ticket key as argument and:
1. Fetches the ticket using getJiraIssue MCP tool
2. Invokes /jira-to-spec to create a structured spec
3. Delegates to @implementer agent with the spec
4. Delegates to @e2e-tester agent to write and run e2e tests
5. If tests pass, uses transitionJiraIssue MCP tool to move the ticket to Done
   and adds a comment summarizing the changes
6. If tests fail, reports failures and does NOT transition the ticket
```

This creates `.claude/skills/ticket-to-done.md`.

---

## Step 3: Verify Your Resources

```bash
# Skills
ls .claude/skills/

# Agents
ls .claude/agents/
```

You should see:

```
.claude/
├── agents/
│   ├── implementer.md
│   └── e2e-tester.md
└── skills/
    ├── jira-to-spec/
    │   └── SKILL.md
    └── ticket-to-done
         └── SKILL.md
```

---

## Step 4: Run the Full Pipeline

Start a clean session and run it:

```bash
claude
```

```
/ticket-to-done TEA-123
```

Watch the orchestration unfold:

1. **Jira fetch** — Ticket details pulled via MCP
2. **Spec generation** — `/jira-to-spec` structures the requirements
3. **Implementation** — `@implementer` writes the code
4. **E2E testing** — `@e2e-tester` writes tests and runs `npx playwright test`
5. **Transition** — Ticket moves to Done (or stops if tests fail)

---

## Step 5: Review What Happened

Check each layer worked:

| Layer | What to verify |
|-------|---------------|
| MCP | Ticket was fetched and transitioned via Jira tools |
| Skill | `/jira-to-spec` produced a clean spec from the ticket |
| Agents | `@implementer` wrote code, `@e2e-tester` wrote + ran tests |
| Skill | `/ticket-to-done` orchestrated the full sequence |

---

## Workshop Recap

| Module | What You Learned |
|--------|-----------------|
| 01 | Permission modes and allow/deny rules |
| 02 | Hooks for automated responses to events |
| 03 | Custom agents with deterministic and probabilistic invocation |
| 04 | Worktrees and parallel execution patterns |
| 05 | End-to-end orchestration: Jira → implement → e2e → Done |

## What You Built

```
.claude/
├── agents/
│   ├── implementer.md          # Implements features from specs
│   └── e2e-tester.md           # Writes + runs Playwright e2e tests
├── skills/
│   ├── craft/                  # Meta-skill for creating resources
│   ├── jira-to-spec/           # Converts Jira tickets to specs
│   ├── ticket-to-done/         # Orchestrates the full pipeline
│   ├── create-jira-mcp/        # Jira MCP setup
│   └── create-playwright-mcp/  # Playwright MCP setup
└── settings.json               # Permissions + hooks
```

The `/craft` skill let you build every piece. The `/ticket-to-done` command ties them into a single automated pipeline — one command, ticket to done.