# Workshop 05: Prompting Best Practices

**Duration: ~10 minutes**

## What You'll Learn

- How to write prompts that get better results on the first try
- Using `@` references, images, and piped data
- Giving Claude verification criteria

---

## The Anatomy of a Good Prompt

A well-structured prompt has four parts:

```
┌─────────────────────────────────────────────────────────────────┐
│                     Effective Prompt                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. TASK          What you want Claude to do (1-2 sentences)    │
│                                                                 │
│  2. CONTEXT       Tech stack, relevant files, existing patterns │
│                                                                 │
│  3. REQUIREMENTS  Specific deliverables and constraints         │
│                                                                 │
│  4. SUCCESS       How Claude verifies the work is done          │
│     CRITERIA                                                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

- **Task** — State clearly what needs to happen, in one or two sentences.
- **Context** — Point Claude to the right files, tech stack, and patterns already in use.
- **Requirements** — List the specific deliverables, edge cases, and constraints.
- **Success Criteria** — Define how to verify the work is complete (e.g., tests pass, endpoint returns expected data).

---

## Good vs. Bad Prompts — Tea Store Examples

Let's see the difference with real examples from the workshop project.

### Example 1: Adding a New Feature

**Bad:**

```
Add a product reviews feature to the site.
```

Why it fails: No technical context, no data model guidance, no success criteria, no reference patterns.

**Good:**

```
Add a product reviews feature to the Tea Store.

CONTEXT: Backend is FastAPI (see backend/app/api/routes.py for route patterns).
Frontend is React/TypeScript (see frontend/src/components/shared/ProductCard.tsx
for component patterns). Product model is in backend/app/models.py.

REQUIREMENTS:
- New Review Pydantic model with fields: id, product_id, rating (1-5),
  comment (max 500 chars), author_name, created_at
- New endpoints: POST /api/products/{product_id}/reviews and
  GET /api/products/{product_id}/reviews
- Store reviews in-memory (same pattern as mock_data.py)
- Frontend: add a reviews section below the product grid on HomePage,
  showing average rating and review count per product

SUCCESS CRITERIA:
- Existing tests pass: cd backend && python -m pytest
- New tests for both review endpoints (create and list)
- No lint errors: cd backend && flake8
```

---

## The #1 Rule: Give Claude a Way to Verify

Claude performs dramatically better when it can **check its own work**. Without verification, you become the only feedback loop.

| Without verification | With verification |
|---------------------|-------------------|
| "Add email validation" | "Add email validation. Test cases: user@example.com → true, invalid → false, user@.com → false. Run the tests after." |
| "Fix the build" | "The build fails with this error: [paste error]. Fix it and verify the build succeeds." |
| "Make the dashboard look better" | "Implement this design [paste screenshot]. Take a screenshot and compare." |

---

## Be Specific, Not Vague

Every vague prompt costs you tokens in corrections. Specific prompts get it right the first time.

| Vague (wastes tokens) | Specific (saves tokens) |
|----------------------|------------------------|
| "Add tests for foo.py" | "Write a test for foo.py covering the edge case where the user is logged out. Avoid mocks." |
| "Fix the login bug" | "Login fails after session timeout. Check the auth flow in src/auth/, especially token refresh." |
| "Add a calendar widget" | "Look at how HotDogWidget.php is implemented. Follow that pattern to add a calendar widget." |

---

## Reference Context Directly

### `@` mentions for files

Instead of describing where code lives, reference it:

```
Explain what @frontend/src/productService.ts does
```

Claude reads the file and includes it in context. This is more token-efficient than asking Claude to search for it.

### Paste images and screenshots

Copy/paste or drag images directly into the prompt. Useful for:
- UI bugs ("fix this layout issue" + screenshot)
- Design implementation ("implement this mockup" + design image)
- Error screenshots

### Pipe data in

```bash
cat error.log | claude -p "What's causing these errors?"
```

```bash
git diff main | claude -p "Review these changes for security issues"
```

---

## Task 1: Practice Specific Prompting

Try these two approaches and compare the results:

**Approach A (vague):**
```
Tell me about the project structure
```

**Approach B (specific):**
```
Read the top-level files and list: 1) the main entry point, 2) where tests live, 3) the build command from package.json
```

Notice how Approach B gives you exactly what you need with fewer tokens consumed.

---

## Task 2: Use `@` References

Pick a file in your project and ask about it using `@`:

```
What edge cases does @tests/test_customization_api.py handle?
```

Then try referencing multiple files:

```
Compare the error handling in @../frontend/src/services/customizationService.ts and @../frontend/src/services/productService.ts 
```

---

## Task 3: Give Verification Criteria

Ask Claude to implement something with an explicit check:

```
Add a function to src/utils/ that converts a string to kebab-case.
Test cases: "Hello World" → "hello-world", "camelCase" → "camel-case",
"already-kebab" → "already-kebab". Write the tests and run them.
```

Watch how Claude implements, runs the tests, and fixes any failures — all without your intervention.

---

## Prompting Patterns That Save Tokens

### Point to existing patterns
```
Look at how productService.ts is implemented. Follow the same pattern to create a reviewService.ts.
```

### Ask Claude to interview you
```
I want to add discount codes to the cart. Interview me about the requirements
before implementing anything.
```

Claude asks about edge cases, preferences, and tradeoffs you haven't considered. Better plan = fewer corrections = fewer wasted tokens.

### Scope investigations
```
# Bad — reads everything
Explain the architecture

