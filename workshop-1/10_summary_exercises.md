# Workshop Summary & Exercises

## What We Covered

| Module | Key Takeaway |
|--------|-------------|
| 00 — Setup | Project scaffolding, dependency installation, verifying Claude Code is ready |
| 01 — Context Window | The ~200K token window is your most valuable resource — every file read, command output, and message consumes it, and performance degrades as it fills |
| 02 — Token Management | `/clear` between unrelated tasks, `/compact` to summarize mid-task, `/rewind` to cleanly undo failed attempts, and scope prompts to avoid unnecessary reads |
| 03 — Core Workflows | Plan mode for safe exploration before implementation, session management (`-c`, `-r`, `/rename`), checkpoints, and the Explore → Plan → Implement pattern |
| 04 — CLAUDE.md & Memory | Persistent project instructions via `CLAUDE.md`, auto memory for cross-session learning, and scoped rules in `.claude/rules/` for file-type-specific guidance |
| 05 — Prompting | Structure prompts with Task/Context/Requirements/Success Criteria, use `@` file references, provide verification criteria, and break complex tasks into parallel focused sessions |
| 06 — MCP Servers | Local MCP servers (Playwright for browser automation) and remote MCP servers (Atlassian/Jira via OAuth), managed with `/mcp` and scoped with `--scope project` for team sharing |
| 07 — Custom Skills | Markdown-based workflow templates in `.claude/skills/`, using `$ARGUMENTS` for dynamic input, `disable-model-invocation: true` for side-effect workflows, and combining skills with MCP for end-to-end automation |
| 08 — Bundled Skills | Built-in prompt-based skills (`/simplify`, `/batch`, `/debug`, `/loop`, `/claude-api`) that spawn parallel agents and use git worktrees — no setup required |
| 09 — Meta & Orchestrator Skills | Meta skills like `/craft` create other skills and agents; orchestrator skills like `/dev-workflow` chain existing skills (`/create-ticket` → `/expand-ticket` → `/implement-ticket` → `/qa-ticket`) into sequential workflows that automate the full dev lifecycle |

---

## Hands-On Exercises

Apply what you learned to the **Tea Store** codebase (`claude_code_workshop/`). Each exercise builds on workshop concepts and targets a real-world scenario.

---

### Exercise 1: Context-Aware Code Investigation

**Concepts:** Context window management, scoped prompting, plan mode

Using plan mode, investigate how the product customization pricing works across the stack. Start from `backend/app/customization_config.py`, trace through `backend/app/api/routes.py`, and into the frontend service layer at `frontend/src/services/customizationService.ts`.

**Your task:**
1. Ask Claude to trace the full customization pricing flow — from backend config to API response to frontend rendering
2. Check `/context` after the investigation and note how much of the window you consumed
3. Use `/compact` with a focused summary directive before moving on

**Success criteria:** You can explain how a customization option's price is calculated and displayed, and your context usage stays under 30%.

---

### Exercise 2: CLAUDE.md and Scoped Rules for the Tea Store

**Concepts:** CLAUDE.md, `.claude/rules/`, auto memory

The Tea Store has no `CLAUDE.md` yet. Generate one and then create scoped rules that enforce backend and frontend conventions.

**Your task:**
1. Run `/init` in the `claude_code_workshop/` directory and review the generated `CLAUDE.md`
2. Refine it to under 50 lines — remove anything Claude can infer from code
3. Create `.claude/rules/test-conventions.md` scoped to `backend/tests/**/*.py` enforcing: use `pytest` fixtures over setup/teardown, use `httpx.AsyncClient` with the FastAPI `TestClient` pattern, assert on both status codes and response body structure, name test functions as `test_<action>_<scenario>` (e.g., `test_get_products_filters_by_category`)
4. Create `.claude/rules/frontend-services.md` scoped to `frontend/src/services/**/*.ts` enforcing: all API calls go through the shared `api.ts` client, return typed responses using interfaces from `types/`, include error handling that surfaces user-friendly messages, export named functions (no default exports)
5. Verify by starting a new session and asking Claude to write a test for a new endpoint and a new frontend service — confirm it follows your rules without prompting

---

### Exercise 3: Structured Prompting for a Cross-Stack Feature

**Concepts:** Prompt structure (Task/Context/Requirements/Success Criteria), `@` references, verification

Write a single, well-structured prompt that asks Claude to add a "sort by price" option to the product listing. Use the four-part prompt structure from Module 05.

**Your task:**

Write a prompt that includes:
- **Task:** Add ascending/descending price sort to the products page
- **Context:** Reference `@backend/app/api/routes.py`, `@frontend/src/components/features/home/FilterSection.tsx`, and `@frontend/src/types/filter.ts`
- **Requirements:** New `sort` query parameter on `GET /api/products` accepting `price_asc` and `price_desc`, a sort dropdown in `FilterSection`, and the "Clear All Filters" button resets sort to default
- **Success criteria:** Existing backend tests pass (`cd backend && python -m pytest`), new test covers the sort parameter, frontend compiles without errors

Compare the result against a vague prompt like "add sorting to the products page" — note the difference in accuracy and number of correction rounds.

---

### Exercise 4: Build a `/review-pr` Skill

**Concepts:** Skills, `$ARGUMENTS`, MCP integration, session management

Create a custom skill that automates pull request review by combining git diff analysis with project conventions.

**Your task:**
1. Create `.claude/skills/review-pr/SKILL.md` with:
   - `disable-model-invocation: true` and `argument-hint: <PR-NUMBER-OR-BRANCH>`
   - Steps: fetch the diff (`git diff main...$ARGUMENTS`), check for violations of CLAUDE.md conventions, verify test coverage for changed files, verify no secrets or `.env` values in the diff, and produce a structured review summary (changes, concerns, suggestions)
2. Test it by creating a feature branch, making a small change (e.g., add a comment to `backend/app/main.py`), committing, and running `/review-pr <your-branch>`
3. Iterate on the skill instructions until the review output is actionable and concise
4. Name your session (`/rename skill-development`) so you can resume later with `claude -r skill-development`

**Success criteria:** The skill produces a review with categorized findings (style, logic, security, test coverage) and references specific file paths and line numbers.

---

### Exercise 5: Build a `/generate-diagram` Skill

**Concepts:** Skills, `$ARGUMENTS`, multi-parameter input, codebase exploration

Create a custom skill that generates architectural diagrams in ASCII syntax based on a description and saves them to a specified file.

**Your task:**
1. Create `.claude/skills/generate-diagram/SKILL.md` with:
   - `disable-model-invocation: true` and `argument-hint: <description> --output <filename>`
   - Parse `$ARGUMENTS` to extract the diagram description and the output filename (e.g., `/generate-diagram Data flow from cart to checkout --output docs/cart-flow.md`)
   - Steps: explore the codebase to understand the components relevant to the description, generate a ASCII diagram (flowchart, sequence, or component — whichever best fits), wrap it in a markdown code block with a title and brief legend, and write the result to the specified output file
2. Test by running: `/generate-diagram Request lifecycle from frontend service layer through API routes to mock data --output docs/request-lifecycle.md`
3. Run it again for a different view: `/generate-diagram Component hierarchy of the React frontend --output docs/component-tree.md`
4. Review both outputs — the diagrams should reflect actual file names and module relationships from the Tea Store, not generic placeholders

**Success criteria:** Each generated file contains a valid ASCII diagram that accurately maps to the Tea Store codebase structure, uses real file/module names, and renders correctly when previewed in any ASCII-compatible viewer.
