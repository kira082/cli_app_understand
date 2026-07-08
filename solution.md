# AgentFlow × Claude Cowork & Claude Code Integration Solution

> Based on analysis of **"The Right Way to Use Claude Cowork With n8n"** (YouTube) and the n8n GitHub repository

## What The Video Demonstrates

The video shows a specific integration pattern:

```
Claude Cowork (brain/reasoning) ←→ MCP Connector ←→ n8n (execution/hands)
```

**The key idea**: Claude Cowork is great at reasoning and understanding tasks, but it can't natively send emails, query databases, trigger APIs, etc. By connecting n8n as an **MCP Connector** inside Cowork, users can say things like *"enrich this lead and send a follow-up email"* in natural language, and Cowork automatically discovers and triggers the right n8n workflow.

**What you want for AgentFlow**: The same pattern — users add AgentFlow as a **Connector** inside Claude Cowork, and all their AgentFlow agents become available as tools that Cowork can call.

---

## Architecture: What You're Building

```mermaid
graph TB
    subgraph Cowork["Claude Cowork (User's Interface)"]
        User["User types natural language task"]
        Connectors["Settings → Connectors"]
        MCPClient["Built-in MCP Client"]
    end

    subgraph Bridge["MCP Bridge (SSE Transport)"]
        SSE["SSE Endpoint"]
        Auth["Bearer Token Auth"]
        JSONRPC["JSON-RPC Messages"]
    end

    subgraph AgentFlow["AgentFlow Platform"]
        MCPServer["MCP Server<br/>(exposes agents as tools)"]
        Discovery["Agent Discovery<br/>(tools/list)"]
        Execution["Agent Execution<br/>(tools/call)"]
        Canvas["User's Canvas Agents"]
    end

    User -->|"run my lead agent"| MCPClient
    Connectors -->|"Add AgentFlow connector"| SSE
    MCPClient -->|"JSON-RPC over SSE"| SSE
    SSE -->|"Authorization: Bearer token"| Auth
    Auth --> JSONRPC
    JSONRPC --> MCPServer
    MCPServer --> Discovery
    MCPServer --> Execution
    Discovery --> Canvas
    Execution --> Canvas

    style Cowork fill:#6B5CE7,color:#fff
    style AgentFlow fill:#1A1A2E,color:#fff
    style Bridge fill:#16213E,color:#fff
```

### How It Works (Step by Step)

| Step | What Happens | Who Does It |
|---|---|---|
| 1 | User opens Claude Cowork → Settings → Connectors | User |
| 2 | User adds AgentFlow's MCP endpoint URL + Bearer token | User |
| 3 | Cowork sends `initialize` → AgentFlow responds with capabilities | MCP Protocol |
| 4 | Cowork sends `tools/list` → AgentFlow returns list of user's agents | MCP Protocol |
| 5 | User types "run my lead enrichment agent for Acme Corp" | User |
| 6 | Cowork determines which tool to call, sends `tools/call` | MCP Protocol |
| 7 | AgentFlow executes the agent workflow on its backend | AgentFlow |
| 8 | Results stream back to Cowork via SSE | MCP Protocol |
| 9 | Cowork presents the results to the user in natural language | Cowork |

---

## Implementation Plan

### Module 1: MCP Server (The Core — Cowork Integration)

This is the **most important module**. It makes AgentFlow appear as a Connector inside Claude Cowork.

#### 1.1 SSE Transport Layer

**File: `agentflow/mcp/transport.py`**