# Good — reads what matters
How does product filtering work? Check backend/app/api/routes.py
```

---

## Breaking Down Complex Tasks

Large tasks should never be a single session. Break them into smaller, well-scoped sessions and run them in parallel.

### The Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│            Complex Task: JS → TypeScript Migration              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ❌ ONE BIG SESSION                                             │
│  "Convert the whole repo to TypeScript"                         │
│  → Vague, overwhelming, high failure rate                       │
│                                                                 │
│  ✅ MULTIPLE FOCUSED SESSIONS (in parallel)                     │
│                                                                 │
│  Session 1 (Planning)                                           │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ "Plan a phased migration. List all files that need      │    │
│  │  converting. Identify shared types and interfaces       │    │
│  │  that should be created first. Reference TS migration   │    │
│  │  best practices."                                       │    │
│  └─────────────────────────────────────────────────────────┘    │
│       │                                                         │
│       ▼                                                         │
│  Sessions 2, 3, 4… (Execution — run in parallel)               │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐         │
│  │ "Convert      │ │ "Convert      │ │ "Convert      │         │
│  │  Header       │ │  CartContext  │ │  ProductCard  │         │
│  │  component    │ │  and its      │ │  and its      │         │
│  │  and tests    │ │  tests to TS" │ │  tests to TS" │         │
│  │  to TS"       │ │               │ │               │         │
│  └───────────────┘ └───────────────┘ └───────────────┘         │
│       │                                                         │
│       ▼                                                         │
│  Session N (Testing)                                            │
│  ┌─────────────────────────────────────────────────────────┐    │
│  │ "Review test coverage. List components that need        │    │
│  │  additional tests. Ensure tsc compiles without errors." │    │
│  └─────────────────────────────────────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Why This Works

| Single Large Session | Multiple Focused Sessions |
|---------------------|--------------------------|
| Vague, broad scope | Clear, narrow scope per session |
| High failure rate | High success rate per session |
| Expensive (large context = more Tokens) | Token-efficient (smaller context) |
| One big PR, hard to review | Small PRs, easy to review |
| If it fails, you lose everything | If one fails, the others still succeed |
| Slower (sequential work) | Faster (parallel execution) |

### Tea Store Example: Migrating from Static Mock Data to MongoDB

Instead of one session — "Replace all mock data with a MongoDB database" — break it down:

**Session 1:** "Set up MongoDB connection in backend/app/. Create a database.py module using motor (async MongoDB driver). Add a startup event in backend/app/main.py to connect to MongoDB. Add motor and pymongo to requirements.txt. Run python -m pytest to verify nothing breaks."

**Session 2:** "Migrate the product data from backend/app/mock_data.py to MongoDB. Create a products collection, write a seed script in backend/scripts/seed_db.py to insert the existing mock data, and update backend/app/api/routes.py to query MongoDB instead of importing from mock_data.py. Run python -m pytest to verify."

**Session 3:** "Add a cart collection in MongoDB. Create new endpoints POST /api/cart, GET /api/cart/{user_id}, and DELETE /api/cart/{user_id}/items/{item_id} in backend/app/api/routes.py. Follow the existing route patterns. Add tests for each endpoint. Run python -m pytest to verify."

Three parallel sessions, three focused PRs, three easy reviews.

---

## Key Takeaways

- **Always provide verification** — tests, expected output, screenshots
- **Be specific** — file paths, line numbers, exact scenarios
- **Use `@` references** — more efficient than describing locations
- **Scope your requests** — don't let Claude read everything

---

Continue to: [06_mcp_servers.md](./06_mcp_servers.md)
