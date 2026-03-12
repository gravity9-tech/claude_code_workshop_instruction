# Workshop 09: Meta Skills & Orchestrator Skills

**Duration: ~20 minutes**

## What You'll Learn

- What a meta skill is — a skill that creates other skills or agents
- How to use the `/craft` meta skill to generate new skills
- Building four lifecycle skills: `/create-ticket`, `/expand-ticket`, `/implement-ticket`, `/qa-ticket`
- Chaining them into a `/dev-workflow` orchestrator skill that defines a sequential workflow

---

## The Problem: Manual Dev Lifecycle Steps

Running the development lifecycle manually — creating tickets, breaking them into subtasks, implementing code, and testing — requires copying ticket keys between steps, remembering the order, and context-switching between tools. Every handoff is a chance for something to fall through the cracks.

```
┌──────────────────┐  ┌───────────────────────┐  ┌──────────────────┐
│  Vague Tickets   │  │  Manual Breakdown     │  │  No Automated    │
│                  │  │                       │  │  Testing         │
│ "Add search" —   │  │ Dev and QA tasks      │  │ QA discovers     │
│  but no BDD      │  │ created ad hoc,       │  │ issues late.     │
│  acceptance      │  │ inconsistent scope,   │  │ No Playwright    │
│  criteria, no    │  │ missing coverage.     │  │ tests tied to    │
│  testable spec.  │  │                       │  │ acceptance       │
│                  │  │                       │  │ criteria.        │
└──────────────────┘  └───────────────────────┘  └──────────────────┘
```

---

## The Solution: Four Skills, One Automated Dev Lifecycle

Each skill handles one phase of the workflow, making them composable and reusable.

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  1. create-     │     │  2. expand-     │     │  3. implement-  │     │  4. qa-         │
│     ticket      │ ──► │     ticket      │ ──► │     ticket      │ ──► │     ticket      │
│                 │     │                 │     │                 │     │                 │
│ Create ticket   │     │ Add Dev & QA    │     │ Implement Dev   │     │ Test QA tasks   │
│ with BDD desc   │     │ subtasks        │     │ subtasks → Done │     │ with Playwright │
└─────────────────┘     └─────────────────┘     └─────────────────┘     └─────────────────┘

  Orchestrated by: /dev-workflow
┌────────────────┬────────────────┬─────────────────┬───────────────┐
│ /create-ticket │ /expand-ticket │/implement-ticket│  /qa-ticket   │
└────────────────┴────────────────┴─────────────────┴───────────────┘
```

| Aspect | create-ticket | expand-ticket | implement-ticket | qa-ticket |
|--------|--------------|---------------|------------------|-----------|
| **Role** | Product Owner | Scrum Master | Developer | QE / SDET |
| **Input** | Feature description | Ticket key | Ticket key | Ticket key |
| **Output** | Jira ticket with BDD description | DEV and QA subtasks | Code implemented, DEV tasks Done | Tests run, QA tasks Done |

---

## Meta Skills vs Orchestrator Skills

These are two different patterns for composing skills:

**Meta skill** — a skill that **creates** other skills or agents. It doesn't perform domain work itself; it generates the tools others will use. `/craft` is a meta skill: you describe what you need, and it produces a well-structured `SKILL.md` or agent definition.

**Orchestrator skill** — a skill that **chains** other skills into a sequential workflow. It doesn't create anything new; it defines the order and data flow between existing skills. `/dev-workflow` is an orchestrator: it calls `/create-ticket` → `/expand-ticket` → `/implement-ticket` → `/qa-ticket` in sequence.

```
┌──────────────────────────────────────────────────────────────┐
│  Meta Skill (/craft)          Orchestrator (/dev-workflow)    │
│                                                              │
│  Input: description      →    Input: feature description     │
│  Output: new SKILL.md         Output: tested, deployed code  │
│                                                              │
│  "Create a skill that..."     "Run /create-ticket, then      │
│                                 /expand-ticket, then         │
│                                 /implement-ticket, then      │
│                                 /qa-ticket in sequence"      │
│                                                              │
│  Creates tools                 Uses tools                    │
└──────────────────────────────────────────────────────────────┘
```

In this module, you'll use the **meta skill** (`/craft`) to generate four lifecycle skills, then write an **orchestrator skill** (`/dev-workflow`) to chain them into a workflow.

---

## Using `/craft` — The Meta Skill

The project already has `/craft` (in `.claude/skills/craft/`) — a meta skill that generates well-structured skills or agents from a description. Instead of writing `SKILL.md` files by hand, you describe what you want and `/craft` produces it.

```
/craft skill <description of what the skill should do>
```

`/craft` will:
1. Parse your description to extract purpose, triggers, and scope
2. Research best practices relevant to the skill's domain
3. Select only the tools the skill needs
4. Generate the `SKILL.md` with proper frontmatter and instructions
5. Save it to `.claude/skills/<name>/SKILL.md`

---

## Task 1: Create the Four Lifecycle Skills with `/craft`

Use `/craft` to generate each of the four lifecycle skills. Review and adjust the output after each one.

### Step 1: Create `/create-ticket`

```
/craft skill create-ticket — Creates a Jira ticket based on a
feature description.

