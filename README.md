# 🔁 Hermes Agent + Claude Code — Loop Engineering Setup

![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Mac%20%7C%20Linux-blue?style=for-the-badge)
![Agent](https://img.shields.io/badge/Agent-Hermes_by_Nous_Research-purple?style=for-the-badge)
![Cost](https://img.shields.io/badge/Orchestrator_Cost-$0-brightgreen?style=for-the-badge)

> **One always-on agent. Self-evolving skills. Autonomous loops. Hermes orchestrates. Claude Code builds. The agent prompts itself — you don't have to.**

---

## 📺 Watch the Full Video

[![Watch on YouTube](https://img.shields.io/badge/▶_Watch_on_YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=HvmCeSRMVVY)

For Hermes Agent local setup guide (Windows WSL2 + Gemma 4): [Watch Here](https://youtu.be/iqK90CGxdjk)

---

## ⚡ What Is This?

This guide sets up **loop engineering** — the practice of designing systems where AI agents drive themselves instead of you writing every prompt. We pair **Hermes Agent** (by Nous Research) as the always-running orchestrator with **Claude Code** in non-interactive mode as the builder, connected via MCP.

The result: autonomous loops that monitor, fix, evolve, and ship — without you stepping in.

| Tool | Role |
|------|------|
| 🧠 **Hermes Agent** | Always-on orchestrator — memory, skills, cron jobs, messaging |
| 🔧 **Claude Code** | Anthropic's CLI coding agent — writes, tests, commits code |
| 🔌 **MCP Bridge** | Hermes runs as an MCP server so Claude Code can access its skills, memory, and connected apps |
| 📡 **Messaging** | Discord / Slack / Telegram / iMessage — your interface to the agent |
| 🔄 **Self-Evolving Skills** | Hermes creates, patches, and improves skills automatically as it works |

---

## 🎯 Architecture

```
                     ┌─────────────────────────────────────┐
                     │          YOU (define the goal)       │
                     │   Discord / Slack / Telegram / iMsg  │
                     └──────────────┬──────────────────────┘
                                    │
                                    ▼
                     ┌─────────────────────────────────────┐
                     │         HERMES AGENT (always-on)     │
                     │                                     │
                     │  • Persistent Memory (token-capped) │
                     │  • Self-Evolving Skills              │
                     │  • Cron Jobs (scheduled loops)       │
                     │  • Sandboxed Execution               │
                     │  • Connected Apps (Slack, GitHub…)    │
                     └──────────┬───────────┬──────────────┘
                                │           │
                   MCP Server   │           │  Skills Sync
                   (hermes mcp  │           │  (bidirectional)
                    serve)      │           │
                                ▼           ▼
                     ┌─────────────────────────────────────┐
                     │      CLAUDE CODE (non-interactive)   │
                     │                                     │
                     │  • Writes & edits code               │
                     │  • Runs tests in a loop              │
                     │  • Commits via GitHub CLI             │
                     │  • Accesses Hermes skills via MCP     │
                     └─────────────────────────────────────┘
```

**Why this pairing works:**

- **Hermes** is always running — it monitors, remembers, and evolves. But it doesn't write production code.
- **Claude Code** is the best code builder — but it has no memory, no self-improving skills, and no always-on presence.
- **Together via MCP** — Claude Code gets memory and evolving skills; Hermes gets a world-class code builder.

---

## 🧩 What Is Loop Engineering?

Loop engineering is the shift from **you prompting the agent** to **the agent prompting itself**. Instead of writing instructions, you design the system that drives the agent autonomously.

### The Old Way (Prompt Engineering)

```
You → write prompt → Agent acts → You check output → You reprompt → repeat
         ▲                                                  │
         └──────────── YOU are the loop ────────────────────┘
```

### The New Way (Loop Engineering)

```
You → define end goal → Agent decides next step
                              │
                              ▼
                         Agent acts
                              │
                              ▼
                      Agent gathers feedback
                              │
                              ▼
                      Done? ──No──→ (back to top)
                        │
                       Yes → Complete
```

You define **what done looks like**. The agent figures out **how to get there**.

### Two Types of Loops

| Type | When to Use | Verification | Example |
|------|-------------|-------------|---------|
| **Deterministic** | Clear pass/fail criteria exist | Tests pass, build succeeds, health check green | CI/CD fix loop, production monitoring |
| **Non-Deterministic** | Requires judgment | Another model reviews the output | UI quality check, code review, AI slop detection |

---

## 🧠 Why Hermes Over OpenClaw

Hermes and OpenClaw share many features, but three differences matter for loop engineering:

### 1. Token-Capped Memory (Context Stays Clean)

Hermes limits the size of `user.md` and `memory.md` files. When the limit is hit, the agent prunes old, irrelevant information and keeps only what's current. This prevents context pollution — the biggest killer of long-running loops.

OpenClaw lets memory grow unbounded. In a long loop, this means the agent gradually loses focus as noise accumulates.

### 2. Self-Evolving Skills (Loops Get Smarter)

When Hermes identifies a reusable workflow, it turns it into a skill. When that skill runs and encounters new edge cases, **it patches itself**. This is the core advantage for loops — each iteration doesn't just complete the task, it improves the system for the next run.

### 3. Built-in Sandboxing (Unsupervised Is Safe)

Hermes runs in an isolated sandbox by default. For always-on loops that run without you watching, this matters. OpenClaw requires you to set up sandboxing yourself.

---

## 🔄 Five Steps of Every Loop

Every loop — whether deterministic or non-deterministic — follows these five steps:

```
┌─────────────────────────────────────────────────┐
│  1. CHECK STATE                                 │
│     What's the current situation?                │
│     (read files, check test results, pull logs)  │
├─────────────────────────────────────────────────┤
│  2. DECIDE                                      │
│     Based on state, what should happen next?     │
│     (the model's reasoning step)                 │
├─────────────────────────────────────────────────┤
│  3. ACT                                         │
│     Execute the decision.                        │
│     (write code, run commands, call tools)        │
├─────────────────────────────────────────────────┤
│  4. GATHER FEEDBACK                             │
│     What happened?                               │
│     (test output, screenshots, logs, diffs)       │
├─────────────────────────────────────────────────┤
│  5. VERIFY                                      │
│     Is the task done?                            │
│     YES → exit loop                              │
│     NO  → back to step 1                         │
└─────────────────────────────────────────────────┘
```

### What Makes Loops Work Well

| Concern | Why It Matters |
|---------|---------------|
| **Context Management** | System prompts get buried under tool outputs as the conversation grows. Manage what's in context on every turn. |
| **Feedback Quality** | Test results, screenshots, logs — the richer the feedback, the better the agent's next decision. |
| **Verification Gates** | Clear checkpoints that tell the agent "done" or "not done." Without these, loops either quit early or run forever. |
| **Termination Conditions** | Explicit rules for when to stop. Must be set or the agent drifts. |
| **Error Handling** | Spell out what happens when a tool call fails. Otherwise broken state compounds across iterations. |
| **State Tracking** | Use external files to track progress. The context window can't hold everything across a long loop. |

> ⚠️ **Cost note:** Loops are token-heavy by nature. Every iteration consumes tokens. Be deliberate about when you use them and how many iterations you allow.

---

## 🖥️ Requirements

| Requirement | Detail |
|------------|--------|
| **OS** | Windows (via WSL2) / macOS / Linux |
| **Node.js** | v18+ |
| **Claude Subscription** | Pro or Max (for Claude Code non-interactive mode) |
| **Terminal** | Any terminal with shell access |
| **Messaging Platform** | Discord, Slack, Telegram, or iMessage (at least one) |
| **GPU** | ❌ Not required |

---

## 🚀 Setup

---

### Phase 1 — Install Hermes Agent

The install is a single command. It pulls all dependencies and launches an interactive setup wizard.

#### macOS / Linux

```bash
# Run the Hermes installer
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/install.sh | bash
```

#### Windows (via WSL2)

**Step 1 — Ensure WSL2 is installed:**

```powershell
# In PowerShell (admin)
wsl --install
# Restart PC if this is a fresh install
```

**Step 2 — Install inside WSL:**

```bash
# Open WSL terminal
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/install.sh | bash
```

> 📝 The installer runs in interactive mode. It installs all dependencies automatically.

---

### Phase 2 — Configure Hermes (Interactive Setup)

After install, the setup wizard walks you through configuration. You can also re-run it anytime:

```bash
hermes setup
```

#### Decision 1: Import from OpenClaw?

The wizard asks if you want to import your existing OpenClaw settings (profile, credentials, skills, soul file).

**Our recommendation: Skip the import.** OpenClaw config files are written specifically for OpenClaw and don't carry over cleanly. Login details still point to OpenClaw's channels. Importing causes more problems than it solves — start fresh.

#### Decision 2: Choose Model Provider

This is where you pick what powers Hermes's brain. Your options:

| Provider | Cost | Notes |
|----------|------|-------|
| Nous Plan | Varies | Their models + built-in tools |
| Anthropic (Claude) | Subscription | May require Agent SDK credits after June 15 |
| OpenAI | API costs | GPT models |
| Open-source (local) | $0 | Llama, Qwen, etc. via Ollama or similar |
| Manual | Varies | Configure any provider yourself |

For this setup, we go **Manual** so we control the provider. You can change this anytime later.

> ⚠️ **Claude model access note:** Anthropic has been rolling out Agent SDK credits for third-party app usage. You may hit errors trying to use Claude models directly through Hermes. However, **Claude Code in non-interactive mode still works** — which is what we use for the build step.

#### Decision 3: Where Does Hermes Run?

| Option | Best For |
|--------|----------|
| **Local** | Your own machine or dedicated hardware (Mac Mini, etc.) |
| **VPS** | A rented cloud server you manage (DigitalOcean, Hetzner, etc.) |
| **Hosted** | Managed hosting (easiest but less control) |

We chose **Local** since we run on dedicated Mac Minis.

#### Decision 4: Connect Messaging Platform

Choose one or more:

| Platform | Strength |
|----------|----------|
| **Discord** | Channels, threads, bot ecosystem |
| **Slack** | Workspace integration, team collaboration |
| **Telegram** | Threading for complex tasks, formatting |
| **iMessage** | Quickest on-the-go access (via Photon service) |

We chose **Discord** for this guide. The full bot setup instructions are in the AIABS Pro community.

#### Final Steps

The wizard asks a few more configuration questions, then your agent is ready.

---

### Phase 3 — Start Hermes & Onboard

#### Start the Agent

##### macOS / Linux

```bash
hermes
```

##### Windows (WSL)

```bash
hermes
```

Once the UI loads, you can chat with the agent directly in your terminal.

#### Onboard Your Agent

Hermes needs to know about you (or your use case) to be effective. Two approaches:

**Option A — Tell it directly:**

Chat with Hermes and provide your information — your role, projects, preferences, tools you use, etc.

**Option B — Point it at your second brain:**

```
Hey Hermes, onboard yourself from my second brain at /path/to/obsidian/vault
```

It reads through your notes and builds its own understanding of you.

**For business automation:** Provide the company docs, use case documentation, or general info about the business processes you want to automate.

---

### Phase 4 — Install Claude Code

Claude Code is the coding agent that Hermes will invoke for actual development work.

#### macOS / Linux

```bash
sudo npm install -g @anthropic-ai/claude-code
```

#### Windows (WSL)

```bash
sudo npm install -g @anthropic-ai/claude-code
```

#### Verify Installation

```bash
claude --version
```

#### Authenticate Claude Code

```bash
claude /login
```

Follow the prompts to authenticate with your Anthropic subscription.

---

### Phase 5 — Connect Hermes as MCP Server

This is the bridge that gives Claude Code access to everything Hermes can do — memory, skills, connected apps.

#### Start the MCP Server

##### macOS / Linux

```bash
hermes mcp serve
```

##### Windows (WSL)

```bash
hermes mcp serve
```

> 📝 There's no terminal output confirming the server is running, but it is. This is expected behavior.

#### Connect to Claude Code

You have two scope options:

**Option A — Project scope (recommended to start):**

Add to your project's `.mcp.json`:

```json
{
  "mcpServers": {
    "hermes": {
      "command": "hermes",
      "args": ["mcp", "serve"]
    }
  }
}
```

**Option B — Global scope (all projects):**

Add the same config to `~/.claude/mcp.json` (or `~/.claude/.mcp.json` depending on your setup):

##### macOS / Linux

```bash
# Create the config directory if it doesn't exist
mkdir -p ~/.claude

# Add the MCP configuration
cat > ~/.claude/mcp.json << 'EOF'
{
  "mcpServers": {
    "hermes": {
      "command": "hermes",
      "args": ["mcp", "serve"]
    }
  }
}
EOF
```

##### Windows (WSL)

```bash
mkdir -p ~/.claude

cat > ~/.claude/mcp.json << 'EOF'
{
  "mcpServers": {
    "hermes": {
      "command": "hermes",
      "args": ["mcp", "serve"]
    }
  }
}
EOF
```

#### Verify Connection

Open Claude Code and ask it something that requires Hermes access:

```
Do you have access to Hermes agent tools?
```

It should list the available Hermes MCP tools.

---

### Phase 6 — Load the Claude Code Skill

Hermes comes bundled with a Claude Code skill that tells it how to work with Claude Code properly.

Verify it's active:

```
Hey Hermes, list your installed skills related to Claude Code
```

If it's not loaded, install it from the skill hub (see Phase 7).

---

### Phase 7 — Browse & Install Skills

Hermes comes with **90 pre-installed skills** maintained by Nous Research (security-scanned and safe). You can add more from the **Skill Hub**.

#### Via Terminal

```bash
hermes dashboard
```

Navigate to the **Skills** section → **Browse Hub** to discover and install new skills.

#### Via Chat

```
Hey Hermes, open the skills hub
```

#### Security

The Skill Hub runs security scans on all skills and monitors for dangerous patterns (unlike OpenClaw's unvetted skill marketplace). You can also run your own security scan on any skill before installing:

1. Go to the skill in the Hub
2. Click **Details**
3. Run the security scan

> 💡 **Pro tip:** Instead of installing community skills directly, give Hermes the skill's `SKILL.md` file and ask it to build a custom version tailored to your use case. This gives you a safe, personalized version.

---

## 🔁 Loop Engineering: Deterministic Loop

**Use case:** Monitoring a deployed app and auto-fixing production failures.

This is the most practical loop to start with because the success criteria is binary — tests pass or they don't.

### How It Works

```
┌──────────────────────────────────────────────────────────┐
│  HERMES (cron job — runs every N minutes)                │
│                                                          │
│  1. Run health check / test suite against deployed app    │
│  2. Tests pass? → Report "all clear" → Done              │
│  3. Tests fail? → Identify failing tests                  │
│     │                                                    │
│     ▼                                                    │
│  4. Launch Claude Code (non-interactive mode)             │
│     │                                                    │
│     ▼                                                    │
│  ┌──────────────────────────────────────────────────┐    │
│  │  CLAUDE CODE LOOP                                │    │
│  │                                                  │    │
│  │  a. Read failing test output                      │    │
│  │  b. Identify root cause                           │    │
│  │  c. Write fix                                     │    │
│  │  d. Run tests again                               │    │
│  │  e. All pass? → Commit via GitHub CLI → Exit      │    │
│  │  f. Still failing? → Back to (a)                  │    │
│  └──────────────────────────────────────────────────┘    │
│                                                          │
│  5. Hermes skill self-updates with what it learned        │
│  6. Syncs updated skill back to local project             │
│  7. Reports results to your Discord/Slack channel         │
└──────────────────────────────────────────────────────────┘
```

### Setting It Up

**Step 1 — Create monitoring skills from your app:**

Tell Hermes (or Claude Code) to create skills for monitoring and health checks based on your app's actual needs. Claude Code has the best context on what the app requires.

```
Hey Hermes, create a health check skill for my deployed app at [URL].
Use the test suite at /path/to/tests as the verification criteria.
If you find issues, update the skill with what you learned and sync
it back to the local project so Claude Code has context too.
```

**Step 2 — Set up the cron job:**

```
Set up a cron job that runs this health check every 30 minutes.
If any tests fail, launch Claude Code in non-interactive mode to
fix the issues. Once all tests pass, commit via GitHub CLI.
Report results to my Discord channel.
```

**Step 3 — Test run:**

```
Do a test run of the health check now so we can verify it's configured properly.
```

Hermes will execute the check and report to your configured channel.

### Why Skills Matter Here

The health check skill **evolves** with each run. If Hermes encounters a new type of failure, it patches the skill to handle it next time. After a few cycles, your monitoring is significantly smarter than a static script.

---

## 🎨 Loop Engineering: Non-Deterministic Loop

**Use case:** Eliminating AI slop from generated UIs.

Non-deterministic loops handle tasks where "done" requires judgment — there's no binary test to check.

### The Adversarial Setup

The key insight: **the model that builds should not be the model that reviews.** This creates an adversarial loop where two different models check each other's work.

```
┌──────────────────────────────────────────────────────────┐
│  HERMES (orchestrator — using GPT models for review)     │
│                                                          │
│  1. Load the "AI Slop Detector" skill                     │
│  2. Review the UI output from Claude Code                 │
│  3. AI slop detected?                                     │
│     │                                                    │
│     YES ──▶ List the patterns found                       │
│     │       │                                            │
│     │       ▼                                            │
│     │  4. Launch Claude Code (non-interactive)            │
│     │       │                                            │
│     │       ▼                                            │
│     │  ┌──────────────────────────────────────────┐      │
│     │  │  CLAUDE CODE (builder — Claude models)   │      │
│     │  │                                          │      │
│     │  │  Fix the flagged patterns                 │      │
│     │  │  Return updated UI                        │      │
│     │  └──────────────────────────────────────────┘      │
│     │       │                                            │
│     │       ▼                                            │
│     │  5. Hermes re-reviews with AI Slop Detector         │
│     │  6. Still has slop? → Back to step 4                │
│     │                                                    │
│     NO ──▶ 7. UI is clean → Done                          │
│                                                          │
│  8. If you still spot slop after the loop, tell Hermes    │
│     → it updates the skill for future runs                │
└──────────────────────────────────────────────────────────┘
```

### Why This Works

- **Cross-model review** — Claude builds, GPT reviews. Different training data means different blind spots.
- **Skill evolution** — Every pattern you flag gets incorporated into the AI Slop Detector skill, making the verifier stronger over time.
- **Compounding improvement** — After several runs, the skill catches patterns that neither model would catch individually.

---

## 💬 Bonus: Slack → PRD Skill Pipeline

A powerful real-world workflow: Hermes monitors your team's Slack channel and builds a living PRD that stays in sync with evolving requirements.

### Why Not Just Use the Slack MCP?

The Slack MCP has a limitation — it can only read messages it's tagged in. It won't pull full conversation history unless the tagged message specifically needs that context. Hermes can sync directly from the channel, bypassing this limitation.

### Setup

```
Hey Hermes, create a cron job that monitors the #product-requirements
channel every 30 minutes. From the requirements being discussed there,
build and maintain a PRD skill that evolves as those requirements change.
Make sure the skill syncs to my local project so Claude Code has context too.
```

### What Happens

1. Hermes monitors the channel every 30 minutes
2. When new requirements are discussed, it updates the PRD skill
3. The skill syncs to your project directory
4. During development, Claude Code pulls the relevant parts of the PRD into context
5. Changes flow both ways — project stays aligned with requirements

### Why a Skill, Not Just a Document

A PRD document works, but a **skill** is better because:

- Skills get loaded **when needed** — they stay in the fresh part of the context window where the model is actually paying attention
- A static document competes with everything else in context and can get buried
- Skills can encode not just _what_ the requirements are, but _how to apply them_ during development

---

## 🧪 Verified Setup Checklist

| Component | Status | Notes |
|-----------|--------|-------|
| Hermes Agent installed | ✅ | Via install script |
| Hermes running locally | ✅ | `hermes` command starts the UI |
| Claude Code installed | ✅ | `sudo npm install -g @anthropic-ai/claude-code` |
| Claude Code authenticated | ✅ | `claude /login` with subscription |
| Claude Code non-interactive mode | ✅ | Works without Agent SDK credits (as of testing) |
| Hermes MCP server running | ✅ | `hermes mcp serve` |
| Claude Code connected to Hermes MCP | ✅ | Via `.mcp.json` config |
| Discord bot connected | ✅ | Platform-specific setup |
| Cron job (deterministic loop) | ✅ | Health check + auto-fix |
| Adversarial loop (non-deterministic) | ✅ | Cross-model UI review |
| Skills self-evolving | ✅ | Observed after multiple runs |

---

## 🏗️ Multi-Profile Setup (Advanced)

Hermes supports multiple profiles — separate agent instances with different models, skills, and purposes.

```bash
# Open the Hermes dashboard
hermes dashboard
```

Navigate to **Profiles** → **Build** to create a new profile.

| Example Profile | Model | Purpose |
|----------------|-------|---------|
| **default** | Your primary model | General orchestration |
| **coder** | Claude-optimized | Code-focused tasks via Claude Code |
| **librarian** | Memory-optimized | Manages and curates your knowledge base |
| **reviewer** | GPT model | Adversarial code/UI review |

Each profile can have different models, skills, and connected apps. This lets you run specialized agents for different parts of your workflow.

---

## ⚠️ Known Issues & Workarounds

| Issue | Detail | Workaround |
|-------|--------|------------|
| Claude models error in Hermes | Agent SDK credits may be required | Use Claude Code in non-interactive mode instead |
| `hermes mcp serve` shows no output | Expected behavior — server is running | Verify by checking Claude Code's tool list |
| OpenClaw import causes issues | Config files are OpenClaw-specific | Skip import, start fresh |
| Slack MCP can't read full history | Only reads tagged messages | Use Hermes cron job to sync directly |
| Windows not natively supported | Hermes requires Unix-like environment | Use WSL2 |
| Long loops get expensive | Each iteration consumes tokens | Set explicit iteration limits and termination conditions |

---

## 🔧 Useful Commands Reference

| Command | What It Does |
|---------|-------------|
| `hermes` | Start the agent (terminal UI) |
| `hermes setup` | Re-run the interactive configuration wizard |
| `hermes mcp serve` | Start Hermes as an MCP server |
| `hermes dashboard` | Open the web-based dashboard (profiles, skills, kanban) |
| `claude /login` | Authenticate Claude Code |
| `claude --non-interactive "task"` | Run Claude Code without permission prompts |

---

## 🔍 Environment & File Reference

### Key Hermes Files

| File | Purpose |
|------|---------|
| `user.md` | Your profile — who you are, preferences (token-capped) |
| `memory.md` | Agent's working memory — recent context (token-capped, auto-pruned) |
| `soul file` | Agent personality and base instructions |
| `skills/` | Directory of all installed and self-created skills |

### Key Claude Code Files

| File | Purpose |
|------|---------|
| `.mcp.json` | MCP server connections (project-scoped) |
| `~/.claude/mcp.json` | MCP server connections (global scope) |
| `CLAUDE.md` | Project-level instructions for Claude Code |

---

## 🧹 Cleanup / Reset

```bash
# Stop Hermes agent
# (Ctrl+C in the terminal running hermes)

# Uninstall Claude Code
sudo npm uninstall -g @anthropic-ai/claude-code

# Remove Hermes configuration (careful — deletes memory and skills)
rm -rf ~/.hermes

# Remove MCP configuration
rm -f ~/.claude/mcp.json
```

---

## 🧪 Prompts Used in the Video

### Build the project
```
Create a simple Flask REST API project in ~/hermes-loop-test/.
The app.py should have 3 endpoints:
1. GET /health - returns {"status": "ok"}
2. GET /tasks - returns a hardcoded list of 5 tasks with id, title, status, priority fields
3. GET /tasks/<id> - returns single task by id, 404 if not found
Also create test_app.py with pytest tests for all 3 endpoints, and a requirements.txt.
Make sure all tests pass before you're done.
```

### Break it (Bug 1 — field name mismatch)
```
In ~/hermes-loop-test/app.py, rename the "title" field to "name" and
the "status" field to "state" in the TASKS list. Do NOT update the tests.
```

### Fix + create skill (one prompt)
```
The tests are failing because app.py has bugs. Fix app.py (not the tests)
so that all 8 tests pass. After each fix, run the tests again. Keep fixing
until all tests pass. Create a skill from this workflow so you can do this
automatically next time.
```

### Break it (Bug 2 — missing endpoint)
```
In ~/hermes-loop-test/app.py, delete the entire /tasks/<int:task_id>
endpoint function. Do NOT update the tests.
```

### Connect Claude Code to Hermes MCP
```bash
# Terminal 1 — Start Hermes MCP server
hermes mcp serve

# Terminal 2 — Register Hermes as MCP tool provider
claude mcp add hermes -- hermes mcp serve

# Terminal 2 — Launch Claude Code
claude
```

### Break from Claude Code + delegate to fix
```
In app.py, change the /health endpoint to return {"status": "broken"}.
Also delete the /tasks/<int:task_id> endpoint entirely. Do NOT update tests.
```
Then in Hermes:
```
The tests in ~/hermes-loop-test are failing. Delegate to Claude Code
to fix app.py until all tests pass. Do not modify the tests.
```

---

## 📊 Lab Results

| Metric | Value |
|--------|-------|
| **Model (orchestrator)** | Nemotron 3 Super 120B (NVIDIA NIM free tier) |
| **Model (builder)** | Claude Sonnet 4.6 (via Claude Code Pro subscription) |
| **Orchestrator cost** | $0 |
| **Context used** | 66.6K / 262.1K tokens (25%) |
| **Bugs fixed** | 4 (field rename, missing endpoint, bad health, delegation fix) |
| **Skills created** | 1 (auto-fixer — self-evolved across 4 bug fixes) |
| **Skill self-improvements** | 3 (patched SKILL.md and fix_tests.py automatically) |
| **MCP tools registered** | 10 (channels, conversations, messages, events, permissions) |
| **Total session time** | ~2.5 hours (including setup and experimentation) |

---

## 🔗 Links

[![YouTube](https://img.shields.io/badge/YouTube-NetworkCoder-red?style=for-the-badge&logo=youtube)](https://www.youtube.com/@NetworkCoder)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?style=for-the-badge&logo=github)](https://github.com/network-tocoder)

| Resource | Link |
|----------|------|
| Hermes Agent (Nous Research) | [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) |
| Hermes Agent Setup Portal | [hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com) |
| Hermes Local Setup Video (Windows) | [youtu.be/iqK90CGxdjk](https://youtu.be/iqK90CGxdjk) |
| Claude Code Docs | [docs.anthropic.com/claude-code](https://docs.anthropic.com/en/docs/claude-code) |
| MCP Specification | [modelcontextprotocol.io](https://modelcontextprotocol.io) |
| NVIDIA NIM (free tier) | [build.nvidia.com](https://build.nvidia.com) |
| Hermes Skill Hub | Accessible via `hermes dashboard` → Skills → Browse Hub |

---

<p align="center">
  <strong>Define the goal. Define what done looks like. Let the agent iterate.</strong><br/>
  <em>Hermes orchestrates. Claude Code builds. The skill evolves.</em>
</p>