```python
"""
SSE (Server-Sent Events) transport for MCP.
This is HOW Claude Cowork communicates with AgentFlow.

The flow:
1. Cowork connects to GET /mcp/sse (persistent SSE connection)
2. AgentFlow sends an "endpoint" event telling Cowork WHERE to POST messages
3. Cowork sends JSON-RPC messages to that endpoint
4. AgentFlow responds via the SSE stream
"""

import asyncio
import uuid
import json
from typing import AsyncGenerator
from fastapi import APIRouter, Request, Depends, HTTPException
from fastapi.responses import JSONResponse
from sse_starlette.sse import EventSourceResponse

from agentflow.auth.bearer import verify_bearer_token
from agentflow.mcp.server import MCPServer

router = APIRouter(prefix="/mcp", tags=["MCP"])

# Store active SSE sessions
_sessions: dict[str, asyncio.Queue] = {}


@router.get("/sse")
async def mcp_sse_connect(
    request: Request,
    tenant_id: str = Depends(verify_bearer_token),
):
    """
    SSE endpoint — Claude Cowork connects here.
    
    This is what the user enters in Cowork → Settings → Connectors:
    URL: https://api.agentflow.io/mcp/sse
    Token: <their AgentFlow API key>
    """
    session_id = str(uuid.uuid4())
    _sessions[session_id] = asyncio.Queue()

    async def event_stream() -> AsyncGenerator:
        # Step 1: Tell Cowork where to send messages
        yield {
            "event": "endpoint",
            "data": f"/mcp/messages?session_id={session_id}",
        }

        # Step 2: Keep connection alive, forward responses
        try:
            while True:
                try:
                    message = await asyncio.wait_for(
                        _sessions[session_id].get(), timeout=30
                    )
                    yield {
                        "event": "message",
                        "data": json.dumps(message),
                    }
                except asyncio.TimeoutError:
                    # Send keepalive ping
                    yield {"event": "ping", "data": ""}
        finally:
            _sessions.pop(session_id, None)

    return EventSourceResponse(event_stream())


@router.post("/messages")
async def mcp_handle_message(
    request: Request,
    session_id: str,
    tenant_id: str = Depends(verify_bearer_token),
):
    """
    Message endpoint — Cowork sends JSON-RPC messages here.
    Each message is a request like tools/list or tools/call.
    """
    body = await request.json()
    
    # Process the MCP message
    server = MCPServer(tenant_id=tenant_id)
    response = await server.handle_message(body)

    # Send response back through the SSE stream
    if session_id in _sessions:
        await _sessions[session_id].put(response)

    return JSONResponse(response)
```

#### 1.2 MCP Server (Agent Discovery + Execution)

**File: `agentflow/mcp/server.py`**

