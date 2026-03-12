# Workshop 00: Project Setup

**Duration: ~5 minutes**

## What You'll Do

- Download the Tea Store project
- Understand the project structure
- Install dependencies
- Verify Claude Code installation

---

## Step 1: Download and Open the Tea Store Project

1. Download the project zip file:
   **https://github.com/gravity9-tech/claude_code_workshop/archive/refs/heads/main.zip**

2. Extract the zip file to a location of your choice

3. Open the extracted folder in your favorite text editor

---

## Step 2: Verify Claude Code Installation

Open a terminal in your project folder and run:

```bash
claude --version
```

You should see version output like `claude 2.x.x`.

---

## Step 3: Install & Run

In the terminal, run:

```bash
# macOS/Linux
./start.sh

# Windows
start.bat
```

This will install all dependencies and start both servers.

**Access Points:**
| URL | Description |
|-----|-------------|
| http://localhost:4321 | React frontend |
| http://localhost:8765 | FastAPI backend |
| http://localhost:8765/docs | API Docs |

---

## Next Up

Continue to: [01_context_window.md](./01_context_window.md) - Understanding the Context Window