The skill should:
- Create a Jira ticket based on a feature description from $ARGUMENTS
- Check for duplicate tickets before creating
- Determine the issue type (Bug, Story, or Task) based on context
- Write descriptions using BDD format with:
  - Summary of the feature
  - Acceptance criteria in Given/When/Then format
  - Any technical notes if relevant
- Ask the user which Jira project to use if not specified
- Return the ticket key and URL when done

The skill should be model-invocable
(disable-model-invocation: false) with
argument-hint: <feature-description>.
```

Review the generated `SKILL.md`. Verify it:
- Has `disable-model-invocation: false` in frontmatter
- Includes `$ARGUMENTS` for the feature description
- Checks for duplicate tickets before creating
- Writes BDD-style acceptance criteria with Given/When/Then
- Returns the ticket key and URL

### Step 2: Create `/expand-ticket`

```
/craft skill expand-ticket — Takes an existing Jira ticket and
breaks it down into Dev and QA subtasks. Takes a ticket key as
$ARGUMENTS.

The skill should:
- Take a Jira ticket key as input from $ARGUMENTS
- Read the ticket's description and acceptance criteria
- Create subtasks organized into two categories:

  DEV SUBTASKS (implementation work):
  - Break down the implementation into logical coding tasks
  - Each subtask should be a discrete, implementable unit
  - Prefix with "[DEV]" in the summary

  QA SUBTASKS (testing work):
  - Create test tasks based on the acceptance criteria
  - Each Given/When/Then scenario should have a corresponding
    QA task
  - Prefix with "[QA]" in the summary
  - Include test approach in the description

- Link all subtasks to the parent ticket
- Report the created subtask keys when done

The skill should be model-invocable
(disable-model-invocation: false) with
argument-hint: <ticket-key>.
```

Review the generated `SKILL.md`. Verify it:
- Reads the parent ticket first
- Creates both DEV and QA subtasks with proper prefixes
- Uses proper Jira subtask creation
- Links subtasks to the parent ticket

### Step 3: Create `/implement-ticket`

```
/craft skill implement-ticket — Implements the DEV subtasks of
a Jira ticket and moves them to Done. Takes a ticket key as
$ARGUMENTS (parent ticket).

The skill should:
- Take a Jira ticket key as input from $ARGUMENTS (parent ticket)
- Find all [DEV] subtasks linked to that ticket
- For each DEV subtask:
  1. Read the subtask description
  2. Implement the code changes described
  3. Run relevant tests to verify the changes work
  4. Transition the subtask to "Done" status
  5. Add a comment summarizing what was implemented

- Work through subtasks sequentially
- Commit changes with meaningful messages referencing the
  subtask key
- Report progress as each subtask is completed
- Skip subtasks that are already Done

The skill should be model-invocable
(disable-model-invocation: false) with
argument-hint: <ticket-key>.
```

Review the generated `SKILL.md`. Verify it:
- Filters for [DEV] subtasks only
- Implements code changes based on subtask descriptions
- Transitions issues to Done
- Commits with meaningful messages referencing the subtask key

### Step 4: Create `/qa-ticket`

```
/craft skill qa-ticket — Tests the QA subtasks of a Jira ticket
using Playwright and moves them to Done. Takes a ticket key as
$ARGUMENTS (parent ticket).