```python
"""
MCP Server — The brain that translates between MCP protocol and AgentFlow agents.

When Cowork asks "what tools do you have?", this module returns
the user's agents as MCP tools.

When Cowork calls a tool, this module executes the corresponding agent.
"""

import json
from datetime import datetime
from agentflow.agents.registry import AgentRegistry
from agentflow.agents.runtime import AgentRuntime


class MCPServer:
    """
    Handles MCP JSON-RPC messages from Claude Cowork.
    
    Key methods map to MCP protocol:
    - initialize → handshake
    - tools/list → returns user's agents as callable tools
    - tools/call → executes an agent and returns results
    - resources/list → optional: expose agent logs, data
    """

    PROTOCOL_VERSION = "2025-03-26"

    def __init__(self, tenant_id: str):
        self.tenant_id = tenant_id
        self.registry = AgentRegistry(tenant_id)
        self.runtime = AgentRuntime(tenant_id)

    async def handle_message(self, message: dict) -> dict:
        """Route incoming JSON-RPC message to the right handler."""
        method = message.get("method", "")
        msg_id = message.get("id")
        params = message.get("params", {})

        handlers = {
            "initialize": self._initialize,
            "notifications/initialized": self._initialized_ack,
            "tools/list": self._list_tools,
            "tools/call": self._call_tool,
            "resources/list": self._list_resources,
            "resources/read": self._read_resource,
            "prompts/list": self._list_prompts,
            "prompts/get": self._get_prompt,
        }

        handler = handlers.get(method)
        if not handler:
            return self._error(msg_id, -32601, f"Unknown method: {method}")

        try:
            result = await handler(params)
            return {"jsonrpc": "2.0", "id": msg_id, "result": result}
        except Exception as e:
            return self._error(msg_id, -32000, str(e))

    async def _initialize(self, params: dict) -> dict:
        """
        MCP handshake. Tell Cowork what AgentFlow can do.
        This runs when user first adds the connector.
        """
        return {
            "protocolVersion": self.PROTOCOL_VERSION,
            "serverInfo": {
                "name": "AgentFlow",
                "version": "1.0.0",
            },
            "capabilities": {
                "tools": {"listChanged": True},
                "resources": {"subscribe": True, "listChanged": True},
                "prompts": {"listChanged": True},
            },
        }

    async def _initialized_ack(self, params: dict) -> dict:
        """Acknowledgment after successful initialization."""
        return {}

    async def _list_tools(self, params: dict) -> dict:
        """
        Return the user's agents as MCP tools.
        
        THIS IS THE KEY METHOD — it's what makes the user's agents
        appear as available actions inside Claude Cowork.
        
        Each agent on the canvas becomes a "tool" with:
        - name: the agent's slug (e.g., "lead_enrichment")
        - description: what the agent does
        - inputSchema: what inputs the agent expects
        """
        agents = await self.registry.get_mcp_enabled_agents()
        
        tools = []
        for agent in agents:
            tools.append({
                "name": agent.slug,
                "description": agent.description,
                "inputSchema": {
                    "type": "object",
                    "properties": agent.input_schema.get("properties", {}),
                    "required": agent.input_schema.get("required", []),
                },
            })

        return {"tools": tools}

    async def _call_tool(self, params: dict) -> dict:
        """
        Execute an agent when Cowork calls it.
        
        This is triggered when the user says something like:
        "Run my lead enrichment agent for company Acme Corp"
        
        Cowork determines the right tool and sends:
        {
            "name": "lead_enrichment",
            "arguments": {"company": "Acme Corp"}
        }
        """
        tool_name = params.get("name")
        arguments = params.get("arguments", {})

        # Execute the agent workflow
        result = await self.runtime.execute(
            agent_slug=tool_name,
            input_data=arguments,
            source="cowork_mcp",  # Track where execution came from
            metadata={
                "triggered_by": "claude_cowork",
                "timestamp": datetime.utcnow().isoformat(),
            },
        )

        # Return results in MCP format
        return {
            "content": [
                {
                    "type": "text",
                    "text": self._format_result(result),
                }
            ],
            "isError": result.get("status") == "error",
        }

    async def _list_resources(self, params: dict) -> dict:
        """Expose agent execution history as readable resources."""
        return {
            "resources": [
                {
                    "uri": "agentflow://executions/recent",
                    "name": "Recent Executions",
                    "description": "View recent agent execution results",
                    "mimeType": "application/json",
                },
                {
                    "uri": "agentflow://agents/catalog",
                    "name": "Agent Catalog",
                    "description": "Browse all available agents",
                    "mimeType": "application/json",
                },
            ]
        }

    async def _read_resource(self, params: dict) -> dict:
        """Read a specific resource."""
        uri = params.get("uri", "")
        
        if uri == "agentflow://executions/recent":
            executions = await self.runtime.get_recent_executions(limit=10)
            return {
                "contents": [{
                    "uri": uri,
                    "mimeType": "application/json",
                    "text": json.dumps(executions, indent=2),
                }]
            }
        
        return {"contents": []}

    async def _list_prompts(self, params: dict) -> dict:
        """Pre-built prompt templates for common tasks."""
        return {
            "prompts": [
                {
                    "name": "run_agent",
                    "description": "Run any AgentFlow agent with custom input",
                    "arguments": [
                        {
                            "name": "agent_name",
                            "description": "Name of the agent to run",
                            "required": True,
                        },
                        {
                            "name": "input",
                            "description": "Input data for the agent",
                            "required": True,
                        },
                    ],
                },
                {
                    "name": "list_agents",
                    "description": "List all available agents and their capabilities",
                },
            ]
        }

    async def _get_prompt(self, params: dict) -> dict:
        """Return a specific prompt template."""
        name = params.get("name")
        if name == "list_agents":
            agents = await self.registry.get_mcp_enabled_agents()
            agent_list = "\n".join(
                f"- **{a.name}**: {a.description}" for a in agents
            )
            return {
                "messages": [{
                    "role": "user",
                    "content": {
                        "type": "text",
                        "text": f"Here are the available AgentFlow agents:\n\n{agent_list}\n\nWhich one would you like to run?",
                    },
                }]
            }
        return {"messages": []}

    def _format_result(self, result: dict) -> str:
        """Format agent execution result for display in Cowork."""
        if isinstance(result.get("output"), str):
            return result["output"]
        return json.dumps(result, indent=2, default=str)

    def _error(self, msg_id, code, message):
        return {
            "jsonrpc": "2.0",
            "id": msg_id,
            "error": {"code": code, "message": message},
        }
```

