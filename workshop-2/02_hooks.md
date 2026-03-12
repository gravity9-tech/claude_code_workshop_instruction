# Workshop 02: Hooks

**Duration: ~20 minutes**

## What You'll Learn

- What hooks are and when they fire
- The four hook types: command, HTTP, prompt, and agent
- Matcher patterns for targeting specific tools
- How to configure hooks in settings files

---

## What Are Hooks?

Hooks are **deterministic automations** that run in response to Claude Code events. Unlike agents (which make decisions), hooks execute the same way every time.

```
┌──────────────┐     Event fires     ┌──────────────┐
│  Claude Code │ ──────────────────► │    Hook      │
│  does thing  │                     │  (your code) │
└──────────────┘                     └──────┬───────┘
                                            │
                                     ┌──────┴───────┐
                                     │   Result:    │
                                     │  allow/block │
                                     │  + message   │
                                     └──────────────┘
```

**Use cases:**
- Block dangerous commands before they run
- Auto-lint files after edits
- Log all tool usage for auditing
- Validate prompts before processing
- Send notifications when Claude finishes

---

## Hook Events

Hooks fire at specific points in Claude Code's lifecycle:

| Event | When it fires | Can block? |
|-------|--------------|------------|
| `PreToolUse` | Before a tool call executes | Yes |
| `PostToolUse` | After a tool call succeeds | Yes (retry) |
| `PostToolUseFailure` | After a tool call fails | No |
| `UserPromptSubmit` | When you submit a prompt | Yes |
| `Stop` | When Claude finishes responding | Yes (continue) |
| `SessionStart` | When a session begins/resumes | No |
| `SubagentStart` | When a subagent is spawned | No |
| `SubagentStop` | When a subagent finishes | No |
| `Notification` | When Claude sends a notification | No |

The most useful for automation are **`PreToolUse`** (guard against bad actions) and **`PostToolUse`** (trigger follow-up actions).

---

Structure breakdown:

```
hooks
  └── EVENT_NAME (e.g., PreToolUse)
        └── array of rule objects
              ├── matcher — regex pattern for which tools to match
              └── hooks — array of hook actions to run
                    ├── type — command, http, prompt, or agent
                    └── type-specific config (command, url, prompt, etc.)
```

---

## Matcher Patterns

The `matcher` field is a **regex** that filters which tools trigger the hook:

| Matcher | Matches |
|---------|---------|
| `"Bash"` | Only Bash tool calls |
| `"Edit\|Write"` | Edit or Write tool calls |
| `"mcp__.*"` | Any MCP tool call |
| `".*"` | Everything |
| (omitted) | Everything (same as `.*`) |

For `PreToolUse` and `PostToolUse`, the matcher applies to the **tool name**. For other events, see the docs for event-specific matchers.

---

## Task 1: Auto-Format Files After Edits

Create a `PostToolUse` hook that runs Prettier on any file Claude edits or writes. Add this to your `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
          }
        ]
      }
    ]
  }
}
```

How this works:
1. Claude edits or writes a file using the `Edit` or `Write` tool
2. The `PostToolUse` event fires with the tool input as JSON on stdin
3. The hook extracts the file path from `.tool_input.file_path` using `jq`
4. It pipes the path to `npx prettier --write`, which formats the file in place
5. Every file Claude touches is automatically formatted — no manual step needed

### Verify It Works

Start a new Claude Code session in the `claude_code_workshop/` directory and try:

```
Add a getDiscountedPrice helper function to frontend/src/services/customizationService.ts
that takes a price and discount percentage and returns the discounted price
```

Watch the output — after Claude edits the file, you should see the Prettier hook fire and format it. The hook output appears as a `[hook]` message in the session.

Now verify the formatting by opening the file — it should follow Prettier's style (consistent quotes, semicolons, indentation) regardless of how Claude wrote the code.

Try another edit to confirm the hook fires consistently:

```
Add a JSDoc comment to the calculatePrice function in frontend/src/services/customizationService.ts
```

You should see the `[hook]` message again after the edit completes.

---

## Task 2: Log Tool Usage with a Python Hook

Hooks don't have to be inline shell commands — they can be standalone scripts. Storing hooks as files in `.claude/hooks/` keeps your settings clean and makes hooks easier to maintain, test, and version control.

### Create the Hook Script

```bash
mkdir -p .claude/hooks
```

Create `.claude/hooks/post_tool_use.py`:

```python
#!/usr/bin/env -S uv run --script
# /// script
# requires-python = ">=3.8"
# ///

import json
import os
import sys
from pathlib import Path

def main():
    try:
        # Read JSON input from stdin
        input_data = json.load(sys.stdin)

        # Ensure log directory exists
        log_dir = Path.cwd() / 'logs'
        log_dir.mkdir(parents=True, exist_ok=True)
        log_path = log_dir / 'post_tool_use.json'

        # Read existing log data or initialize empty list
        if log_path.exists():
            with open(log_path, 'r') as f:
                try:
                    log_data = json.load(f)
                except (json.JSONDecodeError, ValueError):
                    log_data = []
        else:
            log_data = []

        # Append new data
        log_data.append(input_data)

        # Write back to file with formatting
        with open(log_path, 'w') as f:
            json.dump(log_data, f, indent=2)

        sys.exit(0)

    except json.JSONDecodeError:
        sys.exit(0)
    except Exception:
        sys.exit(0)

if __name__ == '__main__':
    main()
```

Make it executable:

```bash
chmod +x .claude/hooks/post_tool_use.py
```

### Register the Hook

Add the `PostToolUse` logging hook alongside the Prettier hook in `.claude/settings.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write"
          }
        ]
      },
      {
        "hooks": [
          {
            "type": "command",
            "command": "uv run $CLAUDE_PROJECT_DIR/.claude/hooks/post_tool_use.py"
          }
        ]
      }
    ]
  }
}
```

Notice the second hook has **no `matcher`** — it runs on every tool call (Edit, Write, Read, Bash, Grep, etc.), logging all of them.

### Verify It Works

Start a new Claude Code session in the `claude_code_workshop/` directory and ask Claude to do something that involves multiple tool calls:

```
Read backend/app/models.py and add a "featured" boolean field to the Product model with a default of False
```

Claude will read the file (Read tool), then edit it (Edit tool). Both tool calls get logged. After it completes, inspect the log:

```bash
cat logs/post_tool_use.json | jq '.[].tool_name'
```

You should see entries for each tool Claude used — `Read`, `Edit`, etc. Each entry contains the full tool input and output, giving you a complete audit trail of what Claude did during the session.

Add `logs/` to your `.gitignore` to keep the log files out of version control:

```bash
echo "logs/" >> .gitignore
```

---

## Key Takeaways

- **Hooks are deterministic** — they run the same way every time (unlike agents)
- **`PreToolUse`** to guard, **`PostToolUse`** to react
- **Command hooks** for scripts, **prompt hooks** for intelligent evaluation
- **Matcher patterns** are regex — target specific tools or match everything
- **Exit code 2** blocks the action; **exit code 0** allows it
- Combine hooks with permissions for layered security

---

Continue to: [03_custom_agents.md](./03_custom_agents.md)