The skill should:
- Take a Jira ticket key as input from $ARGUMENTS (parent ticket)
- Find all [QA] subtasks linked to that ticket
- For each QA subtask:
  1. Read the subtask description for test requirements
  2. Write or update Playwright tests based on the acceptance
     criteria
  3. Run the Playwright tests
  4. If tests pass:
     - Transition the subtask to "Done"
     - Add a comment with test results
  5. If tests fail:
     - Add a comment describing the failure
     - Leave the subtask in current status

- Use the Playwright MCP for browser automation
- Report overall test results when complete
- Include screenshots for failed tests when possible

The skill should be model-invocable
(disable-model-invocation: false) with
argument-hint: <ticket-key>.
```

Review the generated `SKILL.md`. Verify it:
- Filters for [QA] subtasks only
- Uses Playwright MCP tools for browser automation
- Handles pass/fail scenarios appropriately
- Adds comments with test results to Jira

---

## Task 2: Create the `/dev-workflow` Orchestrator Skill

Now create the orchestrator skill that chains all four together. This one you'll write by hand to understand the orchestration pattern.

```bash
mkdir -p .claude/skills/dev-workflow
```

Create `.claude/skills/dev-workflow/SKILL.md`:

````yaml
---
name: dev-workflow
description: Run the full development lifecycle — create ticket, expand into subtasks, implement DEV tasks, test QA tasks with Playwright. Use when a feature needs to go through the complete dev workflow.
disable-model-invocation: true
argument-hint: <feature description in project PROJECT_KEY>
---

# Dev Workflow — Full Lifecycle Pipeline

Run the complete development lifecycle for a feature, chaining
four skills in sequence. Each skill builds on the output of the
previous one. The ticket key from step 1 is passed to every
subsequent step.

## Input

`$ARGUMENTS` — a description of the feature to implement,
including the Jira project key.

## Pipeline

### Step 1: Create the Ticket

Run the create-ticket skill with the feature description:

```
/create-ticket $ARGUMENTS
```

This creates a Jira ticket with a BDD-style description including
acceptance criteria in Given/When/Then format.

Capture the created ticket key (e.g., PROJECT-123).
Stop and report if ticket creation fails.

### Step 2: Expand into Subtasks

Run the expand-ticket skill with the ticket key:

```
/expand-ticket <ticket-key>
```

This breaks the ticket into [DEV] subtasks (implementation work)
and [QA] subtasks (testing work), all linked to the parent ticket.

Capture the created subtask keys.

### Step 3: Implement DEV Subtasks

Run the implement-ticket skill with the ticket key:

```
/implement-ticket <ticket-key>
```

This finds all [DEV] subtasks, implements the code changes,
runs tests to verify, transitions each to Done, and commits
with meaningful messages referencing the subtask key.

Capture progress updates.

### Step 4: Test QA Subtasks

Run the qa-ticket skill with the ticket key:

```
/qa-ticket <ticket-key>
```

This finds all [QA] subtasks, writes and runs Playwright tests
based on the acceptance criteria, transitions passing subtasks
to Done, and adds comments with test results.

Capture test results.

### Step 5: Summary

After all four skills complete, produce a final report:

1. The ticket key and URL
2. Number of DEV subtasks completed
3. Number of QA subtasks passed/failed
4. Overall status
5. Any subtasks that failed or were skipped

Continue through remaining phases even if some subtasks fail.
````

---

## Task 3: Test `/dev-workflow` on the Tea Store

Run the full pipeline on a realistic feature for the Tea Store codebase:

```
/dev-workflow Show a "Customize" button on product cards for
customizable products. When clicked, open a customization modal
that lets users configure options (package size, category-specific
choices, gift note) in a 4-step wizard, see a real-time price
breakdown, and add the customized product to their cart.
Use project PROJECT_KEY
```

(Replace `PROJECT_KEY` with your actual Jira project key)

Watch the pipeline execute:

1. **`/create-ticket`** creates a Jira ticket with BDD acceptance criteria — checks for duplicates, determines issue type, writes Given/When/Then scenarios for the customization feature (e.g., "Given a product with `customizable: true`, When the user clicks the Customize button, Then the customization modal opens with category-specific options").

2. **`/expand-ticket`** breaks the ticket into subtasks — [DEV] subtasks for adding the Customize button to `ProductCard.tsx`, building the `CustomizationModal.tsx` with 4-step wizard, creating the `/api/customization-config/{category}` endpoint, wiring up price calculation in `customizationService.ts`, and integrating customized items into `CartContext.tsx`. [QA] subtasks for each acceptance criterion.

3. **`/implement-ticket`** works through DEV subtasks sequentially — implements code changes across backend (`customization_config.py`, `routes.py`, `models.py`) and frontend (`CustomizationModal.tsx`, `ProductCard.tsx`, `HomePage.tsx`), runs tests, transitions each to Done, and commits with messages referencing the subtask key.

4. **`/qa-ticket`** works through QA subtasks — writes Playwright tests for the customization flow (opening the modal, selecting options across wizard steps, verifying price breakdown, adding customized product to cart), runs them against the application, transitions passing tests to Done, and adds result comments.

After completion, check your Jira project and verify:
- The parent ticket has a BDD description with Given/When/Then ACs
- [DEV] subtasks are transitioned to Done with implementation comments
- [QA] subtasks have test result comments (pass or fail)
- Code commits reference the relevant subtask keys

---

## Workflow Comparison

| Aspect | `/create-ticket` | `/expand-ticket` | `/implement-ticket` | `/qa-ticket` |
|--------|------------------|-------------------|----------------------|---------------|
| **Role** | Product Owner | Scrum Master | Developer | QE / SDET |
| **Input** | Feature description | Ticket key | Ticket key | Ticket key |
| **Output** | Jira ticket with BDD ACs | DEV + QA subtasks | Code implemented, DEV tasks Done | Playwright tests, QA tasks Done |

And the orchestrator:

| Aspect | `/dev-workflow` |
|--------|-----------------|
| **Role** | Anyone — triggers the full pipeline |
| **Input** | Feature description + project key |
| **Output** | Ticket created, subtasks expanded, code implemented, tests run |

---

## Skill Interaction Diagram

```
                              ┌──────────────┐
                              │   Jira MCP   │  <- Tool (capability layer)
                              └──────┬───────┘
                                     │
          ┌──────────┬───────────────┼───────────────┐
          ▼          ▼               ▼               ▼
   ┌────────────┐ ┌────────────┐ ┌─────────────┐ ┌─────────┐
   │  create-   │ │  expand-   │ │ implement-  │ │   qa-   │  <- Skills
   │  ticket    │ │  ticket    │ │ ticket      │ │ ticket  │    (knowledge
   │            │ │            │ │             │ │         │     layer)
   └─────┬──────┘ └─────┬──────┘ └──────┬──────┘ └────┬────┘
         │              │               │              │
         └──────────────┼───────────────┼──────────────┘
                        ▼               ▼
               ┌─────────────────────────────┐
               │      /dev-workflow          │  <- Orchestrator skill
               └─────────────────────────────┘
```

---

## Key Takeaways

- **Meta skills** (like `/craft`) create other skills or agents — they generate the tools your team will use
- **Orchestrator skills** (like `/dev-workflow`) chain existing skills into sequential workflows — they define the process, not the tools
- **`/craft`** accelerates skill creation — describe what you need and it generates a well-structured `SKILL.md`
- **Composable skills** — each skill handles one phase, making them independently reusable
- **BDD-driven workflow** — acceptance criteria flows from ticket creation through to Playwright tests
- **The orchestrator pattern** (`/dev-workflow` calling `/create-ticket` → `/expand-ticket` → `/implement-ticket` → `/qa-ticket`) keeps each skill focused while the orchestrator handles sequencing and data flow

---

Continue to: [10_summary_exercises.md](./10_summary_exercises.md)