#### 1.3 Bearer Token Authentication

**File: `agentflow/auth/bearer.py`**

```python
"""
Bearer token authentication for MCP connections.

When a user adds AgentFlow as a connector in Cowork,
they paste their AgentFlow API key. Every request from
Cowork includes this key in the Authorization header.
"""

from fastapi import Request, HTTPException
from agentflow.models.api_key import APIKey
from agentflow.db import get_db


async def verify_bearer_token(request: Request) -> str:
    """
    Extract and verify the Bearer token from the request.
    Returns the tenant_id associated with the API key.
    """
    auth_header = request.headers.get("Authorization", "")
    
    if not auth_header.startswith("Bearer "):
        raise HTTPException(
            status_code=401,
            detail="Missing or invalid Authorization header. Use: Bearer <your-api-key>",
        )
    
    token = auth_header[7:]  # Strip "Bearer "
    
    # Look up the API key in the database
    db = get_db()
    api_key = await db.api_keys.find_one({
        "key": token,
        "active": True,
        "scopes": {"$in": ["mcp:read", "mcp:execute", "mcp:*"]},
    })
    
    if not api_key:
        raise HTTPException(status_code=401, detail="Invalid API key")
    
    return api_key["tenant_id"]
```

#### 1.4 Agent Registry (Which agents are exposed via MCP)

**File: `agentflow/agents/registry.py`**

```python
"""
Agent Registry — Manages which agents are exposed to MCP/Cowork.

Users can toggle MCP access on/off for individual agents
from the AgentFlow dashboard, similar to how n8n lets you
enable/disable workflows for MCP access.
"""

from dataclasses import dataclass
from typing import Optional
from agentflow.db import get_db


@dataclass
class AgentDefinition:
    id: str
    slug: str
    name: str
    description: str
    input_schema: dict
    mcp_enabled: bool = False
    category: str = "general"
    version: str = "1.0"


class AgentRegistry:
    def __init__(self, tenant_id: str):
        self.tenant_id = tenant_id
        self.db = get_db()

    async def get_mcp_enabled_agents(self) -> list[AgentDefinition]:
        """
        Get all agents that the user has marked as MCP-accessible.
        
        In the AgentFlow UI, each agent has a toggle:
        [✓] Expose to Claude Cowork / MCP
        
        Only toggled agents appear as tools in Cowork.
        """
        cursor = self.db.agents.find({
            "tenant_id": self.tenant_id,
            "mcp_enabled": True,
            "status": "active",
        })
        
        agents = []
        async for doc in cursor:
            agents.append(AgentDefinition(
                id=str(doc["_id"]),
                slug=doc["slug"],
                name=doc["name"],
                description=doc["description"],
                input_schema=doc.get("input_schema", {"type": "object", "properties": {}}),
                mcp_enabled=True,
                category=doc.get("category", "general"),
            ))
        
        return agents

    async def toggle_mcp_access(self, agent_id: str, enabled: bool):
        """Toggle MCP access for an agent."""
        await self.db.agents.update_one(
            {"_id": agent_id, "tenant_id": self.tenant_id},
            {"$set": {"mcp_enabled": enabled}},
        )
```

#### 1.5 FastAPI App Registration

**File: `agentflow/main.py`** (relevant section)

```python
from fastapi import FastAPI
from agentflow.mcp.transport import router as mcp_router

app = FastAPI(
    title="AgentFlow API",
    version="1.0.0",
)

# Register MCP routes
app.include_router(mcp_router)

# Other routes...
# app.include_router(agents_router)
# app.include_router(webhooks_router)
```

