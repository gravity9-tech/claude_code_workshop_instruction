# Workshop 08: Skills

**Duration: ~15 minutes**

## What You'll Learn

- What skills are and how they differ from MCP tools
- How to create a custom skill with `SKILL.md`
- Using `$ARGUMENTS` for dynamic input
- Building a `/implement-ticket` skill that integrates with Jira

---

## Tools vs Skills

In the previous module, you connected Jira MCP which gave Claude **tools** like `jira_search` and `jira_create_issue`. Tools are single operations.

**Skills** are markdown files that teach Claude *how* to use tools effectively for a specific workflow.

| | MCP Tools | Skills |
|---|-----------|--------|
| **What they are** | API connections | Markdown instructions |
| **What they provide** | Capabilities (actions) | Knowledge (how-to) |
| **Example** | `jira_get_issue` | `/implement-ticket` |
| **Scope** | Single operation | Multi-step workflow |

**Key insight:** MCP gives Claude the **ability** to read Jira issues. A skill teaches Claude the **process** for fixing one.

---

## Skill Structure

Every skill is a folder with a `SKILL.md` file:

```
.claude/skills/
└── my-skill/
    └── SKILL.md
```

`SKILL.md` has two parts:

```yaml
---
name: my-skill
description: What this does. Use when...
---

# Instructions

Steps Claude follows when this skill is active.
```

- **Frontmatter** (between `---`) — metadata Claude uses to decide when to load it
- **Body** — instructions Claude follows

---

## Where Skills Live

| Location | Path | Scope |
|----------|------|-------|
| Personal | `~/.claude/skills/<name>/SKILL.md` | All your projects |
| Project | `.claude/skills/<name>/SKILL.md` | Shared with team via git |

---

## Task 1: Create a Simple Skill

Create a skill that standardizes how Claude writes commit messages:

```bash
mkdir -p .claude/skills/commit-style
```

Create `.claude/skills/commit-style/SKILL.md`:

```yaml
---
name: commit-style
description: Commit message standards. Use when creating git commits.
---

When writing commit messages, follow these rules:

1. Use conventional commit format: type(scope): description
2. Types: feat, fix, docs, style, refactor, test, chore
3. Keep the subject line under 72 characters
4. Use imperative mood ("add feature" not "added feature")

Examples:
- feat(auth): add OAuth2 login flow
- fix(api): handle null response from user endpoint
- docs(readme): update installation instructions
```

Now `/clear` and ask Claude to commit something. It should follow your commit style automatically.

---

## Task 2: Build the `/implement-ticket` Skill

This is the skill that ties everything together. It reads a Jira ticket via MCP and guides Claude through fixing it.

```bash
mkdir -p .claude/skills/implement-ticket
```

Create `.claude/skills/implement-ticket/SKILL.md`:

```yaml
---
name: implement-ticket
description: Implement a Jira ticket end-to-end
disable-model-invocation: true
argument-hint: <JIRA-TICKET-ID>
---

# Implement Ticket Workflow

Implement the Jira ticket: $ARGUMENTS

## Steps

1. **Read the ticket**: Use the Atlassian MCP to fetch the issue details for $ARGUMENTS. Understand the description, acceptance criteria, and any comments.

2. **Explore the codebase**: Identify which files are relevant to the issue. Read them to understand the current behavior.

3. **Plan the fix**: Before writing code, explain what needs to change and why.

4. **Implement**: Make the code changes. Follow the project's coding conventions.

5. **Test**: Run existing tests to make sure nothing is broken. Write new tests if the fix introduces new behavior.

6. **Commit**: Create a commit following the project's commit conventions. Reference the ticket ID in the commit message.

7. **Summary**: Report what was changed, which files were modified, and confirm tests pass.
```

Note the key pieces:
- **`disable-model-invocation: true`** — only you can trigger this (prevents Claude from auto-running it)
- **`argument-hint`** — shows `<JIRA-TICKET-ID>` in the autocomplete menu
- **`$ARGUMENTS`** — gets replaced with whatever you type after `/implement-ticket`

---

## Task 3: Test `/implement-ticket`

First, create a Jira ticket in your project with the following details:

**Title:** Add text search filter by tea name to the homepage filter section

**Description:**

> Inside the Tea Shop repository, as a customer, I want to search for teas by name so that I can quickly find a specific product without browsing the full catalogue.
>
> **Context**
>
> The homepage has a filter section (FilterSection component) with dropdowns for Tea Type, Price Range, and Origin. There is currently no way to search by product name.
>
> - Frontend filter component: `frontend/src/components/features/home/FilterSection.tsx`
> - Filter types: `frontend/src/types/filter.ts` (ProductFilters interface)
> - Product service: `frontend/src/services/productService.ts`
> - Backend API: `backend/app/api/routes.py` (GET /api/products endpoint)
> - Product model: `backend/app/models.py`
>
> **Requirements**
>
> - Add a text input field to the FilterSection component, placed before the existing Tea Type dropdown
> - Use Playwright MCP server to test the functionality
> - The field should have placeholder text: "Search by tea name..."
> - Filter products where the name contains the search text (case-insensitive)
> - Add a new optional query parameter `name` to the GET /api/products endpoint
> - Update the ProductFilters type to include a `name: string | null` field
> - Filtering should work in combination with existing filters (category, price, origin)
> - Clear All Filters button should also clear the search text
>
> **Acceptance Criteria**
>
> - [ ] Text input appears in the filter section above the Tea Type dropdown
> - [ ] Typing "Dragon" shows only products with "Dragon" in the name
> - [ ] Search works alongside other filters (e.g., name + category)
> - [ ] Clear All Filters resets the search field
> - [ ] Backend supports `name` query parameter on GET /api/products
> - [ ] Existing tests still pass
> - [ ] New tests cover the name filter on both frontend and backend
> - [ ] Using Playwright MCP Server the e2e tests pass for the new search filter feature

Once the ticket is created, copy the ticket ID and run:

```
/implement-ticket PROJECT-123
```

Replace `PROJECT-123` with your actual ticket ID. Watch Claude:

1. Fetch the ticket from Jira via MCP
2. Read relevant code files
3. Explain its plan
4. Implement the fix
5. Run tests
6. Commit with the ticket reference

---

## Skill Invocation Modes

| Frontmatter | Who can invoke | Use for |
|-------------|---------------|---------|
| (default) | You + Claude | Reference knowledge (conventions, patterns) |
| `disable-model-invocation: true` | Only you | Workflows with side effects (commits, deploys) |
| `user-invocable: false` | Only Claude | Background knowledge Claude applies automatically |

Use `disable-model-invocation: true` for anything that **does something** — commits, PRs, deployments. You don't want Claude deciding to deploy because the code looks ready.

---

## Key Takeaways

- **Skills** teach Claude workflows; **MCP tools** provide capabilities
- `$ARGUMENTS` makes skills dynamic — pass ticket IDs, file names, etc.
- Use **`disable-model-invocation: true`** for skills with side effects
- Skills + MCP together = powerful automation (e.g., `/implement-ticket` + Jira MCP)

---

Continue to: [08_bundled_skills.md](./08_bundled_skills.md)
