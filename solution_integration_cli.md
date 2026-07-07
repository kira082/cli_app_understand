# AgentBuilder — Solution Integration & CLI Guide

> **Your AI Agent Platform. Every Application. Every Protocol. One Integration Layer.**

---

## Table of Contents

1. [Vision & Integration Philosophy](#1-vision--integration-philosophy)
2. [AgentBuilder Integration Architecture](#2-agentbuilder-integration-architecture)
3. [The 8 Integration Surfaces](#3-the-8-integration-surfaces)
4. [Platform Integrations](#4-platform-integrations)
   - [n8n (Workflow Automation)](#41-n8n-workflow-automation)
   - [Langflow / Flowise (LangChain Visual Builders)](#42-langflow--flowise-langchain-visual-builders)
   - [OpenClaw (AI Gateway)](#43-openclaw-ai-gateway)
   - [Claude Code (Anthropic)](#44-claude-code-anthropic)
   - [ChatGPT / OpenAI Platform](#45-chatgpt--openai-platform)
   - [Google Gemini / Vertex AI](#46-google-gemini--vertex-ai)
5. [Application Type Integrations](#5-application-type-integrations)
   - [Web Applications](#51-web-applications)
   - [Mobile Applications](#52-mobile-applications)
   - [Databases](#53-databases)
   - [CRM & Business Platforms](#54-crm--business-platforms)
   - [CI/CD & DevOps](#55-cicd--devops)
   - [Cloud Platforms](#56-cloud-platforms)
6. [CLI Design Blueprint](#6-cli-design-blueprint)
7. [Integration Node System (n8n-style)](#7-integration-node-system-n8n-style)
8. [MCP Gateway Implementation](#8-mcp-gateway-implementation)
9. [Security & Auth Model](#9-security--auth-model)
10. [Deployment Patterns](#10-deployment-patterns)
11. [Integration Quickstart Recipes](#11-integration-quickstart-recipes)
12. [SDK Reference](#12-sdk-reference)
13. [Observability & Governance](#13-observability--governance)
14. [Integration Roadmap](#14-integration-roadmap)

---

## 1. Vision & Integration Philosophy

### The Problem AgentBuilder Solves

Before integration hubs like n8n, every application needed a custom connector to every other application. With N apps and M tools, you needed **N × M connectors** — an explosion of bespoke integrations.

```
BEFORE (N × M problem):
App A -----> Tool 1
App A -----> Tool 2
App A -----> Tool 3
App B -----> Tool 1
App B -----> Tool 2
App B -----> Tool 3
...= N*M connections (maintenance nightmare)

AFTER (N + M with AgentBuilder):
App A ---+                    +---> Tool 1
App B ---+--> AgentBuilder <--+--> Tool 2
App C ---+                    +---> Tool 3
...= N+M connections (single hub)
```

### AgentBuilder's Integration Promise

AgentBuilder is a **universal AI orchestration hub** that acts as the intelligent middleware between:

- **Any AI agent** (Claude Code, OpenClaw, Langflow, custom agents)
- **Any automation platform** (n8n, Zapier, Make, Langflow)  
- **Any application** (web apps, mobile, databases, CRMs, ERPs)
- **Any protocol** (REST, WebSocket, MCP, CLI, webhook, gRPC, message queue)

### Core Design Principles

| Principle | Description |
|-----------|-------------|
| **Protocol Agnostic** | Speak REST, MCP, WebSocket, CLI, gRPC — whatever the target understands |
| **Agent Native** | First-class support for multi-agent orchestration and tool calling |
| **CLI First** | Every feature accessible from terminal; pipe-friendly; scriptable |
| **Event Driven** | Webhooks and pub/sub as primary real-time mechanism |
| **Security By Default** | Token auth, sandbox execution, audit logging out of the box |
| **Open Extension** | Plugin/node system — anyone can add an integration |

---

## 2. AgentBuilder Integration Architecture

```
+============================================================================================+
|                              AGENTBUILDER PLATFORM                                          |
|                                                                                              |
|  +------------------+  +------------------+  +------------------+  +------------------+   |
|  |  INBOUND LAYER   |  |  ORCHESTRATION   |  |  AGENT RUNTIME   |  |  OUTBOUND LAYER  |   |
|  |                  |  |     LAYER        |  |                  |  |                  |   |
|  | - REST API       |  | - Workflow Engine|  | - Agent Sessions |  | - REST Calls     |   |
|  | - WebSocket      |  | - Node/Plugin Bus|  | - LLM Routing    |  | - Webhook Push   |   |
|  | - Webhook Recv   |  | - Event Router   |  | - Tool Executor  |  | - MCP Server     |   |
|  | - CLI Input      |  | - State Manager  |  | - Memory Store   |  | - CLI Invocation |   |
|  | - MCP Client     |  | - Auth Gateway   |  | - Skill Loader   |  | - Stream to UI   |   |
|  | - File Watcher   |  | - Rate Limiter   |  | - Sandbox Engine |  | - Queue Push     |   |
|  +------------------+  +------------------+  +------------------+  +------------------+   |
|           |                    |                     |                      |              |
|           +--------------------+---------------------+----------------------+              |
|                                          |                                                  |
|                               +----------+----------+                                       |
|                               |   INTEGRATION HUB   |                                       |
|                               |    (Plugin System)   |                                       |
|                               |                      |                                       |
|                               | +--------+ +------+  |                                       |
|                               | | n8n    | |Claude|  |                                       |
|                               | | Node   | | Code |  |                                       |
|                               | +--------+ +------+  |                                       |
|                               | +--------+ +------+  |                                       |
|                               | |OpenClaw| |Lang  |  |                                       |
|                               | |  Node  | |flow  |  |                                       |
|                               | +--------+ +------+  |                                       |
|                               | +--------+ +------+  |                                       |
|                               | |Webhook | | MCP  |  |                                       |
|                               | | Node   | |Bridge|  |                                       |
|                               | +--------+ +------+  |                                       |
|                               +---------------------+                                        |
+============================================================================================+
         ^                                                              |
         |          EXTERNAL WORLD                                      v
+--------+--------+  +-----------+  +----------+  +-------------------+---------+
|  n8n workflows  |  | Langflow  |  | Flowise  |  |  Claude Code  | OpenClaw   |
+-----------------+  +-----------+  +----------+  +-----------------------------+
+--------+--------+  +-----------+  +----------+  +-------------------+---------+
|  Web Apps/APIs  |  |  Databases|  |   CRMs   |  | GitHub/GitLab | Slack/Teams|
+-----------------+  +-----------+  +----------+  +-----------------------------+
+--------+--------+  +-----------+  +----------+  +-------------------+---------+
|  Mobile Apps    |  | IoT/Edge  |  |  CI/CD   |  | ChatGPT | Gemini | Ollama  |
+-----------------+  +-----------+  +----------+  +-----------------------------+
```

### Integration Flow: End-to-End

```
External Trigger                 AgentBuilder Core                  Output Target
      |                                |                                  |
      | [1] Inbound Event              |                                  |
      |---HTTP/WS/CLI/File------------>|                                  |
      |                                |                                  |
      |                         [2] Auth & Rate Limit                     |
      |                                |                                  |
      |                         [3] Route to Agent/Flow                   |
      |                                |                                  |
      |                         [4] Build Context                         |
      |                         (system prompt, tools, skills)            |
      |                                |                                  |
      |                         [5] LLM Turn (streaming)                  |
      |                                |                                  |
      |                         [6] Tool Calls                            |
      |                         (bash/API/MCP/webhook)                    |
      |                                |                                  |
      |                         [7] Response Ready                        |
      |                                |----HTTP/WS/CLI/Webhook---------->|
      |                                |                                  |
      |                         [8] Audit Log + Metrics                   |
```

---

## 3. The 8 Integration Surfaces

AgentBuilder exposes 8 distinct integration surfaces. Use whichever fits your application:

```
+-----------------------------------------------------------------------------------+
| SURFACE          | PROTOCOL          | USE CASE                   | BEST FOR      |
+-----------------------------------------------------------------------------------+
| REST API         | HTTP/HTTPS        | Request-response calls      | Backends, CI  |
| WebSocket / SSE  | WS / HTTP stream  | Real-time streaming         | Chat UIs      |
| CLI / Pipe       | stdin/stdout      | Scripting, shell, agent use | DevOps, bots  |
| Webhook Receive  | HTTP POST         | Event-driven triggers       | Notifications |
| Webhook Send     | HTTP POST (out)   | Push results to apps        | n8n, Zapier   |
| MCP Bridge       | JSON-RPC 2.0      | Agent tool calling          | Claude, LLMs  |
| SDK Embed        | Library import    | In-process integration      | Custom apps   |
| File/Folder Watch| inotify/FSEvents  | Folder-based workflows      | Batch, legacy |
+-----------------------------------------------------------------------------------+
```

### 3.1 REST API (Inbound + Outbound)

**Base URL:** `http://localhost:3000/api/v1` (default)

```
POST   /api/v1/agent/run          # Trigger an agent turn
GET    /api/v1/agent/stream       # SSE streaming response
POST   /api/v1/flows/run          # Run a flow/workflow
GET    /api/v1/flows              # List flows
POST   /api/v1/flows              # Create a flow
GET    /api/v1/agents             # List agents
POST   /api/v1/agents             # Create agent
GET    /api/v1/sessions           # List sessions
DELETE /api/v1/sessions/:id       # Clear session
GET    /api/v1/health             # Health check
GET    /api/v1/integrations       # List installed integrations
POST   /api/v1/integrations/run   # Run an integration node
POST   /api/v1/webhooks/register  # Register a webhook endpoint
GET    /api/v1/metrics            # Prometheus metrics
```

**Example: Trigger Agent Turn (REST)**

```bash
curl -X POST http://localhost:3000/api/v1/agent/run \
  -H "Authorization: Bearer $AGENTBUILDER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "agent":   "my-agent",
    "session": "session-abc123",
    "message": "Analyze the sales report and flag anomalies",
    "context": {
      "workspace": "/projects/sales",
      "tools": ["read", "bash", "http"]
    }
  }'
```

**Response (streaming SSE):**

```
data: {"type":"text_delta","delta":"Analyzing"}
data: {"type":"text_delta","delta":" the report..."}
data: {"type":"tool_call","name":"read","args":{"path":"report.csv"}}
data: {"type":"tool_result","name":"read","result":"...csv data..."}
data: {"type":"text_delta","delta":"Found 3 anomalies: ..."}
data: {"type":"turn_done","usage":{"input":450,"output":210}}
```

### 3.2 WebSocket / SSE (Bidirectional Streaming)

```
ws://localhost:3000/ws          # WebSocket (bidirectional)
http://localhost:3000/sse       # Server-Sent Events (server->client)
```

**JavaScript WebSocket Client:**

```javascript
// agentbuilder-ws-client.mjs
const ws = new WebSocket("ws://localhost:3000/ws");

ws.onopen = () => {
  // Authenticate
  ws.send(JSON.stringify({ type: "auth", token: process.env.AGENTBUILDER_TOKEN }));
};

ws.onmessage = ({ data }) => {
  const event = JSON.parse(data);

  switch (event.type) {
    case "auth_ok":
      // Start an agent run
      ws.send(JSON.stringify({
        type: "agent_run",
        id: crypto.randomUUID(),           // For correlation
        agent: "main",
        session: "my-session",
        message: "Summarize today's news",
      }));
      break;

    case "text_delta":
      process.stdout.write(event.delta);
      break;

    case "turn_done":
      console.log("\n[done]", event.usage);
      ws.close();
      break;

    case "error":
      console.error("Error:", event.message);
      break;
  }
};
```

### 3.3 CLI / Pipe (stdin → stdout)

The AgentBuilder CLI is designed to be **pipe-friendly** and **scriptable**:

```bash
# Basic usage
agentbuilder run --message "Explain this error" --agent devops

# Pipe from another command
git diff HEAD~1 | agentbuilder run --agent code-reviewer --stdin

# Pipe TO another command (JSON output)
agentbuilder run --message "List 5 test cases" --output json | jq '.text'

# Chain with other tools
agentbuilder run --message "Check server health" \
  | tee -a /var/log/health.log \
  | mail -s "Daily Health Report" ops@company.com

# Use in scripts
RESULT=$(agentbuilder run --message "$TASK" --output json --quiet)
echo $RESULT | jq -r '.text'
```

### 3.4 Webhook Receive (Inbound Events)

Register AgentBuilder as a webhook target from any service:

```bash
# Register a webhook endpoint
agentbuilder webhook register \
  --name "github-push" \
  --path "/webhook/github" \
  --secret "your-webhook-secret" \
  --flow "code-review-flow" \
  --method POST

# Output: Webhook URL → http://your-host:3000/webhook/github
```

```json5
// Webhook configuration in agentbuilder.json
{
  webhooks: {
    inbound: [
      {
        name: "github-events",
        path: "/webhook/github",
        secret: "GITHUB_WEBHOOK_SECRET",
        events: ["push", "pull_request"],
        flow: "github-review-flow",
        agent: "code-reviewer",
        transform: "github-to-message",   // optional transform function
      },
      {
        name: "stripe-payments",
        path: "/webhook/stripe",
        secret: "STRIPE_WEBHOOK_SECRET",
        flow: "payment-notification-flow",
      },
      {
        name: "slack-events",
        path: "/webhook/slack",
        secret: "SLACK_SIGNING_SECRET",
        flow: "slack-bot-flow",
        agent: "main",
      },
    ],
  },
}
```

### 3.5 Webhook Send (Outbound Events)

Push results from AgentBuilder to any external system:

```json5
// agentbuilder.json
{
  outbound: {
    hooks: [
      {
        // After every completed agent turn, push to this URL
        event: "turn.complete",
        url: "https://your-n8n-instance.com/webhook/agentbuilder",
        method: "POST",
        headers: { "X-Secret": "shared-secret" },
        payload: "{{ turn.result }}",
      },
      {
        // On error, alert Slack
        event: "turn.error",
        url: "https://hooks.slack.com/services/...",
        payload: {
          text: "AgentBuilder error: {{ error.message }}"
        },
      },
    ],
  },
}
```

### 3.6 MCP Bridge (Model Context Protocol)

AgentBuilder acts as **both** an MCP server (exposing its agents as tools) and an MCP client (connecting to external MCP servers):

```
External LLM (Claude/GPT)               AgentBuilder MCP Server
       |                                         |
       |-- mcp/list_tools ---------------------->|
       |<-- [run_agent, list_flows, ...]---------|
       |                                         |
       |-- mcp/call_tool (run_agent) ----------->|
       |                                         | [executes agent turn]
       |<-- tool_result (agent response) --------|
```

```bash
# Register AgentBuilder as MCP server with Claude Code
agentbuilder mcp serve --port 3001 --stdio

# Add AgentBuilder MCP to Claude Code config (~/.claude/claude.json)
agentbuilder mcp register-in-claude --name "agentbuilder"

# Connect to external MCP servers FROM AgentBuilder
agentbuilder mcp connect \
  --name "github-mcp" \
  --command "npx @modelcontextprotocol/server-github" \
  --env "GITHUB_TOKEN=ghp_..."
```

### 3.7 SDK Embed (In-Process)

Embed AgentBuilder directly in your Node.js or Python application:

```javascript
// JavaScript / TypeScript
import { AgentBuilder, createAgent } from "@agentbuilder/sdk";

const ab = new AgentBuilder({
  gatewayUrl: "http://localhost:3000",
  token: process.env.AGENTBUILDER_TOKEN,
});

// Run an agent turn
const result = await ab.agent("main").run({
  session: "my-session",
  message: "Analyze this data",
  context: { data: myData },
});

// Stream the response
const stream = ab.agent("main").stream({ message: "Write a report" });
for await (const event of stream) {
  if (event.type === "text_delta") process.stdout.write(event.delta);
}
```

```python
# Python
from agentbuilder_sdk import AgentBuilder

ab = AgentBuilder(
    gateway_url="http://localhost:3000",
    token=os.environ["AGENTBUILDER_TOKEN"]
)

result = ab.agent("main").run(
    session="my-session",
    message="Summarize the document",
)
print(result.text)
```

### 3.8 File / Folder Watch

Monitor directories and trigger flows automatically:

```bash
# Watch a folder for new files
agentbuilder watch \
  --path "./incoming-documents" \
  --pattern "*.pdf" \
  --flow "document-processing-flow" \
  --agent "document-analyzer"

# Watch for changes and trigger analysis
agentbuilder watch \
  --path "./src" \
  --pattern "*.ts" \
  --on-change \
  --flow "code-review-flow"
```

```json5
// agentbuilder.json
{
  watchers: [
    {
      name: "document-inbox",
      path: "/incoming/docs",
      pattern: "*.{pdf,docx,txt}",
      flow: "document-analysis",
      debounce: 2000,
      recursive: true,
    },
  ],
}
```

---

## 4. Platform Integrations

### 4.1 n8n (Workflow Automation)

n8n is a visual workflow automation platform with 1,500+ integrations. AgentBuilder integrates with n8n in 4 ways:

#### A) AgentBuilder as n8n Trigger (Inbound from n8n)

```
n8n Workflow ---> HTTP Request Node ---> AgentBuilder REST API ---> Agent Turn
```

**n8n HTTP Request Node configuration:**
```json
{
  "method": "POST",
  "url": "http://your-agentbuilder:3000/api/v1/agent/run",
  "authentication": "headerAuth",
  "headerParameters": {
    "Authorization": "Bearer {{ $env.AGENTBUILDER_TOKEN }}"
  },
  "body": {
    "agent": "main",
    "session": "{{ $json.sessionId }}",
    "message": "{{ $json.userMessage }}"
  }
}
```

#### B) AgentBuilder as n8n Webhook Source (Push to n8n)

```
AgentBuilder Agent Turn ---> Webhook POST ---> n8n Webhook Trigger ---> n8n Flow
```

**AgentBuilder outbound webhook config:**
```json5
{
  outbound: {
    hooks: [
      {
        event: "turn.complete",
        url: "http://your-n8n:5678/webhook/agentbuilder-results",
        payload: {
          session: "{{ session.id }}",
          agent:   "{{ agent.name }}",
          text:    "{{ turn.text }}",
          tokens:  "{{ turn.usage }}",
        },
      },
    ],
  },
}
```

#### C) AgentBuilder Custom n8n Node

Install the AgentBuilder node directly inside n8n:

```bash
# In your n8n installation
npm install n8n-nodes-agentbuilder

# Or add to n8n's custom nodes directory
cp -r ./n8n-nodes-agentbuilder ~/.n8n/custom/
```

**Custom n8n Node (TypeScript):**

```typescript
// n8n-nodes-agentbuilder/src/AgentBuilder.node.ts
import {
  IExecuteFunctions,
  INodeExecutionData,
  INodeType,
  INodeTypeDescription,
  NodeOperationError,
} from "n8n-workflow";

export class AgentBuilderNode implements INodeType {
  description: INodeTypeDescription = {
    displayName: "AgentBuilder",
    name: "agentBuilder",
    group: ["transform"],
    version: 1,
    description: "Run AI agents via AgentBuilder platform",
    defaults: { name: "AgentBuilder" },
    inputs: ["main"],
    outputs: ["main"],
    credentials: [{ name: "agentBuilderApi", required: true }],
    properties: [
      {
        displayName: "Operation",
        name: "operation",
        type: "options",
        options: [
          { name: "Run Agent Turn", value: "runAgent" },
          { name: "Run Flow", value: "runFlow" },
          { name: "Get Session History", value: "getHistory" },
          { name: "Clear Session", value: "clearSession" },
        ],
        default: "runAgent",
      },
      {
        displayName: "Agent Name",
        name: "agentName",
        type: "string",
        default: "main",
        displayOptions: { show: { operation: ["runAgent"] } },
      },
      {
        displayName: "Message",
        name: "message",
        type: "string",
        typeOptions: { rows: 4 },
        default: "",
        description: "The message to send to the agent",
        displayOptions: { show: { operation: ["runAgent"] } },
      },
      {
        displayName: "Session ID",
        name: "sessionId",
        type: "string",
        default: "={{ $json.sessionId }}",
        description: "Session ID for conversation continuity",
      },
      {
        displayName: "Wait for Completion",
        name: "waitForCompletion",
        type: "boolean",
        default: true,
        description: "Wait for the full agent response",
      },
    ],
  };

  async execute(this: IExecuteFunctions): Promise<INodeExecutionData[][]> {
    const items = this.getInputData();
    const results: INodeExecutionData[] = [];
    const credentials = await this.getCredentials("agentBuilderApi");

    for (const item of items) {
      const operation = this.getNodeParameter("operation", 0) as string;

      if (operation === "runAgent") {
        const message   = this.getNodeParameter("message", 0) as string;
        const agentName = this.getNodeParameter("agentName", 0) as string;
        const sessionId = this.getNodeParameter("sessionId", 0) as string;

        try {
          const response = await this.helpers.request({
            method: "POST",
            url: `${credentials.baseUrl}/api/v1/agent/run`,
            headers: { Authorization: `Bearer ${credentials.token}` },
            body: { agent: agentName, session: sessionId, message },
            json: true,
          });

          results.push({
            json: {
              success: true,
              text: response.text,
              session: sessionId,
              usage: response.usage,
              agent: agentName,
            },
          });
        } catch (error) {
          throw new NodeOperationError(this.getNode(), error as Error);
        }
      }
    }

    return [results];
  }
}
```

#### D) n8n Trigger Node (n8n → AgentBuilder → n8n)

```typescript
// n8n-nodes-agentbuilder/src/AgentBuilderTrigger.node.ts
export class AgentBuilderTrigger implements INodeType {
  description: INodeTypeDescription = {
    displayName: "AgentBuilder Trigger",
    name: "agentBuilderTrigger",
    group: ["trigger"],
    version: 1,
    description: "Trigger n8n workflows when AgentBuilder events occur",
    inputs: [],
    outputs: ["main"],
    webhooks: [
      {
        name: "default",
        httpMethod: "POST",
        responseMode: "onReceived",
        path: "agentbuilder-events",
      },
    ],
    properties: [
      {
        displayName: "Events",
        name: "events",
        type: "multiOptions",
        options: [
          { name: "Turn Complete", value: "turn.complete" },
          { name: "Turn Error", value: "turn.error" },
          { name: "Flow Complete", value: "flow.complete" },
          { name: "Agent Created", value: "agent.created" },
        ],
        default: ["turn.complete"],
      },
    ],
  };

  async webhook(this: IWebhookFunctions): Promise<IWebhookResponseData> {
    const bodyData = this.getBodyData();
    return {
      workflowData: [[{ json: bodyData as IDataObject }]],
    };
  }
}
```

---

### 4.2 Langflow / Flowise (LangChain Visual Builders)

Both Langflow and Flowise expose their flows as REST APIs. AgentBuilder bridges them bidirectionally.

#### Connecting AgentBuilder → Langflow

```bash
# Register Langflow as an integration
agentbuilder integration add \
  --type langflow \
  --name "my-langflow" \
  --url "http://localhost:7860" \
  --api-key "your-langflow-key"

# Run a specific Langflow flow from AgentBuilder
agentbuilder integration run \
  --integration "my-langflow" \
  --flow-id "abc-def-123" \
  --input "Analyze customer sentiment from these reviews: ..."
```

**AgentBuilder Integration Node for Langflow:**

```javascript
// agentbuilder-plugins/langflow/index.mjs
export default {
  name: "langflow",
  version: "1.0.0",
  description: "Run Langflow flows from AgentBuilder",

  async execute({ config, input }) {
    const { url, apiKey, flowId } = config;

    const response = await fetch(`${url}/api/v1/run/${flowId}`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "x-api-key": apiKey,
      },
      body: JSON.stringify({
        input_value: input.message,
        output_type: "chat",
        input_type: "chat",
        tweaks: input.tweaks || {},
      }),
    });

    const result = await response.json();
    return {
      text: result.outputs[0].outputs[0].results.message.text,
      raw: result,
    };
  },
};
```

#### Connecting Langflow → AgentBuilder

In Langflow, add an **HTTP Request component** pointing to AgentBuilder:

```
Langflow Flow:
[Chat Input] --> [Custom Component: AgentBuilder] --> [Chat Output]

Custom Component Configuration:
  URL: http://your-agentbuilder:3000/api/v1/agent/run
  Method: POST
  Headers: { "Authorization": "Bearer {agentbuilder_token}" }
  Body: { "agent": "main", "message": "{input}" }
```

#### Connecting AgentBuilder → Flowise

```bash
agentbuilder integration add \
  --type flowise \
  --name "my-flowise" \
  --url "http://localhost:3001" \
  --chatflow-id "your-chatflow-id"

# Trigger a Flowise chatflow
agentbuilder integration run \
  --integration "my-flowise" \
  --input "What is the return policy?"
```

**Flowise API Integration:**

```javascript
// agentbuilder-plugins/flowise/index.mjs
export default {
  name: "flowise",
  version: "1.0.0",

  async execute({ config, input }) {
    const { url, chatflowId, apiKey } = config;

    const response = await fetch(`${url}/api/v1/prediction/${chatflowId}`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        ...(apiKey && { Authorization: `Bearer ${apiKey}` }),
      },
      body: JSON.stringify({
        question: input.message,
        history: input.history || [],
        overrideConfig: input.overrides || {},
      }),
    });

    const result = await response.json();
    return { text: result.text, sourceDocuments: result.sourceDocuments };
  },
};
```

---

### 4.3 OpenClaw (AI Gateway)

OpenClaw is a self-hosted AI agent gateway. AgentBuilder integrates with it as both a client and a routing target.

#### AgentBuilder → OpenClaw (Route tasks to OpenClaw agents)

```bash
# Register OpenClaw as integration
agentbuilder integration add \
  --type openclaw \
  --name "my-openclaw" \
  --url "http://localhost:18789" \
  --token "your-openclaw-token"

# Send a task to an OpenClaw agent
agentbuilder integration run \
  --integration "my-openclaw" \
  --agent "main" \
  --session "shared-session" \
  --message "Analyze the code repository"
```

**OpenClaw Integration Plugin:**

```javascript
// agentbuilder-plugins/openclaw/index.mjs
import WebSocket from "ws";

export default {
  name: "openclaw",
  version: "1.0.0",
  description: "Route agent tasks to OpenClaw Gateway",

  async execute({ config, input }) {
    const { url, token } = config;
    const wsUrl = url.replace("http", "ws") + "/ws";

    return new Promise((resolve, reject) => {
      const ws = new WebSocket(wsUrl);
      let fullText = "";

      ws.on("open", () => {
        ws.send(JSON.stringify({ type: "auth", token }));
      });

      ws.on("message", (data) => {
        const event = JSON.parse(data);

        if (event.type === "auth_ok") {
          ws.send(JSON.stringify({
            type: "agent_turn",
            session: input.session || "agentbuilder-session",
            message: input.message,
          }));
        }

        if (event.type === "text_delta") fullText += event.delta;

        if (event.type === "turn_done") {
          ws.close();
          resolve({ text: fullText, usage: event.usage });
        }

        if (event.type === "error") {
          ws.close();
          reject(new Error(event.message));
        }
      });

      ws.on("error", reject);
    });
  },
};
```

#### OpenClaw → AgentBuilder (Use AgentBuilder as an OpenClaw Skill)

Create a Skill in OpenClaw that calls back to AgentBuilder:

```markdown
<!-- ~/.openclaw/workspace/skills/agentbuilder-tools/SKILL.md -->
---
name: agentbuilder-tools
description: Access AgentBuilder platform tools and workflows
---

# AgentBuilder Tools

You can access AgentBuilder at http://localhost:3000/api/v1.
Use this token: $AGENTBUILDER_TOKEN

## Available AgentBuilder flows
Run any flow using:
```bash
curl -X POST http://localhost:3000/api/v1/flows/run \
  -H "Authorization: Bearer $AGENTBUILDER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"flow": "flow-name", "input": "..."}'
```
```

---

### 4.4 Claude Code (Anthropic)

Claude Code is Anthropic's terminal-based AI coding agent. AgentBuilder integrates via MCP.

#### Register AgentBuilder as an MCP Server for Claude Code

```bash
# Start AgentBuilder MCP server
agentbuilder mcp serve --port 3001

# Register with Claude Code (edits ~/.claude/claude.json automatically)
agentbuilder mcp register-in-claude

# Or manually add to ~/.claude/claude.json:
cat ~/.claude/claude.json
```

```json
{
  "mcpServers": {
    "agentbuilder": {
      "command": "agentbuilder",
      "args": ["mcp", "serve", "--stdio"],
      "env": {
        "AGENTBUILDER_TOKEN": "your-token-here",
        "AGENTBUILDER_URL": "http://localhost:3000"
      }
    }
  }
}
```

**AgentBuilder MCP Server (exposes tools to Claude):**

```typescript
// src/mcp/server.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";

const server = new Server(
  { name: "agentbuilder", version: "1.0.0" },
  { capabilities: { tools: {}, resources: {} } }
);

// Expose AgentBuilder's agents as MCP tools
server.setRequestHandler("tools/list", async () => ({
  tools: [
    {
      name: "run_agent",
      description: "Run an AgentBuilder agent with a message",
      inputSchema: {
        type: "object",
        properties: {
          agent:   { type: "string", description: "Agent name" },
          message: { type: "string", description: "Message to send" },
          session: { type: "string", description: "Session ID" },
        },
        required: ["message"],
      },
    },
    {
      name: "run_flow",
      description: "Execute an AgentBuilder workflow",
      inputSchema: {
        type: "object",
        properties: {
          flow:  { type: "string", description: "Flow name or ID" },
          input: { type: "object", description: "Flow input data" },
        },
        required: ["flow"],
      },
    },
    {
      name: "list_agents",
      description: "List all available AgentBuilder agents",
      inputSchema: { type: "object", properties: {} },
    },
    {
      name: "get_session_history",
      description: "Retrieve conversation history for a session",
      inputSchema: {
        type: "object",
        properties: {
          session: { type: "string" },
          limit:   { type: "number", default: 20 },
        },
        required: ["session"],
      },
    },
  ],
}));

server.setRequestHandler("tools/call", async (req) => {
  const { name, arguments: args } = req.params;
  const baseUrl = process.env.AGENTBUILDER_URL;
  const token   = process.env.AGENTBUILDER_TOKEN;

  const callApi = async (path: string, body?: object) => {
    const res = await fetch(`${baseUrl}/api/v1/${path}`, {
      method: body ? "POST" : "GET",
      headers: { "Authorization": `Bearer ${token}`, "Content-Type": "application/json" },
      body: body ? JSON.stringify(body) : undefined,
    });
    return res.json();
  };

  switch (name) {
    case "run_agent": {
      const result = await callApi("agent/run", args);
      return { content: [{ type: "text", text: result.text }] };
    }
    case "run_flow": {
      const result = await callApi("flows/run", args);
      return { content: [{ type: "text", text: JSON.stringify(result) }] };
    }
    case "list_agents": {
      const result = await callApi("agents");
      return { content: [{ type: "text", text: JSON.stringify(result.agents, null, 2) }] };
    }
    case "get_session_history": {
      const result = await callApi(`sessions/${args.session}/history`);
      return { content: [{ type: "text", text: JSON.stringify(result, null, 2) }] };
    }
    default:
      throw new Error(`Unknown tool: ${name}`);
  }
});

const transport = new StdioServerTransport();
await server.connect(transport);
```

---

### 4.5 ChatGPT / OpenAI Platform

#### AgentBuilder as a ChatGPT Plugin / Custom GPT Action

```json
// openapi.yaml (serve at /agentbuilder-openapi.json)
{
  "openapi": "3.1.0",
  "info": {
    "title": "AgentBuilder API",
    "version": "1.0.0"
  },
  "servers": [{ "url": "https://your-agentbuilder.com" }],
  "paths": {
    "/api/v1/agent/run": {
      "post": {
        "operationId": "runAgent",
        "summary": "Run an AI agent",
        "requestBody": {
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "properties": {
                  "message": { "type": "string" },
                  "agent":   { "type": "string" },
                  "session": { "type": "string" }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

#### OpenAI Function Calling → AgentBuilder

```javascript
// openai-integration.mjs
import OpenAI from "openai";

const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

// Define AgentBuilder as an OpenAI function/tool
const tools = [
  {
    type: "function",
    function: {
      name: "run_agentbuilder_agent",
      description: "Run a specialized AI agent via AgentBuilder platform",
      parameters: {
        type: "object",
        properties: {
          agent:   { type: "string", description: "Agent name (e.g., 'code-reviewer', 'data-analyst')" },
          message: { type: "string", description: "Task to give to the agent" },
          session: { type: "string", description: "Session ID for continuity" },
        },
        required: ["agent", "message"],
      },
    },
  },
];

// Handle tool calls
async function handleToolCall(toolCall) {
  if (toolCall.function.name === "run_agentbuilder_agent") {
    const args = JSON.parse(toolCall.function.arguments);
    const result = await fetch("http://localhost:3000/api/v1/agent/run", {
      method: "POST",
      headers: { "Authorization": `Bearer ${process.env.AGENTBUILDER_TOKEN}` },
      body: JSON.stringify(args),
    });
    return await result.json();
  }
}
```

---

### 4.6 Google Gemini / Vertex AI

```bash
# Register Gemini as a model provider in AgentBuilder
agentbuilder model add \
  --provider google \
  --model "gemini-2.5-pro" \
  --api-key "$GOOGLE_AI_KEY"

# Use Gemini for a specific agent
agentbuilder agent create \
  --name "research-agent" \
  --model "google/gemini-2.5-pro" \
  --workspace "./research"

# Run with Gemini
agentbuilder run \
  --agent "research-agent" \
  --message "Research the latest AI developments"
```

---

## 5. Application Type Integrations

### 5.1 Web Applications

**Frontend (React/Next.js) Integration:**

```jsx
// AgentBuilderChat.tsx
import { useState, useEffect } from "react";

const AGENTBUILDER_URL = process.env.NEXT_PUBLIC_AGENTBUILDER_URL;

export function AgentBuilderChat({ sessionId }: { sessionId: string }) {
  const [messages, setMessages] = useState([]);
  const [input, setInput] = useState("");
  const [streaming, setStreaming] = useState(false);

  const sendMessage = async () => {
    setStreaming(true);
    const userMsg = { role: "user", content: input };
    setMessages(prev => [...prev, userMsg]);
    setInput("");

    // SSE streaming response
    const res = await fetch(`${AGENTBUILDER_URL}/api/v1/agent/run`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${process.env.NEXT_PUBLIC_AGENTBUILDER_TOKEN}`,
      },
      body: JSON.stringify({ message: input, session: sessionId }),
    });

    const reader = res.body.getReader();
    const decoder = new TextDecoder();
    let agentText = "";

    while (true) {
      const { value, done } = await reader.read();
      if (done) break;

      const lines = decoder.decode(value).split("\n");
      for (const line of lines) {
        if (!line.startsWith("data: ")) continue;
        const event = JSON.parse(line.slice(6));
        if (event.type === "text_delta") {
          agentText += event.delta;
          setMessages(prev => {
            const newMsgs = [...prev];
            const lastMsg = newMsgs[newMsgs.length - 1];
            if (lastMsg?.role === "assistant") {
              lastMsg.content = agentText;
            } else {
              newMsgs.push({ role: "assistant", content: agentText });
            }
            return newMsgs;
          });
        }
      }
    }
    setStreaming(false);
  };

  return (
    <div className="chat-container">
      {messages.map((msg, i) => (
        <div key={i} className={`message ${msg.role}`}>{msg.content}</div>
      ))}
      <input value={input} onChange={e => setInput(e.target.value)} />
      <button onClick={sendMessage} disabled={streaming}>Send</button>
    </div>
  );
}
```

**Express.js Backend Integration:**

```javascript
// server.mjs
import express from "express";

const app = express();
app.use(express.json());

// Proxy AgentBuilder with server-side session management
app.post("/chat", async (req, res) => {
  const { message, userId } = req.body;
  const sessionId = `user-${userId}`;

  // Set SSE headers for streaming
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");

  const agentRes = await fetch("http://localhost:3000/api/v1/agent/run", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": `Bearer ${process.env.AGENTBUILDER_TOKEN}`,
    },
    body: JSON.stringify({ message, session: sessionId, agent: "customer-support" }),
  });

  // Forward the SSE stream
  for await (const chunk of agentRes.body) {
    res.write(chunk);
  }

  res.end();
});

app.listen(3000);
```

### 5.2 Mobile Applications

**React Native Integration:**

```javascript
// AgentBuilderService.js
class AgentBuilderService {
  constructor(baseUrl, token) {
    this.baseUrl = baseUrl;
    this.token = token;
  }

  async runAgent({ message, agentName = "main", sessionId }) {
    const response = await fetch(`${this.baseUrl}/api/v1/agent/run`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        "Authorization": `Bearer ${this.token}`,
      },
      body: JSON.stringify({
        message,
        agent: agentName,
        session: sessionId,
      }),
    });

    if (!response.ok) {
      throw new Error(`AgentBuilder error: ${response.status}`);
    }

    return response.json();
  }

  // WebSocket for real-time streaming
  streamAgent({ message, agentName, sessionId, onDelta, onDone }) {
    const ws = new WebSocket(`${this.baseUrl.replace("http", "ws")}/ws`);

    ws.onopen = () => {
      ws.send(JSON.stringify({ type: "auth", token: this.token }));
    };

    ws.onmessage = ({ data }) => {
      const event = JSON.parse(data);
      if (event.type === "auth_ok") {
        ws.send(JSON.stringify({
          type: "agent_run",
          agent: agentName,
          session: sessionId,
          message,
        }));
      }
      if (event.type === "text_delta") onDelta(event.delta);
      if (event.type === "turn_done") { onDone(event); ws.close(); }
    };

    return { close: () => ws.close() };
  }
}

export default new AgentBuilderService(
  process.env.AGENTBUILDER_URL,
  process.env.AGENTBUILDER_TOKEN
);
```

### 5.3 Databases

AgentBuilder can use databases as both input context and output targets:

```bash
# Connect PostgreSQL as a data source
agentbuilder integration add \
  --type postgres \
  --name "main-db" \
  --connection-string "postgresql://user:pass@localhost:5432/mydb"

# Run a query-driven agent flow
agentbuilder run \
  --message "Summarize customer feedback from the last 7 days" \
  --tool "sql:SELECT feedback, created_at FROM feedback WHERE created_at > NOW() - INTERVAL '7 days'"
```

**MCP Database Server:**

```bash
# Connect a PostgreSQL MCP server
agentbuilder mcp connect \
  --name "postgres-mcp" \
  --package "@modelcontextprotocol/server-postgres" \
  --env "DATABASE_URL=postgresql://..."

# Now agents can query the database via tool calls
agentbuilder run --message "What are the top 10 products by sales this month?"
```

### 5.4 CRM & Business Platforms

```bash
# Salesforce Integration
agentbuilder integration add \
  --type salesforce \
  --name "salesforce-crm" \
  --client-id "your-client-id" \
  --client-secret "your-client-secret" \
  --instance-url "https://yourcompany.salesforce.com"

# HubSpot Integration
agentbuilder integration add \
  --type hubspot \
  --name "hubspot" \
  --api-key "$HUBSPOT_API_KEY"

# Run CRM-aware agent
agentbuilder run \
  --agent "sales-assistant" \
  --message "Prepare a report on leads from Q2 that haven't been contacted"
```

```json5
// agentbuilder.json — CRM integration config
{
  integrations: {
    salesforce: {
      name: "salesforce-crm",
      clientId: "env:SALESFORCE_CLIENT_ID",
      clientSecret: "env:SALESFORCE_CLIENT_SECRET",
      instanceUrl: "https://yourcompany.salesforce.com",
      tools: ["query_contacts", "create_opportunity", "update_lead"],
    },
    hubspot: {
      name: "hubspot",
      apiKey: "env:HUBSPOT_API_KEY",
      tools: ["get_contacts", "create_deal", "send_email"],
    },
  },
}
```

### 5.5 CI/CD & DevOps

**GitHub Actions Integration:**

```yaml
# .github/workflows/ai-review.yml
name: AgentBuilder AI Review

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  ai-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }

      - name: Setup AgentBuilder
        run: |
          npm install -g @agentbuilder/cli
          agentbuilder config set gateway.url http://your-agentbuilder:3000
          agentbuilder config set gateway.token ${{ secrets.AGENTBUILDER_TOKEN }}

      - name: AI Code Review
        id: review
        run: |
          DIFF=$(git diff origin/main...HEAD | head -c 10000)
          REVIEW=$(echo "$DIFF" | agentbuilder run \
            --agent "code-reviewer" \
            --session "pr-${{ github.event.number }}" \
            --stdin \
            --output json | jq -r '.text')
          echo "review=$REVIEW" >> $GITHUB_OUTPUT

      - name: Post Review Comment
        uses: marocchino/sticky-pull-request-comment@v2
        with:
          message: |
            ## 🤖 AgentBuilder Code Review
            ${{ steps.review.outputs.review }}
```

**Jenkins Pipeline:**

```groovy
pipeline {
  agent any
  stages {
    stage('AI Analysis') {
      steps {
        script {
          def analysis = sh(
            script: """
              agentbuilder run \
                --agent "devops-analyzer" \
                --message "Analyze build output for issues: ${BUILD_LOG}" \
                --output json \
                | jq -r '.text'
            """,
            returnStdout: true
          ).trim()
          echo "AI Analysis: ${analysis}"
        }
      }
    }
  }
}
```

### 5.6 Cloud Platforms

**AWS Lambda Integration:**

```javascript
// lambda/handler.mjs
export const handler = async (event) => {
  const { message, sessionId, userId } = JSON.parse(event.body);

  const response = await fetch(
    `${process.env.AGENTBUILDER_URL}/api/v1/agent/run`,
    {
      method: "POST",
      headers: {
        "Authorization": `Bearer ${process.env.AGENTBUILDER_TOKEN}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({
        message,
        session: `lambda-${userId}-${sessionId}`,
        agent: "assistant",
      }),
    }
  );

  const result = await response.json();

  return {
    statusCode: 200,
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ text: result.text }),
  };
};
```

---

## 6. CLI Design Blueprint

### Full CLI Command Reference

```
agentbuilder <command> [options]

CORE COMMANDS
  run             Run an agent turn
  flow            Manage and execute flows
  agent           Manage agents
  integration     Manage integrations

CONNECTIVITY
  mcp             MCP server/client management
  webhook         Webhook management
  watch           File/folder watcher

OPERATIONS
  session         Session management
  config          Configuration management
  model           Model catalog management
  secret          Secret/credential management
  plugin          Plugin management

SYSTEM
  gateway         Gateway lifecycle
  logs            Log streaming
  metrics         System metrics
  health          Health diagnostics
  doctor          Full diagnostic check
  onboard         Interactive setup wizard
  update          Self-update
  version         Show version
```

### Detailed Command Signatures

```bash
# ─── RUN ───────────────────────────────────────────────────────────────────────
agentbuilder run
  --message "..."           # Message to send (or use --stdin)
  --stdin                   # Read message from stdin
  --agent <name>            # Agent name (default: "main")
  --session <id>            # Session ID for continuity
  --flow <name>             # Run a specific flow instead
  --model <provider/model>  # Override model for this run
  --thinking high|med|low   # Thinking budget
  --timeout <duration>      # e.g., "120s", "2m"
  --output json|text|stream # Output format (default: text)
  --quiet                   # Suppress progress indicators
  --local                   # Run locally, skip remote gateway
  --tool <tool:args>        # Pre-seed a tool call
  --context <json>          # Extra context object

# Examples:
agentbuilder run --message "Summarize the README" --agent docs-writer
git log --oneline -20 | agentbuilder run --stdin --agent changelog-writer
agentbuilder run --message "..." --output json | jq '.text'

# ─── FLOW ──────────────────────────────────────────────────────────────────────
agentbuilder flow list                          # List all flows
agentbuilder flow create --name "my-flow" --file flow.yaml
agentbuilder flow run <name> --input '{"key":"value"}'
agentbuilder flow run <name> --stdin           # Input from stdin
agentbuilder flow delete <name>
agentbuilder flow export <name> > flow.yaml
agentbuilder flow import flow.yaml
agentbuilder flow status <run-id>              # Check async flow status

# ─── AGENT ─────────────────────────────────────────────────────────────────────
agentbuilder agent list                        # List all agents
agentbuilder agent create \
  --name "code-reviewer" \
  --model "anthropic/claude-sonnet-4-5" \
  --workspace "./projects" \
  --skill "github-pr-reviewer"
agentbuilder agent update <name> --model "openai/gpt-4o"
agentbuilder agent delete <name>
agentbuilder agent clone <source> <new-name>

# ─── INTEGRATION ───────────────────────────────────────────────────────────────
agentbuilder integration list                   # List all integrations
agentbuilder integration add \
  --type n8n \
  --name "my-n8n" \
  --url "http://n8n:5678" \
  --api-key "n8n-api-key"
agentbuilder integration run <name> --input '{"message":"..."}'
agentbuilder integration test <name>            # Test the connection
agentbuilder integration remove <name>
agentbuilder integration logs <name>            # View integration logs

# ─── MCP ───────────────────────────────────────────────────────────────────────
agentbuilder mcp list                           # List MCP servers
agentbuilder mcp serve --port 3001              # Start as MCP server
agentbuilder mcp serve --stdio                  # Start as stdio MCP server
agentbuilder mcp connect \
  --name "github" \
  --package "@modelcontextprotocol/server-github" \
  --env "GITHUB_TOKEN=ghp_..."
agentbuilder mcp disconnect <name>
agentbuilder mcp tools <name>                  # List tools from a server
agentbuilder mcp call <server> <tool> --args '{"key":"value"}'
agentbuilder mcp register-in-claude            # Auto-configure Claude Code
agentbuilder mcp register-in-cursor            # Auto-configure Cursor
agentbuilder mcp register-in-vscode            # Auto-configure VS Code

# ─── WEBHOOK ───────────────────────────────────────────────────────────────────
agentbuilder webhook list
agentbuilder webhook register \
  --name "github-events" \
  --path "/webhook/github" \
  --secret "signing-secret" \
  --flow "github-review"
agentbuilder webhook remove <name>
agentbuilder webhook test <name> --payload '{"event":"push"}'
agentbuilder webhook logs <name>

# ─── SESSION ───────────────────────────────────────────────────────────────────
agentbuilder session list
agentbuilder session history <id>              # Show conversation history
agentbuilder session clear <id>               # Clear session
agentbuilder session export <id> > session.json
agentbuilder session import session.json

# ─── GATEWAY ───────────────────────────────────────────────────────────────────
agentbuilder gateway start
agentbuilder gateway stop
agentbuilder gateway restart
agentbuilder gateway status
agentbuilder gateway token                     # Generate API token
agentbuilder gateway token --revoke <token>   # Revoke a token
agentbuilder gateway --port 3000 --verbose    # Run in foreground

# ─── SECRET ────────────────────────────────────────────────────────────────────
agentbuilder secret set OPENAI_API_KEY "sk-..."
agentbuilder secret get OPENAI_API_KEY
agentbuilder secret list
agentbuilder secret delete OPENAI_API_KEY

# ─── PLUGIN ────────────────────────────────────────────────────────────────────
agentbuilder plugin list
agentbuilder plugin install <name>             # From registry
agentbuilder plugin install ./local-plugin     # From local path
agentbuilder plugin install github:user/repo  # From GitHub
agentbuilder plugin remove <name>
agentbuilder plugin update [name]

# ─── CONFIG ────────────────────────────────────────────────────────────────────
agentbuilder config get [key]
agentbuilder config set <key> <value>
agentbuilder config unset <key>
agentbuilder config list
agentbuilder config validate                   # Validate config file
agentbuilder config edit                       # Open in $EDITOR

# ─── SYSTEM ────────────────────────────────────────────────────────────────────
agentbuilder health                            # Quick health check
agentbuilder doctor                            # Full diagnostic report
agentbuilder logs --follow                    # Stream logs
agentbuilder logs --filter error              # Filter logs
agentbuilder metrics                          # Show system metrics
agentbuilder onboard                          # Interactive setup
agentbuilder update                           # Update AgentBuilder
```

---

## 7. Integration Node System (n8n-style)

AgentBuilder has a **Node/Plugin System** inspired by n8n's architecture. Every integration is a node.

### Node Directory Structure

```
agentbuilder-plugins/
+-- my-integration/
|   +-- package.json              # Node package metadata
|   +-- src/
|   |   +-- index.ts              # Node entry point
|   |   +-- credentials.ts        # Credential types
|   |   +-- triggers.ts           # Trigger node(s)
|   |   +-- actions.ts            # Action node(s)
|   +-- test/
|   |   +-- index.test.ts
|   +-- dist/                     # Compiled output
+-- README.md
```

### Node Types

| Node Type | Role | Example |
|-----------|------|---------|
| **Trigger** | Starts a flow when event occurs | Webhook, Schedule, File Watch |
| **Action** | Performs an operation | Send HTTP, Run Agent, Query DB |
| **Transform** | Modifies data passing through | Parse JSON, Map Fields, Filter |
| **Agent** | Wraps an AI agent | OpenClaw Agent, LangChain Agent |
| **Integration** | Bridges to external platform | n8n, Langflow, Slack, Salesforce |

### Building a Custom Integration Node

```typescript
// agentbuilder-plugins/my-platform/src/index.ts
import type {
  AgentBuilderNode,
  NodeContext,
  NodeResult,
  TriggerContext,
  TriggerResult,
} from "@agentbuilder/plugin-sdk";

// ─── ACTION NODE ──────────────────────────────────────────────────────────────
export const SendToMyPlatformNode: AgentBuilderNode = {
  meta: {
    name: "my-platform",
    displayName: "My Platform",
    description: "Send data to My Platform",
    version: "1.0.0",
    category: "communication",
    icon: "platform-icon.svg",
  },

  credentials: {
    name: "myPlatformCredentials",
    required: true,
    fields: [
      { name: "apiKey",   displayName: "API Key",   type: "secret" },
      { name: "baseUrl",  displayName: "Base URL",  type: "string" },
    ],
  },

  properties: [
    {
      name: "operation",
      displayName: "Operation",
      type: "select",
      options: [
        { label: "Send Message",  value: "sendMessage" },
        { label: "Create Record", value: "createRecord" },
        { label: "Query Data",    value: "queryData" },
      ],
      default: "sendMessage",
    },
    {
      name: "message",
      displayName: "Message",
      type: "string",
      multiline: true,
      default: "",
      showWhen: { operation: "sendMessage" },
    },
    {
      name: "query",
      displayName: "Query",
      type: "string",
      default: "",
      showWhen: { operation: "queryData" },
    },
  ],

  async execute(ctx: NodeContext): Promise<NodeResult> {
    const { apiKey, baseUrl } = ctx.credentials;
    const { operation, message, query } = ctx.properties;

    switch (operation) {
      case "sendMessage": {
        const res = await fetch(`${baseUrl}/messages`, {
          method: "POST",
          headers: { "X-API-Key": apiKey, "Content-Type": "application/json" },
          body: JSON.stringify({ text: message }),
        });
        const data = await res.json();
        return { success: true, data };
      }

      case "queryData": {
        const res = await fetch(`${baseUrl}/query?q=${encodeURIComponent(query)}`, {
          headers: { "X-API-Key": apiKey },
        });
        const data = await res.json();
        return { success: true, data: data.results };
      }

      default:
        throw new Error(`Unknown operation: ${operation}`);
    }
  },
};

// ─── TRIGGER NODE ─────────────────────────────────────────────────────────────
export const MyPlatformTriggerNode: AgentBuilderNode = {
  meta: {
    name: "my-platform-trigger",
    displayName: "My Platform Trigger",
    description: "Trigger flows when My Platform events occur",
    version: "1.0.0",
    type: "trigger",
  },

  properties: [
    {
      name: "events",
      displayName: "Events to Listen For",
      type: "multiselect",
      options: ["message.received", "record.created", "user.signed_up"],
      default: ["message.received"],
    },
  ],

  // Called when AgentBuilder needs to register the trigger
  async setup(ctx: TriggerContext): Promise<void> {
    const webhookUrl = ctx.getWebhookUrl("my-platform-events");
    // Register webhook with the platform
    await fetch(`${ctx.credentials.baseUrl}/webhooks`, {
      method: "POST",
      headers: { "X-API-Key": ctx.credentials.apiKey },
      body: JSON.stringify({
        url: webhookUrl,
        events: ctx.properties.events,
      }),
    });
  },

  // Called when the platform sends an event
  async onEvent(ctx: TriggerContext, payload: unknown): Promise<TriggerResult> {
    return {
      triggered: true,
      data: payload,
    };
  },

  async teardown(ctx: TriggerContext): Promise<void> {
    // Unregister webhook when flow is disabled
    await fetch(`${ctx.credentials.baseUrl}/webhooks/${ctx.webhookId}`, {
      method: "DELETE",
      headers: { "X-API-Key": ctx.credentials.apiKey },
    });
  },
};
```

---

## 8. MCP Gateway Implementation

The MCP Gateway is a central hub that routes between Claude Code / other LLMs and multiple MCP servers.

```
Claude Code ──MCP──> AgentBuilder MCP Gateway ──> [n8n MCP Server]
                              |                 ──> [GitHub MCP Server]
                              |                 ──> [Postgres MCP Server]
                              |                 ──> [Your App MCP Server]
                              |                 ──> [Custom Tool Server]
```

### Full MCP Gateway Server

```typescript
// src/mcp/gateway.ts
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { loadConfig } from "../config/config.js";

interface McpServer {
  name: string;
  command: string;
  args: string[];
  env: Record<string, string>;
  tools: McpTool[];
}

interface McpTool {
  name: string;
  description: string;
  inputSchema: object;
  server: string;
}

class McpGateway {
  private server: Server;
  private registeredServers = new Map<string, McpServer>();
  private toolRegistry = new Map<string, McpTool>();

  constructor() {
    this.server = new Server(
      { name: "agentbuilder-mcp-gateway", version: "1.0.0" },
      { capabilities: { tools: {}, resources: {}, prompts: {} } }
    );
    this.setupHandlers();
  }

  private setupHandlers() {
    // List all tools from all connected MCP servers
    this.server.setRequestHandler("tools/list", async () => {
      const tools = Array.from(this.toolRegistry.values()).map(tool => ({
        name: `${tool.server}__${tool.name}`,  // Namespace by server
        description: `[${tool.server}] ${tool.description}`,
        inputSchema: tool.inputSchema,
      }));

      // Also add AgentBuilder's own tools
      tools.push(
        {
          name: "agentbuilder__run_agent",
          description: "Run an AgentBuilder AI agent with a task",
          inputSchema: {
            type: "object",
            properties: {
              agent:   { type: "string", description: "Agent name" },
              message: { type: "string", description: "Task message" },
              session: { type: "string", description: "Session ID" },
            },
            required: ["message"],
          },
        },
        {
          name: "agentbuilder__run_flow",
          description: "Execute an AgentBuilder workflow",
          inputSchema: {
            type: "object",
            properties: {
              flow:  { type: "string" },
              input: { type: "object" },
            },
            required: ["flow"],
          },
        }
      );

      return { tools };
    });

    // Route tool calls to the correct server
    this.server.setRequestHandler("tools/call", async (req) => {
      const { name, arguments: args } = req.params;

      // AgentBuilder's own tools
      if (name.startsWith("agentbuilder__")) {
        return this.handleAgentBuilderTool(name.replace("agentbuilder__", ""), args);
      }

      // Route to the correct MCP server
      const [serverName, toolName] = name.split("__");
      const mcpServer = this.registeredServers.get(serverName);

      if (!mcpServer) {
        throw new Error(`Unknown MCP server: ${serverName}`);
      }

      return this.proxyToolCall(mcpServer, toolName, args);
    });
  }

  private async handleAgentBuilderTool(toolName: string, args: any) {
    const config = loadConfig();
    const baseUrl = config.gateway?.url || "http://localhost:3000";
    const token   = config.gateway?.token || process.env.AGENTBUILDER_TOKEN;

    const response = await fetch(`${baseUrl}/api/v1/${toolName === "run_agent" ? "agent/run" : "flows/run"}`, {
      method: "POST",
      headers: { "Authorization": `Bearer ${token}`, "Content-Type": "application/json" },
      body: JSON.stringify(args),
    });

    const result = await response.json();
    return {
      content: [{ type: "text", text: result.text || JSON.stringify(result) }],
    };
  }

  private async proxyToolCall(server: McpServer, toolName: string, args: any) {
    // Spawn the MCP server process and call the tool
    // (Simplified — real implementation uses persistent child processes)
    const { spawn } = await import("child_process");

    return new Promise((resolve, reject) => {
      const child = spawn(server.command, server.args, {
        env: { ...process.env, ...server.env },
        stdio: ["pipe", "pipe", "pipe"],
      });

      const request = {
        jsonrpc: "2.0",
        id: 1,
        method: "tools/call",
        params: { name: toolName, arguments: args },
      };

      child.stdin.write(JSON.stringify(request) + "\n");

      let output = "";
      child.stdout.on("data", (data) => {
        output += data.toString();
        try {
          const response = JSON.parse(output);
          resolve(response.result);
        } catch {
          // Still accumulating
        }
      });

      child.on("error", reject);
    });
  }

  async registerMcpServer(config: {
    name: string;
    command: string;
    args: string[];
    env?: Record<string, string>;
  }) {
    // Connect to the server and enumerate its tools
    const tools = await this.enumerateServerTools(config);
    const server: McpServer = { ...config, env: config.env || {}, tools };

    this.registeredServers.set(config.name, server);

    for (const tool of tools) {
      this.toolRegistry.set(`${config.name}__${tool.name}`, {
        ...tool,
        server: config.name,
      });
    }

    console.log(`[MCP Gateway] Registered server: ${config.name} (${tools.length} tools)`);
  }

  async start() {
    const transport = new StdioServerTransport();
    await this.server.connect(transport);
    console.log("[MCP Gateway] Started");
  }
}

// CLI entry point
const gateway = new McpGateway();
const config  = loadConfig();

// Register all configured MCP servers
for (const [name, serverConfig] of Object.entries(config.mcp?.servers || {})) {
  await gateway.registerMcpServer({ name, ...serverConfig });
}

await gateway.start();
```

---

## 9. Security & Auth Model

```
+-------------------------------------------------------------------+
|                    SECURITY ARCHITECTURE                           |
|                                                                    |
|  LAYER 1: Transport Security                                       |
|  +-- HTTPS/WSS for all production traffic                          |
|  +-- TLS certificates (Let's Encrypt / custom)                    |
|  +-- IP allowlisting (optional)                                    |
|                                                                    |
|  LAYER 2: Authentication                                           |
|  +-- Bearer Token (generated per workspace)                        |
|  +-- API Key (for integrations)                                    |
|  +-- OAuth2 (for user-facing apps)                                 |
|  +-- Webhook signatures (HMAC-SHA256)                              |
|                                                                    |
|  LAYER 3: Authorization                                            |
|  +-- Agent-level access control (which agents can call which tools)|
|  +-- Integration permissions (read/write/admin)                    |
|  +-- Session isolation (users can't access each other's sessions)  |
|                                                                    |
|  LAYER 4: Execution Sandbox                                        |
|  +-- Docker-based isolation for untrusted agents                   |
|  +-- Tool allowlist/denylist per agent                             |
|  +-- Network egress rules                                          |
|  +-- File system restrictions                                      |
+-------------------------------------------------------------------+
```

### Token Types

```bash
# Generate an admin token (full access)
agentbuilder gateway token --scope admin

# Generate a read-only token
agentbuilder gateway token --scope read

# Generate a scoped token for a specific agent
agentbuilder gateway token --scope "agent:code-reviewer"

# Generate a token that expires
agentbuilder gateway token --expires 24h

# List all active tokens
agentbuilder gateway token list

# Revoke a token
agentbuilder gateway token revoke <token-prefix>
```

### Webhook Security

```javascript
// Verify GitHub webhook signature
import crypto from "crypto";

function verifyWebhookSignature(payload, signature, secret) {
  const hmac = crypto.createHmac("sha256", secret);
  const digest = "sha256=" + hmac.update(payload).digest("hex");
  return crypto.timingSafeEqual(
    Buffer.from(digest),
    Buffer.from(signature)
  );
}
```

### Integration Permissions

```json5
// agentbuilder.json — fine-grained permissions
{
  integrations: {
    n8n: {
      permissions: ["flow.trigger", "flow.read"],  // Can't create/delete
    },
    github: {
      permissions: ["repo.read", "pr.write"],       // Can read repos and write PRs
    },
    database: {
      permissions: ["query.read"],                  // Read-only database access
    },
  },
}
```

---

## 10. Deployment Patterns

### Pattern 1: Local Developer Setup

```bash
# Quick start
npm install -g @agentbuilder/cli
agentbuilder onboard
agentbuilder gateway start
```

### Pattern 2: Docker Compose (Full Stack)

```yaml
# docker-compose.yml
version: "3.9"
services:
  agentbuilder:
    image: agentbuilder/gateway:latest
    ports:
      - "3000:3000"
    volumes:
      - ./agentbuilder.json:/app/agentbuilder.json
      - ./workspace:/app/workspace
      - agentbuilder-data:/app/data
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
      - AGENTBUILDER_TOKEN=${AGENTBUILDER_TOKEN}
    restart: unless-stopped

  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=${N8N_PASSWORD}
      - WEBHOOK_URL=http://n8n:5678
    volumes:
      - n8n-data:/home/node/.n8n
    depends_on:
      - agentbuilder

  langflow:
    image: langflowai/langflow:latest
    ports:
      - "7860:7860"
    volumes:
      - langflow-data:/app/langflow

volumes:
  agentbuilder-data:
  n8n-data:
  langflow-data:
```

### Pattern 3: Cloud Serverless

```yaml
# render.yaml (Render.com)
services:
  - type: web
    name: agentbuilder-gateway
    runtime: node
    buildCommand: npm install && npm run build
    startCommand: npm start
    envVars:
      - key: ANTHROPIC_API_KEY
        fromDatabase:
          name: secrets-store
          property: anthropic_key
      - key: AGENTBUILDER_TOKEN
        generateValue: true
    plan: standard
```

### Pattern 4: Kubernetes

```yaml
# k8s/agentbuilder-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: agentbuilder
spec:
  replicas: 3
  selector:
    matchLabels:
      app: agentbuilder
  template:
    spec:
      containers:
        - name: agentbuilder
          image: agentbuilder/gateway:latest
          ports:
            - containerPort: 3000
          env:
            - name: ANTHROPIC_API_KEY
              valueFrom:
                secretKeyRef:
                  name: agentbuilder-secrets
                  key: anthropic-api-key
          resources:
            requests: { memory: "256Mi", cpu: "250m" }
            limits:   { memory: "1Gi",   cpu: "1" }
---
apiVersion: v1
kind: Service
metadata:
  name: agentbuilder
spec:
  selector:
    app: agentbuilder
  ports:
    - port: 80
      targetPort: 3000
  type: LoadBalancer
```

---

## 11. Integration Quickstart Recipes

### Recipe 1: AgentBuilder + n8n Bidirectional Loop

```
n8n Schedule (every 6h) --> AgentBuilder Agent --> n8n Slack Node --> Slack
```

```bash
# Step 1: Register n8n as integration in AgentBuilder
agentbuilder integration add \
  --type n8n \
  --name "production-n8n" \
  --url "http://n8n:5678" \
  --api-key "$N8N_API_KEY"

# Step 2: Register AgentBuilder webhook in n8n (via n8n UI or API)
curl -X POST http://n8n:5678/api/v1/workflows \
  -H "X-N8N-API-KEY: $N8N_API_KEY" \
  -H "Content-Type: application/json" \
  -d @n8n-workflow.json

# Step 3: Configure AgentBuilder to push results to n8n
agentbuilder webhook register \
  --name "n8n-trigger" \
  --path "/webhook/n8n" \
  --flow "n8n-orchestrated-flow"
```

### Recipe 2: Claude Code ↔ AgentBuilder Tool Bridge

```bash
# Step 1: Start AgentBuilder MCP server
agentbuilder mcp serve --stdio &

# Step 2: Register with Claude Code
agentbuilder mcp register-in-claude

# Step 3: Now Claude Code can use AgentBuilder flows as tools
# In your Claude Code session, type:
# "Use the agentbuilder run_agent tool to analyze the database schema"
```

### Recipe 3: Slack → AgentBuilder → n8n → Slack

```
Slack message --> AgentBuilder webhook --> Agent processes
              --> n8n flow executes action --> Slack reply
```

```bash
# Configure Slack events webhook
agentbuilder webhook register \
  --name "slack-bot" \
  --path "/webhook/slack" \
  --secret "$SLACK_SIGNING_SECRET" \
  --flow "slack-assistant-flow"

# Flow configuration (agentbuilder.json)
cat >> agentbuilder.json << 'EOF'
{
  "flows": {
    "slack-assistant-flow": {
      "trigger": "webhook:slack-bot",
      "steps": [
        {
          "type": "agent",
          "agent": "assistant",
          "message": "{{ trigger.event.text }}"
        },
        {
          "type": "integration",
          "integration": "production-n8n",
          "flow": "slack-reply-flow",
          "input": {
            "channel": "{{ trigger.event.channel }}",
            "text": "{{ steps[0].text }}"
          }
        }
      ]
    }
  }
}
EOF
```

### Recipe 4: CI/CD Smart Analysis Pipeline

```bash
#!/bin/bash
# smart-ci.sh — AI-powered CI/CD analysis

set -e

# Run tests and capture output
TEST_OUTPUT=$(npm test 2>&1) || true
BUILD_OUTPUT=$(npm run build 2>&1) || true
COVERAGE=$(cat coverage/coverage-summary.json 2>/dev/null || echo "{}")

# Build AI analysis prompt
ANALYSIS=$(cat << EOF | agentbuilder run --stdin --agent "devops-analyzer" --output json
CI/CD Run Analysis Request

## Test Output
$TEST_OUTPUT

## Build Output
$BUILD_OUTPUT

## Coverage Data
$COVERAGE

## Questions
1. What failed and why?
2. What's the risk level? (low/medium/high/critical)
3. Recommended action?
EOF
)

RISK=$(echo $ANALYSIS | jq -r '.text' | grep -i "risk level" | head -1)
RECOMMENDATION=$(echo $ANALYSIS | jq -r '.text')

echo "Risk: $RISK"
echo "Analysis: $RECOMMENDATION"

# If high risk, alert Slack
if echo "$RISK" | grep -qi "high\|critical"; then
  agentbuilder integration run production-n8n \
    --flow "alert-team" \
    --input "{\"message\": \"$RECOMMENDATION\", \"channel\": \"#incidents\"}"
  exit 1
fi
```

### Recipe 5: Document Processing Pipeline

```bash
# Watch for new documents and process them
agentbuilder watch \
  --path "/incoming/contracts" \
  --pattern "*.pdf" \
  --flow "contract-analysis-flow"

# Flow: PDF → Extract text → AI analysis → Store in DB → Notify team
```

```json5
// flows/contract-analysis-flow.yaml
{
  name: "contract-analysis-flow",
  trigger: "file-watch:contracts",
  steps: [
    {
      name: "extract-text",
      type: "integration",
      integration: "document-extractor",
      input: { file: "{{ trigger.filePath }}" },
    },
    {
      name: "analyze-contract",
      type: "agent",
      agent: "legal-analyst",
      message: "Analyze this contract and extract key terms, obligations, and risks:\n\n{{ steps.extract-text.text }}",
    },
    {
      name: "store-result",
      type: "integration",
      integration: "main-db",
      operation: "insert",
      table: "contract_analyses",
      data: {
        filename: "{{ trigger.filename }}",
        analysis:  "{{ steps.analyze-contract.text }}",
        processed_at: "{{ now() }}",
      },
    },
    {
      name: "notify-team",
      type: "integration",
      integration: "slack",
      operation: "send-message",
      channel: "#legal-review",
      message: "New contract analyzed: {{ trigger.filename }}\n{{ steps.analyze-contract.text | truncate(500) }}",
    },
  ],
}
```

### Recipe 6: Multi-Agent Research Pipeline

```bash
# Chain multiple specialized agents
agentbuilder flow create --name "research-pipeline" --file - << 'EOF'
steps:
  - name: research
    type: agent
    agent: researcher
    message: "Research the latest developments in {{ input.topic }}"

  - name: fact-check
    type: agent
    agent: fact-checker
    message: "Fact-check these claims: {{ steps.research.text }}"

  - name: synthesize
    type: agent
    agent: writer
    message: "Write a concise report based on: {{ steps.research.text }}\n\nFact check: {{ steps.fact-check.text }}"

  - name: publish
    type: integration
    integration: notion
    operation: create-page
    title: "Research: {{ input.topic }}"
    content: "{{ steps.synthesize.text }}"
EOF

agentbuilder flow run research-pipeline --input '{"topic": "quantum computing advances 2025"}'
```

### Recipe 7: Real-time Customer Support

```javascript
// Express.js customer support integration
import express from "express";
import { AgentBuilder } from "@agentbuilder/sdk";

const app = express();
const ab = new AgentBuilder({ url: "http://localhost:3000", token: process.env.AGENTBUILDER_TOKEN });

app.post("/support", async (req, res) => {
  const { message, customerId, ticketId } = req.body;

  // Set SSE headers for streaming
  res.setHeader("Content-Type", "text/event-stream");

  // Create customer-specific session
  const sessionId = `support-${customerId}-${ticketId}`;

  // Fetch customer context from CRM
  const customerContext = await fetchCustomerContext(customerId);

  const stream = ab.agent("support-agent").stream({
    session: sessionId,
    message,
    context: { customer: customerContext },
  });

  for await (const event of stream) {
    if (event.type === "text_delta") {
      res.write(`data: ${JSON.stringify({ delta: event.delta })}\n\n`);
    }
    if (event.type === "turn_done") {
      // Log to CRM
      await logInteractionToCRM(customerId, ticketId, message, event.fullText);
      res.write(`data: [DONE]\n\n`);
      res.end();
    }
  }
});

app.listen(4000);
```

### Recipe 8: Langflow → AgentBuilder → Database Pipeline

```python
# Python integration script
import requests
import json

LANGFLOW_URL = "http://localhost:7860"
AGENTBUILDER_URL = "http://localhost:3000"
AGENTBUILDER_TOKEN = "your-token"

def run_pipeline(user_query: str, session_id: str):
    # Step 1: Run Langflow for initial processing / RAG
    langflow_response = requests.post(
        f"{LANGFLOW_URL}/api/v1/run/rag-flow-id",
        json={"input_value": user_query, "output_type": "chat"},
    )
    rag_context = langflow_response.json()["outputs"][0]["outputs"][0]["results"]["message"]["text"]

    # Step 2: Pass enriched context to AgentBuilder for deeper analysis
    ab_response = requests.post(
        f"{AGENTBUILDER_URL}/api/v1/agent/run",
        headers={"Authorization": f"Bearer {AGENTBUILDER_TOKEN}"},
        json={
            "agent": "analyst",
            "session": session_id,
            "message": f"User question: {user_query}\n\nRelevant context from knowledge base:\n{rag_context}\n\nProvide a comprehensive answer.",
        },
    )
    final_answer = ab_response.json()["text"]

    # Step 3: Store interaction
    store_interaction(session_id, user_query, rag_context, final_answer)

    return final_answer
```

### Recipe 9: OpenClaw ↔ AgentBuilder Federation

```bash
# Register each as an integration of the other

# In AgentBuilder: add OpenClaw integration
agentbuilder integration add \
  --type openclaw \
  --name "openclaw-gateway" \
  --url "http://openclaw-host:18789" \
  --token "$OPENCLAW_TOKEN"

# In OpenClaw: add AgentBuilder as an MCP server
agentbuilder mcp serve --port 3001 &
openclaw mcp add \
  --name "agentbuilder" \
  --url "http://agentbuilder-host:3001"

# Now agents from both platforms can call each other's tools
# OpenClaw agent -> calls AgentBuilder MCP -> runs AgentBuilder flow
# AgentBuilder agent -> calls OpenClaw integration -> triggers OpenClaw agent
```

### Recipe 10: Company Website Chatbot

```html
<!-- Minimal embed snippet for any website -->
<script>
  window.__AB_CONFIG = {
    url:     "https://your-agentbuilder.com",
    token:   "your-public-read-token",
    agent:   "website-assistant",
    theme:   "dark",
    position: "bottom-right",
  };
</script>
<script src="https://your-agentbuilder.com/embed/chat.js" async></script>
```

```bash
# Generate a public read-only embed token
agentbuilder gateway token \
  --scope "agent:website-assistant:read" \
  --expires 365d \
  --allowed-origins "https://yourcompany.com"
```

---

## 12. SDK Reference

### JavaScript / TypeScript SDK

```bash
npm install @agentbuilder/sdk
```

```typescript
import {
  AgentBuilder,
  createAgent,
  createFlow,
  type AgentRunResult,
  type StreamEvent,
} from "@agentbuilder/sdk";

// Initialize
const ab = new AgentBuilder({
  url:   "http://localhost:3000",
  token: process.env.AGENTBUILDER_TOKEN,
  // Optional: direct connection (no gateway needed)
  direct: false,
});

// Run an agent turn (blocking)
const result: AgentRunResult = await ab.agent("main").run({
  session: "my-session",
  message: "Analyze the codebase",
  thinking: "high",
  timeout: 120_000,
});

console.log(result.text);
console.log(result.usage);   // { input: 450, output: 210 }
console.log(result.session); // Session details

// Run with streaming
const stream = ab.agent("main").stream({
  session: "my-session",
  message: "Write a detailed report",
});

for await (const event of stream) {
  switch (event.type) {
    case "text_delta":
      process.stdout.write(event.delta);
      break;
    case "tool_call":
      console.log(`[tool] ${event.name}(${JSON.stringify(event.args)})`);
      break;
    case "turn_done":
      console.log("\n[done]", event.usage);
      break;
  }
}

// Run a flow
const flowResult = await ab.flow("research-pipeline").run({
  topic: "quantum computing",
});

// Manage sessions
const sessions = await ab.sessions.list();
await ab.sessions.clear("my-session");

// Integration management
const integrations = await ab.integrations.list();
await ab.integrations.run("my-n8n", { message: "trigger this" });

// MCP server mode
const mcpServer = ab.mcp.createServer({ port: 3001 });
await mcpServer.start();
```

### Python SDK

```bash
pip install agentbuilder-sdk
```

```python
from agentbuilder_sdk import AgentBuilder, StreamEvent
from typing import AsyncIterator

# Initialize
ab = AgentBuilder(
    url=os.environ.get("AGENTBUILDER_URL", "http://localhost:3000"),
    token=os.environ["AGENTBUILDER_TOKEN"],
)

# Run agent (blocking)
result = ab.agent("main").run(
    session="my-session",
    message="Analyze this data",
    thinking="high",
    timeout=120,
)
print(result.text)

# Streaming (async)
async def stream_agent():
    async for event in ab.agent("main").stream(
        session="my-session",
        message="Write a report",
    ):
        if event.type == "text_delta":
            print(event.delta, end="", flush=True)
        elif event.type == "turn_done":
            print(f"\n[tokens: {event.usage}]")

asyncio.run(stream_agent())

# Integration
result = ab.integrations.run("my-n8n", input={"message": "process this"})

# Flow execution
result = ab.flows.run("research-pipeline", input={"topic": "AI trends"})
```

### CLI One-Liners

```bash
# Quick agent invocation
agentbuilder run -m "Summarize README" | pbcopy

# Pipeline composition
git diff | agentbuilder run --stdin -a code-reviewer | gh pr comment -F -

# Batch processing
cat tasks.txt | while read task; do
  agentbuilder run -m "$task" -s "batch-session" >> results.txt
done

# JSON extraction
agentbuilder run -m "List 5 names" --output json | jq -r '.text'

# Parallel execution
parallel "agentbuilder run -m {} -o json" ::: "task1" "task2" "task3"

# Watch for result
agentbuilder run -m "Long analysis task" | tee analysis-result.txt
```

---

## 13. Observability & Governance

### Audit Logging

Every interaction with AgentBuilder is logged:

```json
{
  "timestamp": "2026-07-07T06:00:00Z",
  "event": "agent.turn.complete",
  "agent": "code-reviewer",
  "session": "pr-1234",
  "user": "ci-pipeline",
  "integration": "github-actions",
  "usage": { "input": 1200, "output": 450 },
  "cost": { "usd": 0.0045 },
  "duration_ms": 3420,
  "tools_called": ["read", "bash"],
  "model": "anthropic/claude-sonnet-4-5"
}
```

```bash
# Query audit logs
agentbuilder logs --filter "agent:code-reviewer" --since 24h
agentbuilder logs --filter "cost.usd:>0.01" --format json | jq
agentbuilder logs --export audit-2026-07.csv
```

### Metrics (Prometheus Format)

```bash
# Access metrics endpoint
curl http://localhost:3000/api/v1/metrics

# Key metrics exposed:
# agentbuilder_turns_total{agent, status}
# agentbuilder_turn_duration_seconds{agent, percentile}
# agentbuilder_tokens_used{agent, direction}
# agentbuilder_cost_usd{agent, provider}
# agentbuilder_active_sessions{agent}
# agentbuilder_integration_calls_total{integration, status}
# agentbuilder_webhook_events_total{name, status}
```

### Grafana Dashboard

```bash
# Import pre-built dashboard
agentbuilder metrics dashboard --export grafana > agentbuilder-dashboard.json
# Import JSON into Grafana UI
```

### Cost Tracking

```bash
# View cost summary
agentbuilder metrics cost --since 30d --group-by agent

# Set budget alerts
agentbuilder config set metrics.budgets.daily_usd 10.00
agentbuilder config set metrics.budgets.alert_webhook "https://hooks.slack.com/..."
```

---

## 14. Integration Roadmap

### Phase 1 — Core (Available Now)

- [x] REST API (full CRUD + agent runs)
- [x] WebSocket / SSE streaming
- [x] CLI with pipe support
- [x] Webhook receive + send
- [x] MCP server (expose agents to Claude Code)
- [x] MCP client (connect external servers)
- [x] n8n custom node
- [x] OpenClaw bridge
- [x] File/folder watcher
- [x] Basic audit logging

### Phase 2 — Platform Integrations (Next Quarter)

- [ ] Official Langflow integration node
- [ ] Official Flowise integration node
- [ ] Native Slack app (with slash commands)
- [ ] Native Discord bot
- [ ] GitHub App (PR review, issue triage)
- [ ] Salesforce managed package
- [ ] HubSpot integration
- [ ] Notion integration
- [ ] Google Workspace integration

### Phase 3 — Enterprise (6 Months)

- [ ] SAML / SSO authentication
- [ ] Role-based access control (RBAC)
- [ ] Multi-tenant workspace isolation
- [ ] Enterprise audit log export (SIEM integration)
- [ ] Custom LLM deployment support (on-prem)
- [ ] gRPC API surface
- [ ] GraphQL API
- [ ] Agent-to-Agent federation protocol
- [ ] Cost allocation and chargeback reporting

### Phase 4 — Ecosystem (12 Months)

- [ ] Integration marketplace (like n8n's node library)
- [ ] Visual flow builder (drag-and-drop, like n8n/Langflow)
- [ ] Agent templates gallery
- [ ] One-click deploy (Railway, Render, Fly.io, AWS)
- [ ] Edge deployment (Cloudflare Workers, Vercel Edge)
- [ ] AgentBuilder Connect (hosted integration hub)

---

## Quick Reference Card

```
INTEGRATION DECISION TREE:

Q: What triggers the agent?
 ├── A user message via UI     --> REST API or WebSocket
 ├── An external event         --> Webhook (inbound)
 ├── A schedule/timer          --> Cron trigger
 ├── A file being created      --> File watcher
 └── Another LLM (Claude/GPT)  --> MCP server

Q: How should the agent send its results?
 ├── Back to the caller         --> REST response / WS message
 ├── To a messaging app         --> Channel integration (Slack/Discord)
 ├── To another platform (n8n)  --> Webhook (outbound)
 ├── To a database              --> Integration node
 └── To another LLM             --> MCP tool result

Q: How to connect an external platform TO AgentBuilder?
 ├── Platform has REST API      --> HTTP Request node (generic)
 ├── Platform sends webhooks    --> Register inbound webhook
 ├── Platform is n8n            --> Use n8n AgentBuilder node
 ├── Platform is Claude Code    --> MCP server registration
 └── Platform is another LLM   --> Adapter integration node

Q: How to connect AgentBuilder TO an external platform?
 ├── Via REST API               --> HTTP integration node
 ├── Via webhook push           --> Outbound webhook config
 ├── Via CLI command            --> bash tool (in agent)
 ├── Via MCP                    --> MCP client connection
 └── Via SDK                    --> Embed @agentbuilder/sdk
```

---

*AgentBuilder — Universal AI Integration Hub*
*MIT Licensed | Self-hosted | Agent-native | Protocol-agnostic*