---

### Module 2: Claude Code CLI Integration

This is for **developer-focused** users who want their AgentFlow agents to delegate coding tasks to Claude Code.

#### 2.1 How n8n Does It

n8n has **three approaches** (none are official/built-in):

| Approach | How It Works | Limitation |
|---|---|---|
| SSH Node | `claude -p "prompt" --session-id <id> --dangerously-skip-permissions` | Blocking, no streaming |
| Community Nodes | `@holtweb/n8n-nodes-claudecode` wraps the CLI | Community-maintained |
| MCP Bridge | Claude Code as MCP client → n8n as MCP server | Indirect |

#### 2.2 AgentFlow Solution: Claude Code Canvas Node

Since AgentFlow is a cloud SaaS, the CLI runs on **managed runner containers** — not the user's machine.

**Node on the Canvas:**

```
┌──────────────────────────────────────────┐
│  🤖 Claude Code                          │
│                                          │
│  Prompt: Review {{input.code}} for       │
│          security vulnerabilities        │
│                                          │
│  Mode:   ○ One-shot  ● Session  ○ Loop   │
│  Timeout: 300s                           │
│  Permissions: ☑Read ☑Write ☑Execute      │
│                                          │
│  ▸ Advanced: Session ID, MCP Servers     │
└──────────────────────────────────────────┘
```

**File: `agentflow/nodes/claude_code.py`**

```python
"""
Claude Code Canvas Node — Executes coding tasks via Claude Code CLI.

The node spawns a managed container with Claude Code pre-installed,
runs the task, and returns results back to the workflow.
"""

import asyncio
import uuid
from typing import Literal, Optional
from pydantic import BaseModel, Field


class ClaudeCodeConfig(BaseModel):
    prompt: str
    mode: Literal["one_shot", "session", "agentic_loop"] = "one_shot"
    working_dir: str = "/workspace"
    session_id: Optional[str] = None
    timeout_seconds: int = 300
    max_retries: int = 3  # For agentic_loop mode
    output_format: Literal["text", "json"] = "text"
    permissions: dict = Field(default_factory=lambda: {
        "read": True, "write": True, "execute": True, "network": False,
    })


class ClaudeCodeNode:
    """Execute coding tasks using Claude Code CLI in isolated containers."""

    async def execute(self, config: ClaudeCodeConfig, input_data: dict) -> dict:
        session_id = config.session_id or str(uuid.uuid4())
        
        # Build CLI command
        cmd = [
            "claude",
            "-p", config.prompt,
            "--session-id", session_id,
            "--dangerously-skip-permissions",
            "--no-interactive",
        ]
        if config.output_format == "json":
            cmd.extend(["--output-format", "json"])

        if config.mode == "agentic_loop":
            return await self._run_with_retry(cmd, config, session_id)
        
        return await self._run_once(cmd, config, session_id)

    async def _run_once(self, cmd, config, session_id) -> dict:
        """Single execution in a managed container."""
        from agentflow.infra.containers import ContainerManager
        
        container = await ContainerManager.create(
            image="agentflow/claude-code-runner:latest",
            working_dir=config.working_dir,
            timeout=config.timeout_seconds,
            env={"ANTHROPIC_API_KEY": await self._get_api_key()},
            network_enabled=config.permissions.get("network", False),
        )
        
        try:
            result = await container.exec(cmd, timeout=config.timeout_seconds)
            return {
                "status": "success" if result.exit_code == 0 else "error",
                "output": result.stdout,
                "stderr": result.stderr,
                "exit_code": result.exit_code,
                "session_id": session_id,
                "files_changed": await container.get_changed_files(),
            }
        except asyncio.TimeoutError:
            return {"status": "timeout", "session_id": session_id}
        finally:
            await container.destroy()

    async def _run_with_retry(self, cmd, config, session_id) -> dict:
        """
        Agentic loop — if the task fails, feed the error back
        to Claude Code and let it self-repair. Inspired by n8n
        community tool 'n8m' (Architect → Engineer → QA pattern).
        """
        for attempt in range(config.max_retries):
            result = await self._run_once(cmd, config, session_id)
            
            if result["exit_code"] == 0:
                result["attempts"] = attempt + 1
                return result
            
            # Self-repair: feed error back
            error_prompt = (
                f"Previous attempt failed:\n```\n{result['stderr']}\n```\n"
                f"Fix the issue and try again."
            )
            cmd[2] = error_prompt  # Replace prompt
        
        return {"status": "failed_after_retries", "attempts": config.max_retries}

    async def _get_api_key(self) -> str:
        from agentflow.auth.credentials import CredentialStore
        return await CredentialStore.get("anthropic_api_key")
```

