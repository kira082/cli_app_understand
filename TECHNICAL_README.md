# 🦞 OpenClaw — Technical Deep-Dive & Developer Guide

> *"EXFOLIATE! EXFOLIATE!"* — A space lobster AI assistant

[![CI](https://img.shields.io/github/actions/workflow/status/openclaw/openclaw/ci.yml?branch=main&style=for-the-badge)](https://github.com/openclaw/openclaw/actions)
[![Release](https://img.shields.io/github/v/release/openclaw/openclaw?include_prereleases&style=for-the-badge)](https://github.com/openclaw/openclaw/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)
[![Discord](https://img.shields.io/discord/1456350064065904867?label=Discord&logo=discord&logoColor=white&color=5865F2&style=for-the-badge)](https://discord.gg/clawd)

---

## Table of Contents

1. [What is OpenClaw?](#1-what-is-openclaw)
2. [High-Level Architecture](#2-high-level-architecture)
3. [Repository Structure](#3-repository-structure)
4. [Core Concepts](#4-core-concepts)
   - [Gateway](#41-gateway)
   - [Agents & Sessions](#42-agents--sessions)
   - [Channels & Plugins](#43-channels--plugins)
   - [Tools & Skills](#44-tools--skills)
   - [CLI Command Catalog](#45-cli-command-catalog)
5. [Installation & Setup](#5-installation--setup)
6. [Creating Your First CLI Agent](#6-creating-your-first-cli-agent)
   - [Minimal LLM Streaming Agent](#61-minimal-llm-streaming-agent)
   - [Interactive Chat Agent (Node.js)](#62-interactive-chat-agent-nodejs)
   - [Task Automation Agent](#63-task-automation-agent)
   - [Multi-Tool Agent](#64-multi-tool-agent)
7. [Building CLI Applications with OpenClaw](#7-building-cli-applications-with-openclaw)
   - [Project Scaffolding](#71-project-scaffolding)
   - [Configuration Schema](#72-configuration-schema)
   - [Agent Configuration](#73-agent-configuration)
   - [Routing & Multi-Agent Setup](#74-routing--multi-agent-setup)
8. [Integrating with Any Application](#8-integrating-with-any-application)
   - [Gateway RPC / WebSocket Protocol](#81-gateway-rpc--websocket-protocol)
   - [HTTP REST Endpoints](#82-http-rest-endpoints)
   - [Process Pipe (stdin/stdout)](#83-process-pipe-stdinstdout)
   - [Skills as Integration Adapters](#84-skills-as-integration-adapters)
   - [Webhooks](#85-webhooks)
   - [MCP (Model Context Protocol) Bridge](#86-mcp-model-context-protocol-bridge)
9. [Plugin System](#9-plugin-system)
   - [Plugin SDK](#91-plugin-sdk)
   - [Channel Plugin Example](#92-channel-plugin-example)
10. [Skills System](#10-skills-system)
    - [Anatomy of a Skill](#101-anatomy-of-a-skill)
    - [Writing a Custom Skill](#102-writing-a-custom-skill)
11. [Security Model](#11-security-model)
12. [Deployment Patterns](#12-deployment-patterns)
13. [Configuration Reference](#13-configuration-reference)
14. [Troubleshooting & Diagnostics](#14-troubleshooting--diagnostics)

---

## 1. What is OpenClaw?

**OpenClaw** is an open-source, self-hosted autonomous AI agent gateway. It acts as a **persistent background process** that:

- Connects LLMs (Claude, GPT, Gemini, Ollama, and 30+ providers) to your local environment
- Bridges any messaging platform (WhatsApp, Telegram, Slack, Discord, iMessage, Signal, and 20+ others) to AI agents
- Exposes a powerful **CLI**, **WebSocket/RPC API**, and **WebChat UI** for programmatic integration
- Runs **skills** (reusable prompt packs) and **tools** (code execution, browser, cron, etc.)

```
+-----------------------------------------------------+
|                   YOUR APPLICATION                   |
|   Web App  *  Mobile App  *  CI/CD  *  CLI Script    |
+---------------+----------------------------+---------+
                |  HTTP / WebSocket / Pipe  |
                v                           v
+-----------------------------------------------------+
|              OPENCLAW GATEWAY (port 18789)           |
|  +----------+ +----------+ +-------------------+    |
|  |  Session | |  Router  | |  Channel Manager   |    |
|  |  Store   | | (Agents) | |  (WhatsApp, etc.)  |    |
|  +----------+ +----------+ +-------------------+    |
+---------------------+-------------------------------+
                      |
              +-------v--------+
              |  LLM PROVIDERS |
              |  Claude/GPT/   |
              |  Gemini/Ollama |
              +----------------+
```

---

## 2. High-Level Architecture

```
                        +-------------------------------------------------------------+
                        |                      OPENCLAW SYSTEM                         |
                        |                                                               |
  +-----------+         |  +----------------------------------------------------+     |
  |  WhatsApp |-------->|  |                   GATEWAY PROCESS                   |     |
  +-----------+         |  |                                                     |     |
  |  Telegram |-------->|  |  +------------+   +---------------------------+    |     |
  +-----------+         |  |  | Channel Bus|-->| Message Router            |    |     |
  |  Discord  |-------->|  |  |            |   | (routing rules +          |    |     |
  +-----------+         |  |  | WhatsApp   |   |  allowlists)              |    |     |
  |  Slack    |-------->|  |  | Telegram   |   +----------+----------------+    |     |
  +-----------+         |  |  | Discord    |              |                     |     |
  |  Signal   |-------->|  |  | Slack ...  |              v                     |     |
  +-----------+         |  |  +------------+   +------------------------+       |     |
                        |  |                   |    Session Manager     |       |     |
  +-----------+         |  |  +------------+   | (isolated per-agent   |       |     |
  |  CLI Tool |-------->|  |  |  Plugin Bus|   |  conversation state)  |       |     |
  +-----------+         |  |  |            |   +----------+-------------+       |     |
  |  Web UI   |-------->|  |  | OpenAI     |              |                     |     |
  +-----------+         |  |  | Anthropic  |              v                     |     |
  |  Your App |-------->|  |  | Ollama ... |   +------------------------+       |     |
  +-----------+         |  |  +------------+   |    Agent Runtime        |      |     |
                        |  |                   |  +------+ +---------+  |      |     |
  +-----------+         |  |  +------------+   |  | LLM  | |  Tools  |  |      |     |
  |  iOS Node |-------->|  |  | WebSocket  |   |  | Turn | | (bash,  |  |      |     |
  +-----------+         |  |  | RPC Server |   |  |      | | browser,|  |      |     |
  |Android    |-------->|  |  | (:18789)   |   |  |      | | cron...)|  |      |     |
  |   Node    |         |  |  +------------+   |  +------+ +---------+  |      |     |
  +-----------+         |  |                   |  +------+ +---------+  |      |     |
                        |  |  +------------+   |  |Skills| |  Memory |  |      |     |
                        |  |  | Cron Engine|   |  |      | | (long   |  |      |     |
                        |  |  | (Scheduler)|   |  +------+ |  term)  |  |      |     |
                        |  |  +------------+   |           +---------+  |      |     |
                        |  |                   +------------------------+       |     |
                        |  +----------------------------------------------------+     |
                        +-------------------------------------------------------------+
```

### Data Flow: Message to Agent Response

```
User Message (WhatsApp/CLI/API)
        |
        v
  Channel Adapter
        |
        v
  Message Router ---- Check allowlist --> REJECT (if not allowed)
        |
        | (allowed)
        v
  Session Lookup ---- Create new session if not exists
        |
        v
  Agent Runtime
        |
        +-> Build system prompt (AGENTS.md + SOUL.md + TOOLS.md + Skills)
        |
        +-> LLM Turn (streaming)
        |      |
        |      +-> Text delta --> stream to channel
        |      |
        |      +-> Tool calls --> execute tools --> inject results --> continue
        |
        +-> Final response --> deliver to channel
```

---

## 3. Repository Structure

```
openclaw/
+-- src/                        # Core TypeScript source
|   +-- cli/                    # All CLI commands (200+ files)
|   |   +-- run-main.ts         # Main CLI orchestrator
|   |   +-- command-catalog.ts  # Declarative command routing table
|   |   +-- capability-cli.ts   # Model/media/memory commands
|   |   +-- gateway-cli/        # Gateway management
|   |   +-- channels-cli.ts     # Channel management
|   |   +-- skills-cli.ts       # Skills management
|   |   +-- mcp-cli.ts          # MCP server commands
|   |
|   +-- agents/                 # Agent runtime core
|   +-- channels/               # Channel adapters
|   +-- config/                 # Config loading + schema
|   +-- gateway/                # Gateway server
|   +-- llm/                    # LLM provider abstraction
|   +-- mcp/                    # Model Context Protocol
|   +-- memory/                 # Long-term memory
|   +-- sessions/               # Session state management
|   +-- skills/                 # Skills loader
|   +-- tools/                  # Built-in tools (bash, browser, etc.)
|
+-- packages/                   # Published npm packages
|   +-- ai/                     # @openclaw/ai -- standalone LLM library
|   +-- plugin-sdk/             # @openclaw/plugin-sdk -- plugin authoring
|   +-- gateway-protocol/       # @openclaw/gateway-protocol -- RPC types
|   +-- gateway-client/         # @openclaw/gateway-client -- client SDK
|   +-- sdk/                    # @openclaw/sdk -- integration SDK
|   +-- agent-core/             # Agent turn runtime
|   +-- llm-core/               # LLM transport base
|
+-- extensions/                 # Built-in channel & provider extensions
|   +-- anthropic/              # Claude via Anthropic API
|   +-- openai/                 # GPT via OpenAI API
|   +-- ollama/                 # Local Ollama
|   +-- telegram/               # Telegram bot
|   +-- whatsapp/               # WhatsApp via Baileys
|   +-- discord/                # Discord bot
|   +-- slack/                  # Slack app
|   +-- signal/                 # Signal messenger
|   +-- imessage/               # iMessage (macOS only)
|   +-- ...                     # 100+ more providers & channels
|
+-- examples/
|   +-- ai-chat/                # Minimal @openclaw/ai usage example
|
+-- skills/                     # Built-in skills
+-- docs/                       # Documentation source
+-- openclaw.mjs                # Main CLI entry point
```

---

## 4. Core Concepts

### 4.1 Gateway

The **Gateway** is the long-running process (daemon) at the heart of OpenClaw. It:

- Listens on `http://localhost:18789` (default)
- Serves a **WebSocket RPC endpoint** (`/ws`)
- Serves a **Control UI** at `/`
- Manages all channel connections, sessions, and agent turns
- Runs as a system service (launchd on macOS, systemd on Linux, Windows Service)

```bash
openclaw gateway start    # Start in background
openclaw gateway stop     # Stop daemon
openclaw gateway status   # Check health
openclaw gateway --port 18789 --verbose  # Foreground debug mode
```

### 4.2 Agents & Sessions

An **Agent** is a named configuration unit. It has:
- A **workspace directory** (file system context)
- A **model selection** (which LLM to use)
- **Sessions** — isolated conversation histories
- **Skills** — loaded prompt packs
- A **system prompt** (from `AGENTS.md`, `SOUL.md`, `TOOLS.md`)

A **Session** is a stateful conversation thread. Sessions are:
- Created per-channel-sender or per-agent-id
- Isolated (no cross-contamination between agents)
- Persisted to disk
- Accessible via `openclaw sessions list`

```
Agent (e.g., "main")
  +-- Workspace: ~/.openclaw/workspace/
  +-- Sessions:
  |     +-- session-whatsapp-+1234  (WhatsApp DM)
  |     +-- session-telegram-chat   (Telegram group)
  |     +-- session-cli-default     (CLI invocations)
  +-- Skills: [github, code-review, daily-brief]
```

### 4.3 Channels & Plugins

Channels are **messaging adapters**. Each channel:
- Connects to an external platform
- Normalizes incoming messages to `InboundMessage` type
- Delivers agent responses back to the platform

| Channel | Extension | Config Key |
|---------|-----------|------------|
| Telegram | `extensions/telegram` | `channels.telegram` |
| WhatsApp | `extensions/whatsapp` | `channels.whatsapp` |
| Discord | `extensions/discord` | `channels.discord` |
| Slack | `extensions/slack` | `channels.slack` |
| Signal | `extensions/signal` | `channels.signal` |
| iMessage | `extensions/imessage` | `channels.imessage` |
| IRC | `extensions/irc` | `channels.irc` |
| MS Teams | `extensions/msteams` | `channels.msteams` |
| Matrix | `extensions/matrix` | Plugin install |
| Nostr | `extensions/nostr` | Plugin install |

### 4.4 Tools & Skills

**Tools** are executable capabilities the agent can invoke:

| Tool | Description | Config |
|------|-------------|--------|
| `bash` | Run shell commands | Always available |
| `read` / `write` / `edit` | File system access | Always available |
| `browser` | Web browsing | Requires `--allow browser` |
| `cron` | Schedule tasks | Always available |
| `sessions_send` | Send inter-agent messages | Always available |
| `canvas` | Live visual workspace | macOS app only |
| `discord` | Discord-specific actions | When Discord enabled |

**Skills** are reusable prompt packs (`.md` files) injected into the agent's system prompt. They add domain knowledge or custom instructions.

### 4.5 CLI Command Catalog

The CLI is organized around these top-level commands:

```
openclaw
+-- agent          # Run/trigger an agent turn
+-- agents         # Manage multi-agent routing
+-- gateway        # Gateway lifecycle
+-- channels       # Channel management
+-- sessions       # Session management
+-- message        # Send raw messages
+-- skills         # Skill management
+-- models         # Model catalog
+-- mcp            # MCP server
+-- config         # Configuration get/set
+-- plugins        # Plugin management
+-- cron           # Cron jobs
+-- devices        # Mobile node pairing
+-- nodes          # Node management
+-- hooks          # Event hooks
+-- logs           # Log streaming
+-- update         # Self-update
+-- doctor         # Diagnostics
+-- onboard        # Interactive setup wizard
```

---

## 5. Installation & Setup

### Prerequisites

- **Node.js** 24 (recommended) or 22.19+
- npm, pnpm, or bun

### Install

```bash
# Global install (recommended)
npm install -g openclaw@latest

# Or with pnpm
pnpm add -g openclaw@latest

# Verify
openclaw --version
```

### Initial Setup (Interactive)

```bash
openclaw onboard --install-daemon
```

This guided wizard will:
1. Configure your LLM provider and API key
2. Set up workspace directory
3. Connect messaging channels
4. Install the Gateway as a system daemon

### Manual Minimal Setup

```bash
# Create config directory
mkdir -p ~/.openclaw

# Write minimal config
cat > ~/.openclaw/openclaw.json << 'EOF'
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-5"
  }
}
EOF

# Set API key
export ANTHROPIC_API_KEY="sk-ant-..."

# Start gateway
openclaw gateway start
```

---

## 6. Creating Your First CLI Agent

### 6.1 Minimal LLM Streaming Agent

This uses the standalone `@openclaw/ai` package — no Gateway needed:

```javascript
// my-agent.mjs
import { createLlmRuntime } from "@openclaw/ai";
import { registerBuiltInApiProviders } from "@openclaw/ai/providers";

// 1. Create an isolated LLM runtime
const runtime = createLlmRuntime();

// 2. Register the provider transports you want
registerBuiltInApiProviders(runtime.registry);

// 3. Define the model
const model = {
  id: "claude-sonnet-4-5",
  name: "Claude Sonnet 4.5",
  api: "anthropic-messages",
  provider: "anthropic",
  baseUrl: "https://api.anthropic.com",
  reasoning: true,
  input: ["text"],
  cost: { input: 3, output: 15, cacheRead: 0.3, cacheWrite: 3.75 },
  contextWindow: 200_000,
  maxTokens: 8192,
};

// 4. Get the prompt from args or stdin
const prompt = process.argv.slice(2).join(" ") || "Hello, who are you?";

// 5. Stream the completion
const stream = runtime.streamSimple(
  model,
  { messages: [{ role: "user", content: prompt, timestamp: Date.now() }] },
  { apiKey: process.env.ANTHROPIC_API_KEY }
);

// 6. Write text deltas to stdout (pipe-friendly)
for await (const event of stream) {
  if (event.type === "text_delta") {
    process.stdout.write(event.delta);
  }
}

const result = await stream.result();
process.stdout.write("\n");
console.error(`[done] stop=${result.stopReason} tokens=${result.usage.output}`);
```

**Run it:**
```bash
npm install @openclaw/ai
ANTHROPIC_API_KEY=sk-ant-... node my-agent.mjs "Explain recursion in one paragraph"
```

---

### 6.2 Interactive Chat Agent (Node.js)

A stateful conversational CLI agent with message history:

```javascript
// chat-agent.mjs
import * as readline from "node:readline/promises";
import { createLlmRuntime } from "@openclaw/ai";
import { registerBuiltInApiProviders } from "@openclaw/ai/providers";

const runtime = createLlmRuntime();
registerBuiltInApiProviders(runtime.registry);

const model = {
  id: "claude-sonnet-4-5",
  name: "Claude",
  api: "anthropic-messages",
  provider: "anthropic",
  baseUrl: "https://api.anthropic.com",
  reasoning: false,
  input: ["text"],
  cost: { input: 3, output: 15, cacheRead: 0.3, cacheWrite: 3.75 },
  contextWindow: 200_000,
  maxTokens: 8192,
};

// Maintain conversation history across turns
const history = [];

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

console.log("Chat Agent (OpenClaw) -- type 'exit' to quit\n");

while (true) {
  const userInput = await rl.question("You: ");

  if (userInput.toLowerCase() === "exit") {
    console.log("Goodbye!");
    break;
  }

  // Add user message to history
  history.push({ role: "user", content: userInput, timestamp: Date.now() });

  process.stdout.write("Agent: ");

  const stream = runtime.streamSimple(
    model,
    { messages: history },
    { apiKey: process.env.ANTHROPIC_API_KEY }
  );

  let fullResponse = "";
  for await (const event of stream) {
    if (event.type === "text_delta") {
      process.stdout.write(event.delta);
      fullResponse += event.delta;
    }
  }

  process.stdout.write("\n\n");

  // Add assistant response to history for next turn
  history.push({
    role: "assistant",
    content: fullResponse,
    timestamp: Date.now(),
  });
}

rl.close();
```

**Run:**
```bash
ANTHROPIC_API_KEY=sk-ant-... node chat-agent.mjs
```

---

### 6.3 Task Automation Agent

Use the OpenClaw CLI to run an agent with a specific task — ideal for CI/CD integration:

```bash
#!/bin/bash
# run-task.sh -- Run a one-shot agent task and capture output

TASK="$1"

if [ -z "$TASK" ]; then
  echo "Usage: $0 \"<task description>\""
  exit 1
fi

# Trigger an agent turn with --output json for machine-readable response
openclaw agent \
  --message "$TASK" \
  --thinking high \
  --output json \
  --timeout 120s \
  --session "ci-automation"
```

```bash
# Use in CI
./run-task.sh "Review the latest git diff and summarize the changes"
./run-task.sh "Run tests and report any failures"
./run-task.sh "Generate a changelog entry for version 2.1.0"
```

**Or with `openclaw agent` directly:**

```bash
# One-shot, thinking mode on, also deliver response to Telegram
openclaw agent \
  --message "Analyze the production logs for errors from the last hour" \
  --thinking high \
  --deliver telegram

# With a specific named agent and session
openclaw agent \
  --agent code-reviewer \
  --session pr-1234 \
  --message "Review the PR diff at ./changes.diff"
```

---

### 6.4 Multi-Tool Agent

Configure an agent in `~/.openclaw/openclaw.json` that uses multiple tools:

```json5
// ~/.openclaw/openclaw.json
{
  agent: {
    model: "anthropic/claude-sonnet-4-5",
    systemPrompt: "You are a DevOps assistant with shell and file access.",
  },

  agents: {
    // A specialized "ops" agent
    ops: {
      model: "anthropic/claude-opus-4",
      workspace: "~/projects/my-infra",
      tools: {
        bash: { allow: true },
        read: { allow: true },
        write: { allow: true },
        browser: { allow: false },  // Disallow for security
      },
    },
  },
}
```

**Trigger it:**

```bash
openclaw agent --agent ops --message "Check disk usage and alert if >90%"
```

---

## 7. Building CLI Applications with OpenClaw

### 7.1 Project Scaffolding

```bash
mkdir my-openclaw-app
cd my-openclaw-app
npm init -y
npm install @openclaw/ai @openclaw/sdk

# Create project-level openclaw config
cat > openclaw.json << 'EOF'
{
  "agent": {
    "model": "anthropic/claude-sonnet-4-5"
  },
  "workspace": "./workspace"
}
EOF

# Create workspace with agent instructions
mkdir workspace
cat > workspace/AGENTS.md << 'EOF'
# My App Agent

You are an assistant for MyApp. You help users with...

## Your capabilities
- Access to the project codebase
- Ability to run tests and diagnostics
EOF
```

### 7.2 Configuration Schema

The primary config file is at `~/.openclaw/openclaw.json` (global) or `./openclaw.json` (project-level):

```json5
{
  // LLM model selection: "<provider>/<model-id>"
  agent: {
    model: "anthropic/claude-sonnet-4-5",
    // Other options: "openai/gpt-4o", "ollama/llama3.2", "google/gemini-2.5-pro"

    // System prompt files (loaded from workspace directory)
    systemPrompt: "optional inline prompt text",
    workspace: "~/.openclaw/workspace",

    // Max tokens per turn
    maxTokens: 8192,

    // Thinking budget ("low" | "medium" | "high")
    thinking: "high",
  },

  // Channel configurations
  channels: {
    telegram: {
      token: "BOT_TOKEN",
      allowFrom: [123456789],  // Telegram user IDs
    },
    whatsapp: {
      allowFrom: ["+15555550123"],
      groups: {
        "*": { requireMention: true }
      },
    },
    discord: {
      token: "DISCORD_BOT_TOKEN",
      dmPolicy: "pairing",  // "open" | "pairing" | "closed"
    },
    slack: {
      appToken: "xapp-...",
      botToken: "xoxb-...",
    },
  },

  // Multi-agent routing
  agents: {
    // Named agents
    "code-reviewer": {
      model: "anthropic/claude-opus-4",
      workspace: "~/projects",
    },
    "data-analyst": {
      model: "openai/gpt-4o",
      workspace: "~/data",
    },

    // Default settings applied to all agents
    defaults: {
      sandbox: {
        mode: "non-main",   // Sandbox non-main sessions
        backend: "docker",
      },
    },

    // Routing rules
    routing: [
      {
        channel: "telegram",
        sender: "123456789",
        agent: "code-reviewer",
      },
    ],
  },

  // MCP server integration
  mcp: {
    servers: {
      "my-server": {
        command: "node",
        args: ["./my-mcp-server.mjs"],
      },
    },
  },
}
```

### 7.3 Agent Configuration Files

Agents read their instructions from files in the workspace:

| File | Purpose |
|------|---------|
| `AGENTS.md` | Primary system prompt (instructions, capabilities, rules) |
| `SOUL.md` | Personality and behavioral traits |
| `TOOLS.md` | Tool usage guidance and allowed tools |
| `skills/<name>/SKILL.md` | Domain-specific skill packs |

**Example `AGENTS.md`:**

```markdown
# MyApp Assistant

You are an intelligent assistant for MyApp, a SaaS platform.

## Your role
- Help developers debug issues
- Review code and suggest improvements
- Monitor system health

## Rules
- Always check logs before suggesting solutions
- Never modify production config without explicit confirmation
- Always explain your reasoning

## Available tools
- `bash`: Run diagnostic commands
- `read`: Read configuration and log files
```

### 7.4 Routing & Multi-Agent Setup

```
                     Incoming Messages
                           |
                           v
                   +---------------+
                   |    Router     |
                   |  (Rules-based)|
                   +-------+-------+
                           |
         +-----------------+-----------------+
         |                 |                 |
         v                 v                 v
   +----------+     +----------+     +----------+
   |  Agent   |     |  Agent   |     |  Agent   |
   |  "main"  |     |  "ops"   |     |  "data"  |
   |          |     |          |     |          |
   | Claude   |     | GPT-4o   |     | Gemini   |
   +----------+     +----------+     +----------+
```

**CLI commands:**

```bash
# Add a named agent
openclaw agents add \
  --name "code-reviewer" \
  --model "anthropic/claude-opus-4" \
  --workspace "~/projects"

# List all agents
openclaw agents list

# Bind a channel/sender to an agent
openclaw agents bind --agent code-reviewer --channel telegram --sender 123456789

# See current bindings
openclaw agents bindings
```

---

## 8. Integrating with Any Application

OpenClaw exposes several integration surfaces. Choose the one that fits your stack:

```
+-------------------------------------------------------------------------+
|                     INTEGRATION SURFACES                                |
+-------------------+-----------------+--------------+--------------------+
|  WebSocket RPC    |   HTTP REST     |  CLI Pipe    |  Webhooks          |
|  (Bidirectional)  |  (Request/resp) |  (stdin/out) |  (Event push)      |
+-------------------+-----------------+--------------+--------------------+
|  Real-time apps   |  Backend APIs   |  Scripts,    |  CI/CD, serverless |
|  Chat interfaces  |  Integrations   |  automation  |  Event-driven      |
+-------------------+-----------------+--------------+--------------------+
```

### 8.1 Gateway RPC / WebSocket Protocol

The Gateway exposes a WebSocket endpoint at `ws://localhost:18789/ws`.

**Connection flow:**

```
Client                           Gateway
  |                                 |
  |-- WS Connect ------------------>|
  |                                 |
  |-- auth { token: "..." } ------->|
  |<-- { type: "auth_ok" } ---------|
  |                                 |
  |-- agent_turn { msg: "..." } --->|
  |<-- { type: "text_delta", d:"…"} |  (streaming)
  |<-- { type: "text_delta", d:"…"} |
  |<-- { type: "turn_done" } -------|
```

**JavaScript client example:**

```javascript
// gateway-client.mjs
import WebSocket from "ws";

const ws = new WebSocket("ws://localhost:18789/ws");

ws.on("open", () => {
  // Authenticate (get token via: openclaw gateway token)
  ws.send(JSON.stringify({
    type: "auth",
    token: process.env.OPENCLAW_GATEWAY_TOKEN,
  }));
});

ws.on("message", (data) => {
  const event = JSON.parse(data);

  if (event.type === "auth_ok") {
    // Send an agent turn
    ws.send(JSON.stringify({
      type: "agent_turn",
      session: "my-app-session",
      message: "Analyze today's sales data and generate a summary",
    }));
  }

  if (event.type === "text_delta") {
    process.stdout.write(event.delta);
  }

  if (event.type === "turn_done") {
    process.stdout.write("\n");
    ws.close();
  }
});
```

**Or use the official Gateway Client SDK:**

```javascript
import { GatewayClient } from "@openclaw/gateway-client";

const client = new GatewayClient({
  url: "ws://localhost:18789/ws",
  token: process.env.OPENCLAW_GATEWAY_TOKEN,
});

await client.connect();

const response = await client.agentTurn({
  session: "my-app-session",
  message: "Summarize the latest news",
  thinking: "high",
});

console.log(response.text);
await client.disconnect();
```

### 8.2 HTTP REST Endpoints

The Gateway also exposes HTTP endpoints:

```bash
# Health check (no auth required)
curl http://localhost:18789/health

# Get gateway status
curl -H "Authorization: Bearer $TOKEN" http://localhost:18789/api/status

# List sessions
curl -H "Authorization: Bearer $TOKEN" http://localhost:18789/api/sessions

# Trigger an agent turn
curl -X POST http://localhost:18789/api/agent/turn \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "session": "my-app-session",
    "message": "What is the weather in Tokyo?",
    "agent": "main"
  }'
```

### 8.3 Process Pipe (stdin/stdout)

The simplest integration — treat OpenClaw as a subprocess:

```bash
# Pipe from your application
echo "Summarize these logs: $(cat /var/log/app.log | tail -50)" | \
  openclaw agent --output text
```

```python
# python-integration.py
import subprocess
import json

def ask_agent(message: str, session: str = "default") -> str:
    """Send a message to the OpenClaw agent and get a response."""
    result = subprocess.run(
        [
            "openclaw", "agent",
            "--message", message,
            "--session", session,
            "--output", "json",
        ],
        capture_output=True,
        text=True,
        timeout=120,
    )

    if result.returncode != 0:
        raise RuntimeError(f"Agent error: {result.stderr}")

    data = json.loads(result.stdout)
    return data.get("text", "")


# Usage examples
response = ask_agent("What is 2 + 2?")
print(response)  # "4"

# With conversation context
response = ask_agent(
    "Analyze this code:\n```python\nfor i in range(10): print(i)\n```",
    session="code-review-session"
)
```

### 8.4 Skills as Integration Adapters

Skills can act as "API adapters" that teach the agent how to interact with your application:

```markdown
<!-- workspace/skills/my-app-api/SKILL.md -->
---
name: my-app-api
description: Integration with MyApp REST API
---

# MyApp API Integration

## Base URL
https://api.myapp.com/v2

## Authentication
Always include the Authorization header:
  Authorization: Bearer $MY_APP_API_KEY

## Available Endpoints

### GET /users
List all users. Returns JSON array.

### POST /tasks
Create a task. Body: { title, description, assignee_id }

### GET /metrics
Get system metrics. Returns { cpu, memory, requests_per_second }.

## Usage pattern
When interacting with MyApp, use bash with curl:
```bash
curl -H "Authorization: Bearer $MY_APP_API_KEY" https://api.myapp.com/v2/metrics
```
```

**Install and activate the skill:**
```bash
openclaw skills add ./workspace/skills/my-app-api
openclaw agent --message "Get the current CPU usage from MyApp" --skill my-app-api
```

### 8.5 Webhooks

OpenClaw can receive webhooks from external services:

```json5
// ~/.openclaw/openclaw.json
{
  webhooks: {
    inbound: {
      enabled: true,
      path: "/webhook/github",
      secret: "my-webhook-secret",
    }
  }
}
```

```bash
# Send an event from your app to OpenClaw
curl -X POST http://localhost:18789/webhook/github \
  -H "X-Hub-Signature-256: sha256=..." \
  -H "Content-Type: application/json" \
  -d '{
    "event": "push",
    "repository": "my-repo",
    "commits": [{"message": "Fix login bug"}]
  }'
```

### 8.6 MCP (Model Context Protocol) Bridge

OpenClaw supports MCP servers, letting you expose any tool to the agent:

```javascript
// my-mcp-server.mjs
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server(
  { name: "my-app-tools", version: "1.0.0" },
  { capabilities: { tools: {} } }
);

// Register tools
server.setRequestHandler("tools/list", async () => ({
  tools: [
    {
      name: "get_sales_data",
      description: "Get sales data for a date range",
      inputSchema: {
        type: "object",
        properties: {
          start_date: { type: "string" },
          end_date: { type: "string" },
        },
        required: ["start_date", "end_date"],
      },
    },
  ],
}));

server.setRequestHandler("tools/call", async (req) => {
  const { name, arguments: args } = req.params;
  if (name === "get_sales_data") {
    const data = await fetchSalesData(args.start_date, args.end_date);
    return { content: [{ type: "text", text: JSON.stringify(data) }] };
  }
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

**Register with OpenClaw:**
```bash
openclaw mcp add \
  --name "my-app-tools" \
  --command "node" \
  --args "./my-mcp-server.mjs"
```

---

## 9. Plugin System

### 9.1 Plugin SDK

OpenClaw has a plugin system for adding new channels, providers, or tools.

```
extensions/my-plugin/
+-- package.json
+-- src/
|   +-- index.ts          # Plugin entry point
|   +-- channel.ts        # Channel adapter (if applicable)
|   +-- types.ts          # Type definitions
+-- dist/                 # Compiled output
```

**Plugin entry point:**

```typescript
// extensions/my-plugin/src/index.ts
import type { OpenClawPlugin } from "@openclaw/plugin-sdk";

const plugin: OpenClawPlugin = {
  name: "my-plugin",
  version: "1.0.0",

  async activate(ctx) {
    // Register channel, tools, or providers
    ctx.channels.register({
      id: "my-channel",
      name: "My Channel",
      adapter: new MyChannelAdapter(ctx),
    });
  },

  async deactivate() {
    // Cleanup resources
  },
};

export default plugin;
```

### 9.2 Channel Plugin Example

```typescript
// Channel adapter that bridges OpenClaw to a custom platform
import type {
  ChannelAdapter,
  InboundMessage,
  OutboundMessage
} from "@openclaw/plugin-sdk";

export class MyChannelAdapter implements ChannelAdapter {
  async connect(): Promise<void> {
    this.client = new MyPlatformClient(this.config.apiKey);
    await this.client.connect();

    // Forward inbound messages to OpenClaw's router
    this.client.on("message", (msg) => {
      this.emit("message", {
        id: msg.id,
        sessionKey: `my-channel-${msg.chatId}`,
        sender: msg.userId,
        content: { type: "text", text: msg.text },
        timestamp: Date.now(),
      } satisfies InboundMessage);
    });
  }

  async send(msg: OutboundMessage): Promise<void> {
    await this.client.sendMessage(msg.chatId, msg.text);
  }

  async disconnect(): Promise<void> {
    await this.client.disconnect();
  }
}
```

---

## 10. Skills System

### 10.1 Anatomy of a Skill

Skills are Markdown files with YAML frontmatter, stored at:
- `~/.openclaw/workspace/skills/<name>/SKILL.md` (global user skills)
- `./workspace/skills/<name>/SKILL.md` (project-level skills)
- ClawHub registry skills (installed via `openclaw skills install`)

```markdown
---
name: my-skill
description: Brief description used for automatic skill matching
version: "1.0"
---

# My Skill Title

Content injected into the agent's system prompt when this skill is active.

## Instructions
- Step 1: ...
- Step 2: ...

## Examples
...
```

### 10.2 Writing a Custom Skill

**Example: GitHub PR Reviewer Skill**

```markdown
<!-- workspace/skills/github-pr-reviewer/SKILL.md -->
---
name: github-pr-reviewer
description: Skill for reviewing GitHub pull requests with detailed feedback
---

# GitHub PR Reviewer

You are an expert code reviewer. When reviewing PRs:

## Review Checklist
1. **Correctness**: Does the code do what it claims?
2. **Security**: Are there any vulnerabilities?
3. **Performance**: Are there any obvious bottlenecks?
4. **Style**: Does it follow the project conventions?
5. **Tests**: Are there adequate tests?

## How to review
Use bash to examine the diff:
```bash
git diff main...HEAD
git log main...HEAD --oneline
```

## Output format
Provide:
- **Summary**: 2-3 sentence overview
- **Issues**: Numbered list (CRITICAL, WARNING, SUGGESTION)
- **Verdict**: APPROVE / REQUEST CHANGES / COMMENT
```

**Install and use:**
```bash
# Install skill
openclaw skills add ./workspace/skills/github-pr-reviewer

# Use with agent
openclaw agent --message "Review the open PR" --skill github-pr-reviewer
```

---

## 11. Security Model

```
+-----------------------------------------------------+
|                  SECURITY LAYERS                     |
|                                                      |
|  Layer 1: Network Access                             |
|  +-- Binds to 127.0.0.1 by default                  |
|  +-- Use Tailscale for remote access                 |
|  +-- Never expose raw port 18789 to internet         |
|                                                      |
|  Layer 2: Channel Auth                               |
|  +-- allowFrom lists (whitelist specific senders)    |
|  +-- DM pairing (require code exchange)              |
|  +-- requireMention for group chats                  |
|                                                      |
|  Layer 3: Gateway Auth Token                         |
|  +-- Required for all API/WS calls                   |
|  +-- Generate: openclaw gateway token                |
|                                                      |
|  Layer 4: Tool Sandboxing                            |
|  +-- main session: full local access (trusted user)  |
|  +-- non-main sessions: Docker sandbox               |
|  +-- Allowlist/denylist specific tools               |
+-----------------------------------------------------+
```

**Sandbox configuration:**
```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",     // Sandbox all non-main sessions
        backend: "docker",
        allow: ["bash", "read", "write", "edit"],
        deny: ["browser", "canvas", "gateway"],
      },
    },
  },
}
```

**DM policy management:**
```bash
# Run comprehensive security check
openclaw doctor

# Approve a pairing request from a new user
openclaw pairing approve telegram <code>

# Set DM policy
openclaw config set channels.telegram.dmPolicy pairing
```

---

## 12. Deployment Patterns

### Pattern 1: Local Developer Machine (Default)

```
[You] -- WhatsApp/Telegram --> [OpenClaw daemon] --> [Claude API]
                                       |
                                 (~/.openclaw/)
                                  your workspace
```

```bash
openclaw onboard --install-daemon
openclaw gateway status
```

### Pattern 2: Home Server / VPS

```
[You] -- Tailscale VPN --> [Server: OpenClaw] --> [LLM API]
```

```bash
# On server
npm install -g openclaw@latest
openclaw onboard --install-daemon
openclaw config set gateway.tailscale.enabled true
```

### Pattern 3: Docker Container

```bash
# Using official Dockerfile
docker build -t my-openclaw .

docker run -d \
  -e ANTHROPIC_API_KEY=sk-ant-... \
  -e TELEGRAM_TOKEN=... \
  -v ~/.openclaw:/root/.openclaw \
  -p 18789:18789 \
  my-openclaw

# Or with docker-compose
docker compose up -d
```

### Pattern 4: Integration in Your Web App

```
Browser --> Your Backend --> OpenClaw Gateway --> LLM
               |
         (proxy agent turns,
          manage sessions)
```

```javascript
// Express.js SSE streaming integration
import express from "express";

const app = express();

app.post("/api/chat", async (req, res) => {
  const { message, sessionId } = req.body;

  // Set SSE headers for streaming response
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");

  // Spawn openclaw agent as a subprocess
  const proc = spawn("openclaw", [
    "agent",
    "--message", message,
    "--session", sessionId,
    "--output", "json-stream",
  ]);

  proc.stdout.on("data", (data) => {
    const event = JSON.parse(data);
    if (event.type === "text_delta") {
      res.write(`data: ${JSON.stringify({ delta: event.delta })}\n\n`);
    }
  });

  proc.on("close", () => {
    res.write("data: [DONE]\n\n");
    res.end();
  });
});

app.listen(3000);
```

### Pattern 5: CI/CD Pipeline

```yaml
# .github/workflows/ai-review.yml
name: AI Code Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  ai-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Install OpenClaw
        run: npm install -g openclaw@latest

      - name: Configure OpenClaw
        run: |
          mkdir -p ~/.openclaw
          echo '{"agent":{"model":"anthropic/claude-sonnet-4-5"}}' \
            > ~/.openclaw/openclaw.json

      - name: Run AI Review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          DIFF=$(git diff origin/main...HEAD)
          REVIEW=$(echo "Review this PR diff:\n\n$DIFF" | \
            openclaw agent --output text --local)
          echo "$REVIEW" >> $GITHUB_STEP_SUMMARY
```

---

## 13. Configuration Reference

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `ANTHROPIC_API_KEY` | Anthropic Claude API key | — |
| `OPENAI_API_KEY` | OpenAI API key | — |
| `GOOGLE_API_KEY` | Google Gemini API key | — |
| `OPENCLAW_CONFIG_DIR` | Config directory override | `~/.openclaw` |
| `OPENCLAW_GATEWAY_URL` | Remote gateway URL | `http://localhost:18789` |
| `OPENCLAW_GATEWAY_TOKEN` | Gateway auth token | — |
| `OPENCLAW_LOG_LEVEL` | Log level (debug/info/warn/error) | `info` |
| `OLLAMA_HOST` | Ollama server URL | `http://localhost:11434` |

### Key CLI Flags

```bash
# Global flags (work with any command)
openclaw [command] \
  --port 18789           # Gateway port
  --verbose              # Verbose output
  --no-color             # Disable color
  --output json|text     # Output format
  --log-level debug      # Log level

# Agent command flags
openclaw agent \
  --message "..."        # Message to send
  --agent <name>         # Named agent (default: "main")
  --session <id>         # Session ID
  --thinking high|med|low # Thinking budget
  --timeout 60s          # Turn timeout
  --local                # Skip gateway, run locally
  --deliver <channel>    # Also deliver to channel

# Gateway command flags
openclaw gateway start|stop|status|restart \
  --port 18789           # Port to listen on
  --host 127.0.0.1       # Host to bind
```

---

## 14. Troubleshooting & Diagnostics

```bash
# Run comprehensive health check
openclaw doctor

# Check gateway status
openclaw gateway status

# View live logs
openclaw logs --follow

# Check channel connections
openclaw channels status

# List active sessions
openclaw sessions list

# View model catalog
openclaw models list

# Test a model connection
openclaw models test anthropic/claude-sonnet-4-5

# Reset a session
openclaw sessions reset --session my-session-id

# Check security issues
openclaw security check
```

### Common Issues

| Problem | Solution |
|---------|----------|
| Gateway not starting | Run `openclaw doctor`, check port 18789 availability |
| Channel not connecting | Run `openclaw channels status`, verify token/credentials |
| Agent not responding | Verify API key with `openclaw models test` |
| Permission denied (DM) | Check `allowFrom` config and DM pairing status |
| Slow responses | Increase timeout: `--timeout 120s` |
| Context too long | Clear session: `openclaw sessions reset --session <id>` |
| Windows path issues | Use WSL2 or ensure Node is in PATH |

---

## Resources

- **Official Docs**: https://docs.openclaw.ai
- **Getting Started**: https://docs.openclaw.ai/start/getting-started
- **Architecture**: https://docs.openclaw.ai/concepts/architecture
- **Agent Concepts**: https://docs.openclaw.ai/concepts/agent
- **ClawHub (Skills)**: https://clawhub.ai
- **Discord**: https://discord.gg/clawd
- **GitHub**: https://github.com/openclaw/openclaw
- **Website**: https://openclaw.ai
- **DeepWiki**: https://deepwiki.com/openclaw/openclaw

---

*Built for Molty, a space lobster AI assistant. OpenClaw is MIT Licensed.*
*You are responsible for your own LLM API costs.*
