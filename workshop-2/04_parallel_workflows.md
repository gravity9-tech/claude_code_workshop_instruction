# Workshop 04: Parallel Workflows

**Duration: ~15 minutes**

## What You'll Learn

- Why parallel work matters with Claude Code
- How git worktrees provide isolated workspaces
- Running two Claude sessions simultaneously on the Tea Store
- Merging parallel work back together

---

## Why Parallel Work?

A single Claude session works sequentially — it finishes one task before starting the next. But your sprint board doesn't have one ticket on it. It has five.

The bottleneck isn't Claude's speed. It's **you waiting** for one session to finish before starting the next.

```
Without worktrees:

  You ──► Claude works on Feature A ──► You wait ──► Claude works on Feature B ──►
          |________ 8 min ________|                  |________ 8 min ________|
          Total: 16+ minutes

With worktrees:

  Terminal 1 ──► Claude works on Feature A ──►
  Terminal 2 ──► Claude works on Feature B ──►
                 |________ 8 min ________|
                 Total: 8 minutes
```

The problem is that two Claude sessions can't edit the same files in the same directory at the same time. If both sessions try to modify `HomePage.tsx`, one will overwrite the other.

**Git worktrees solve this.** Each session gets its own complete copy of the repo, on its own branch.

---

## What Is a Worktree?

A worktree is a **second working directory** for the same git repo. It shares the same `.git` history but has its own files and its own branch.

```
Your repo (main)
├── frontend/
│   └── src/
│       └── components/        ← You're working here
│
├── .claude/worktrees/
│   ├── sort-feature/          ← Worktree 1 (full repo copy, own branch)
│   │   └── frontend/
│   │       └── src/
│   │           └── components/
│   │
│   └── sale-badge/            ← Worktree 2 (full repo copy, own branch)
│       └── frontend/
│           └── src/
│               └── components/
```

Each worktree is a fully independent workspace. Claude can edit files in one without affecting the other.

---

## Creating a Worktree

```bash
# Start Claude in a new worktree
claude -w sort-feature
```

This does three things:
1. Creates a directory at `.claude/worktrees/sort-feature/`
2. Creates a new branch `worktree-sort-feature` from the default remote branch (e.g., `main`)
3. Starts a Claude session inside that isolated directory

When the session ends:

| What happened | What Claude does |
|---------------|-----------------|
| No changes were made | Worktree and branch auto-deleted |
| Changes were made | Prompts you: keep or remove? |

If you choose **keep**, the branch and directory stay for you to merge later. If you choose **remove**, everything is discarded.

---

## The Exercise: Two Features in Parallel

You'll build two frontend features for the Tea Store at the same time. Both touch shared files — `HomePage.tsx` manages product state and passes it to `ProductGrid`, which renders `ProductCard` components. Working on both in the same directory would cause conflicts. Worktrees keep them isolated.

```
                    HomePage.tsx
                   (product state)
                        │
                   ProductGrid.tsx
                   (renders cards)
                        │
                   ProductCard.tsx
                   (single product)
                  /              \
    Feature A:                    Feature B:
    Sort by price                 Sale badge
    (FilterSection +              (ProductCard
     HomePage state)               for teas < $30)
```

---

### Terminal 1: Sort by Price

Open your first terminal in the Tea Store project directory.

**Step 1 — Create the worktree and start Claude:**

```bash
claude -w sort-feature
```

You're now in an isolated copy of the repo on branch `worktree-sort-feature`.

**Step 2 — Give Claude the task:**

```
Add a "Sort by price" dropdown to the Tea Store. Place it next to the
existing filters in FilterSection.tsx. Options should be:
- Default (no sort)
- Price: Low to High
- Price: High to Low

The sort state should live in HomePage.tsx alongside the existing filter
state, and be applied to the products before passing them to ProductGrid.
```

Let Claude work. **Don't wait for it to finish** — open a second terminal.

---

### Terminal 2: Sale Badge

Open a second terminal in the same Tea Store project directory.

**Step 1 — Create another worktree:**

```bash
claude -w sale-badge
```

You're now in a *separate* isolated copy on branch `worktree-sale-badge`.

**Step 2 — Give Claude the task:**

```
Add a "Sale" badge to ProductCard.tsx in the Tea Store. Any tea priced
under $30 should show a small red badge in the top-right corner of the
card that says "Sale". The three teas this applies to are:
- Chamomile Dream ($22)
- Peppermint Frost ($25)
- Earl Grey Classic ($28)

Use Tailwind CSS for styling. The badge should be a small rounded pill
with white text on a red background.
```

Both Claude sessions are now working simultaneously, each in their own worktree, on their own branch. Neither can see or interfere with the other's changes.

---

### Merging the Results

When both sessions finish, each will prompt you to keep or remove the worktree. **Choose keep** for both.

Now, back in your main terminal (your original repo directory):

**Step 1 — See what branches were created:**

```bash
git branch | grep worktree
```

You should see:
```
  worktree-sale-badge
  worktree-sort-feature
```

**Step 2 — Commit changes in each branch (if not already committed):**

The worktree sessions may have left uncommitted changes. Switch to each branch and commit:

```bash
git checkout worktree-sort-feature
git add .
git commit -m "feat: add sort by price feature"

git checkout worktree-sale-badge
git add .
git commit -m "feat: add sale badge to discounted products"
```

**Step 3 — Switch back to main and merge the first feature:**

```bash
git checkout main
git merge worktree-sort-feature
```

This should merge cleanly.

**Step 4 — Merge the second feature:**

```bash
git merge worktree-sale-badge
```

If both features touched `HomePage.tsx` or `ProductCard.tsx`, you may get a **merge conflict**. This is expected and is part of the lesson — parallel work sometimes needs reconciliation.

If you get a conflict, open the conflicted file, resolve it (keep both sets of changes), then:

```bash
git add .
git commit -m "merge: combine sort-feature and sale-badge"
```

**Step 5 — Remove worktrees, then clean up branches:**

The branches are still linked to their worktree directories. Remove the worktrees first, then delete the branches:

```bash
git worktree remove .claude/worktrees/sort-feature --force
git worktree remove .claude/worktrees/sale-badge --force
git branch -d worktree-sort-feature
git branch -d worktree-sale-badge
```

**Step 6 — Verify:**

Start the Tea Store (`./start.sh`) and confirm both features work:
- The sort dropdown appears and reorders products
- Chamomile, Peppermint, and Earl Grey show sale badges

---

## When to Use Worktrees

Worktrees are worth it when:

| Situation | Why worktrees help |
|-----------|--------------------|
| Two features that touch overlapping files | Prevents edit conflicts between sessions |
| A long-running task + a quick fix | Don't wait — start the quick fix in parallel |
| Exploring an approach you might discard | Throw away the worktree if it doesn't work out |
| Running agents in isolation | Set `isolation: worktree` in agent frontmatter |

Worktrees are **not** needed when:
- Tasks touch completely different files (just use two terminals)
- You're doing sequential work (one thing at a time)
- The task is small enough to finish in one session

---

## Key Takeaways

- **Worktrees** give each Claude session its own copy of the repo and its own branch
- **`claude -w <name>`** creates a worktree, branch, and session in one command
- Two sessions can edit the **same files** without conflict — each has its own copy
- **Merge** the branches when both are done — resolve conflicts if they overlap
- Worktrees auto-clean if no changes were made; prompt you otherwise
- Use worktrees when tasks **overlap in the files they touch**

---

Continue to: [05_full_workflow.md](./05_full_workflow.md)