#### 2.3 Runner Container

```dockerfile
# Dockerfile for Claude Code runner
FROM node:20-slim

RUN npm install -g @anthropic-ai/claude-code
RUN apt-get update && apt-get install -y git python3 python3-pip curl jq \
    && rm -rf /var/lib/apt/lists/*

RUN useradd -m -s /bin/bash runner
USER runner
WORKDIR /workspace

HEALTHCHECK --interval=30s --timeout=10s CMD claude --version || exit 1
ENTRYPOINT ["/bin/bash"]
```

---

### Module 3: AgentFlow as MCP Client (Connect TO External Tools)

The reverse direction — AgentFlow agents can call tools on external MCP servers (GitHub, Slack, Notion, etc.).

**File: `agentflow/mcp/client.py`**

```python
"""
MCP Client — Allows AgentFlow agents to call external MCP servers.

Example: An agent workflow has a "GitHub" node that uses MCP
to create issues, read repos, etc.
"""

import httpx
import json
from typing import Optional


class MCPClient:
    """Connect to any MCP-compatible server (SSE transport)."""

    def __init__(self, server_url: str, auth_token: Optional[str] = None):
        self.server_url = server_url
        self.auth_token = auth_token
        self._http = httpx.AsyncClient(timeout=60)
        self._message_url: Optional[str] = None

    async def connect(self):
        """Establish SSE connection and get message endpoint."""
        headers = {}
        if self.auth_token:
            headers["Authorization"] = f"Bearer {self.auth_token}"
        
        async with self._http.stream("GET", f"{self.server_url}/sse", headers=headers) as resp:
            async for line in resp.aiter_lines():
                if "endpoint" in line and "/messages" in line:
                    # Extract the message endpoint URL
                    data = line.split("data: ", 1)[-1].strip()
                    self._message_url = data
                    break

        # Initialize the connection
        await self._send_rpc("initialize", {
            "protocolVersion": "2025-03-26",
            "clientInfo": {"name": "agentflow", "version": "1.0.0"},
            "capabilities": {},
        })

    async def list_tools(self) -> list[dict]:
        """Discover what tools the server offers."""
        result = await self._send_rpc("tools/list", {})
        return result.get("tools", [])

    async def call_tool(self, name: str, arguments: dict) -> dict:
        """Execute a tool on the remote server."""
        result = await self._send_rpc("tools/call", {
            "name": name,
            "arguments": arguments,
        })
        return result

    async def _send_rpc(self, method: str, params: dict) -> dict:
        """Send a JSON-RPC request."""
        headers = {"Content-Type": "application/json"}
        if self.auth_token:
            headers["Authorization"] = f"Bearer {self.auth_token}"

        url = self._message_url or f"{self.server_url}/messages"
        
        response = await self._http.post(url, json={
            "jsonrpc": "2.0",
            "id": 1,
            "method": method,
            "params": params,
        }, headers=headers)
        
        data = response.json()
        if "error" in data:
            raise Exception(f"MCP Error: {data['error']}")
        return data.get("result", {})

    async def disconnect(self):
        await self._http.aclose()
```

---

## User Experience Flow

### For End Users: Connecting AgentFlow to Cowork

```
Step 1: In AgentFlow Dashboard
─────────────────────────────
Settings → Integrations → Claude Cowork

  MCP Server URL:  https://api.agentflow.io/mcp/sse
  API Key:         af_key_xxxxxxxxxxxx  [Copy]

  Enabled Agents:
  ☑ Lead Enrichment Agent
  ☑ Email Campaign Agent  
  ☐ Internal Dashboard Agent (disabled)
  ☑ Data Cleanup Agent

Step 2: In Claude Cowork
─────────────────────────
Settings → Connectors → Add Connector

  Name:    AgentFlow
  URL:     https://api.agentflow.io/mcp/sse
  Token:   af_key_xxxxxxxxxxxx

  [Connect] ✓ Connected! 4 agents available.

Step 3: Use It!
───────────────
User: "Hey Claude, enrich the lead data for Acme Corp
       and draft a follow-up email"

Claude Cowork: "I'll use your Lead Enrichment Agent on AgentFlow
                to get the data, then draft the email..."

  → Calls AgentFlow tool: lead_enrichment({company: "Acme Corp"})
  → Gets enriched data back
  → Drafts email using the data
  → Shows result to user
```

### For Developers: Connecting AgentFlow to Claude Code

```
Step 1: In terminal
───────────────────
claude mcp add agentflow \
  --url https://api.agentflow.io/mcp/sse \
  --header "Authorization: Bearer af_key_xxxx"

Step 2: In Claude Code
──────────────────────
> Run my data cleanup agent on the CSV file in /workspace/data.csv

Claude Code: Using AgentFlow's data_cleanup tool...
  → Result: Cleaned 1,247 rows, removed 23 duplicates
```

---

## Complete Architecture Diagram

```mermaid
graph TB
    subgraph Users["User Interfaces"]
        Dashboard["AgentFlow Dashboard<br/>(Build agents, toggle MCP)"]
        Cowork["Claude Cowork<br/>(Natural language → agents)"]
        CC["Claude Code CLI<br/>(Developer terminal)"]
        Cursor["Cursor / Other IDEs"]
    end

    subgraph AgentFlowPlatform["AgentFlow Platform (Cloud)"]
        API["FastAPI Backend"]
        
        subgraph MCP_Layer["MCP Layer"]
            MCPServer["MCP Server<br/>(agents → tools)"]
            MCPClient["MCP Client<br/>(external tools)"]
            SSE_Transport["SSE Transport<br/>+ Bearer Auth"]
        end
        
        subgraph Agent_Layer["Agent Layer"]
            Registry["Agent Registry"]
            Runtime["Agent Runtime"]
            Canvas_Engine["Canvas Engine"]
            CC_Node["Claude Code Node"]
        end
        
        subgraph Infra["Infrastructure"]
            Queue["Task Queue<br/>(Celery + Redis)"]
            DB["Database<br/>(MongoDB/Postgres)"]
            Containers["Container Pool<br/>(Claude Code runners)"]
            Secrets["Secrets Manager"]
        end
    end

    subgraph External["External MCP Servers"]
        GitHub["GitHub MCP"]
        Slack["Slack MCP"]
        Notion["Notion MCP"]
    end

    Dashboard --> API
    Cowork -->|"SSE + JSON-RPC"| SSE_Transport
    CC -->|"SSE + JSON-RPC"| SSE_Transport
    Cursor -->|"SSE + JSON-RPC"| SSE_Transport

    SSE_Transport --> MCPServer
    MCPServer --> Registry
    MCPServer --> Runtime
    Runtime --> Canvas_Engine
    Runtime --> CC_Node
    CC_Node --> Queue
    Queue --> Containers

    MCPClient --> GitHub & Slack & Notion
    Canvas_Engine --> MCPClient

    Runtime --> DB
    Registry --> DB
    Containers --> Secrets
```

---

## How This Differs From n8n

| Aspect | n8n's Approach | AgentFlow's Approach |
|---|---|---|
| **MCP Server** | Built-in but generic (exposes workflows) | Purpose-built for agents (richer tool schemas) |
| **Claude Code** | No official support — community nodes only | First-party canvas node with managed containers |
| **Cowork Setup** | User must configure JSON files manually | One-click setup from dashboard with copy-paste URL |
| **Auth** | API key generated in settings | OAuth2 + API key with scoped permissions |
| **Agent Discovery** | Flat list of workflows | Categorized agents with rich descriptions & schemas |
| **Multi-tenant** | Self-hosted, single-tenant focused | Cloud SaaS, multi-tenant from day one |
| **Streaming** | Limited (Execute Command is blocking) | Async via task queue + SSE |

---

## Implementation Roadmap

### Phase 1: MCP Server (Weeks 1-3) — ⚡ Start Here

This is the **highest value** work. Once done, your users can connect AgentFlow to Cowork immediately.

| Task | Effort | Priority |
|---|---|---|
| SSE transport endpoint (`/mcp/sse`) | 3 days | 🔴 Critical |
| JSON-RPC message handler | 2 days | 🔴 Critical |
| Bearer token authentication | 1 day | 🔴 Critical |
| `tools/list` — expose agents as tools | 2 days | 🔴 Critical |
| `tools/call` — execute agents from Cowork | 3 days | 🔴 Critical |
| `resources/list` + `resources/read` | 2 days | 🟡 High |
| Dashboard UI: MCP settings page | 2 days | 🟡 High |
| Dashboard UI: per-agent MCP toggle | 1 day | 🟡 High |

### Phase 2: Claude Code Node (Weeks 4-6)

| Task | Effort | Priority |
|---|---|---|
| Runner container (Dockerfile + build) | 2 days | 🔴 Critical |
| Claude Code canvas node (one-shot mode) | 3 days | 🔴 Critical |
| Session mode (persistent context) | 2 days | 🟡 High |
| Agentic loop (auto-repair) | 3 days | 🟡 High |
| Task queue integration (Celery) | 2 days | 🟡 High |
| Container security sandbox | 3 days | 🔴 Critical |

### Phase 3: MCP Client + Polish (Weeks 7-9)

| Task | Effort | Priority |
|---|---|---|
| MCP Client module (connect to external servers) | 1 week | 🟡 High |
| Pre-built connectors (GitHub, Slack, Notion) | 1 week | 🟢 Medium |
| Monitoring + health checks | 3 days | 🟢 Medium |
| Documentation + user guides | 3 days | 🟢 Medium |

---

## Open Questions

> [!IMPORTANT]
> **Q1: SSE Infrastructure** — For the MCP SSE endpoint, do you have a load balancer that supports long-lived SSE connections? Some cloud providers (like certain AWS ALB configs) have timeout limits that may drop SSE connections. You may need sticky sessions or a WebSocket fallback.

> [!IMPORTANT]
> **Q2: Agent Schema Design** — How do users currently define input/output schemas for their agents on the canvas? The MCP `tools/list` response needs a proper JSON Schema for each agent's inputs so Cowork knows what arguments to pass.

> [!WARNING]
> **Q3: API Key Management** — Should each user have one global API key for MCP, or should they be able to create scoped keys (e.g., "this key only gives Cowork access to these 3 agents")?

> [!IMPORTANT]
> **Q4: Pricing** — Executions triggered from Cowork still consume AgentFlow compute. How do you want to meter/bill these? Same as regular executions, or a separate pricing tier?

> [!CAUTION]
> **Q5: Anthropic Partnership** — For deeper Cowork integration (like appearing in Cowork's built-in connector marketplace rather than manual setup), you'd likely need a partnership with Anthropic. Is this something you want to pursue?

---

## Quick Start Checklist

To get the minimum viable Cowork integration running:

- [ ] Install `sse-starlette` package for FastAPI SSE support
- [ ] Implement `/mcp/sse` endpoint (SSE transport)
- [ ] Implement `/mcp/messages` endpoint (JSON-RPC handler)
- [ ] Implement `initialize` handler (MCP handshake)
- [ ] Implement `tools/list` handler (expose agents)
- [ ] Implement `tools/call` handler (execute agents)
- [ ] Add Bearer token auth middleware
- [ ] Add "MCP Enabled" toggle to agent settings
- [ ] Add "MCP Settings" page to dashboard (shows URL + API key)
- [ ] Test with Claude Desktop / Cowork
- [ ] Deploy to production
