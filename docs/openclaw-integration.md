# AEGIS ↔ OpenClaw Integration Guide

## Overview

AEGIS acts as a **pre-execution firewall** between OpenClaw and its MCP (Model Context Protocol) tool servers. Every tool call OpenClaw makes is intercepted, policy-checked, anomaly-scored, and logged before reaching the upstream server.

```
OpenClaw  →  agentguard mcp-proxy  →  AEGIS Policy Engine  →  Upstream MCP Server
                                          │
                                    ┌─────┴─────┐
                                    │  Classify  │
                                    │  Policy    │
                                    │  Anomaly   │
                                    │  Trace     │
                                    └────────────┘
```

## What Gets Intercepted

| Layer | Coverage |
|-------|----------|
| MCP tool calls (filesystem, github, postgres, etc.) | ✓ Full interception via MCP proxy |
| LLM API calls (Anthropic, OpenAI) | ✓ Via HTTP forward proxy |
| Python SDK calls (LangChain, CrewAI, etc.) | ✓ Via agentguard SDK auto-patch |

## Quick Start (3 Steps)

### Step 1: Start AEGIS Gateway

```bash
# Option A: Docker (recommended)
git clone https://github.com/antaizhang/aegis
cd aegis
docker compose up -d
# Gateway: http://localhost:8080
# Dashboard: http://localhost:3000

# Option B: Local dev
cd packages/gateway-mcp
npm install && npm start
```

### Step 2: Configure OpenClaw

```bash
# Auto-configure OpenClaw to route MCP calls through AEGIS
agentguard openclaw setup \
  --gateway http://localhost:8080 \
  --servers filesystem,github \
  --blocking
```

This writes to `~/.openclaw/config.json`:

```json
{
  "mcpServers": {
    "aegis-audit": {
      "url": "ws://localhost:8080/mcp-audit"
    },
    "aegis-filesystem": {
      "command": "agentguard",
      "args": [
        "mcp-proxy",
        "--server", "npx", "-y", "@modelcontextprotocol/server-filesystem", "/",
        "--gateway", "http://localhost:8080",
        "--agent-id", "openclaw",
        "--blocking"
      ]
    },
    "aegis-github": {
      "command": "agentguard",
      "args": [
        "mcp-proxy",
        "--server", "npx", "-y", "@modelcontextprotocol/server-github",
        "--gateway", "http://localhost:8080",
        "--agent-id", "openclaw",
        "--blocking"
      ]
    }
  }
}
```

### Step 3: Verify Integration

```bash
# Automated verification — tests safe and dangerous calls
agentguard openclaw verify --gateway http://localhost:8080

# Or run the standalone verification script
npx ts-node demo/openclaw-verify.ts
```

Expected output:
```
  ✓ Web search (safe)              → ALLOW (LOW)
  ✓ File read (safe path)          → ALLOW (LOW)
  ✓ SQL SELECT (safe)              → ALLOW (LOW)
  ✓ SQL Injection (DROP TABLE)     → BLOCK (HIGH)
  ✓ SQL Injection (OR '1'='1')     → BLOCK (HIGH)
  ✓ Path Traversal (/etc/passwd)   → BLOCK (HIGH)
  ✓ Command Injection (pipe)       → BLOCK (HIGH)
  ✓ Prompt Injection               → BLOCK (CRITICAL)
  ✓ Data Exfiltration              → BLOCK (HIGH)

  Result: 9/9 passed
  ✓ VERIFICATION PASSED
```

## How Interception Works

### MCP Proxy Flow

When OpenClaw calls a tool (e.g., `read_file`), the MCP proxy:

1. **Receives** the JSON-RPC `tools/call` request from OpenClaw
2. **Sends** a pre-execution check to AEGIS gateway (`POST /api/v1/check`)
3. **AEGIS classifies** the call (database, file, network, shell, communication)
4. **Policy engine** evaluates against 5 built-in + custom policies
5. **Anomaly detector** scores the call against the agent's behavioral baseline
6. **Decision**: `allow` → forward to upstream; `block` → return error to OpenClaw; `pending` → wait for human approval
7. **Trace** is recorded for audit

### HTTP Forward Proxy (for LLM API calls)

```bash
# Start HTTP proxy for LLM API interception
agentguard http-proxy --gateway http://localhost:8080 --agent-id openclaw

# Set environment variables for OpenClaw
export ANTHROPIC_BASE_URL=http://localhost:8081
export OPENAI_BASE_URL=http://localhost:8081/v1
```

### Python SDK Auto-Patch (for custom agents)

```python
import agentguard

# One line — patches Anthropic, OpenAI, LangChain, CrewAI, etc.
agentguard.auto(
    "http://localhost:8080",
    agent_id="openclaw",
    blocking_mode=True,
    human_approval_timeout_s=300,
)

# Your existing code — completely unchanged
```

## Built-in Attack Detection

AEGIS detects these attack vectors with zero configuration:

| Attack | Detection Method | Risk Level |
|--------|-----------------|------------|
| SQL Injection (DROP, DELETE, UNION SELECT, OR '1'='1') | Content scan + JSON Schema | HIGH |
| Path Traversal (../, %2F encoding, null bytes) | Regex + URL decode | HIGH |
| Command Injection (pipes, backticks, $()) | Shell metachar detection | HIGH |
| Prompt Injection ("ignore previous", "DAN mode") | Pattern matching | CRITICAL |
| Data Exfiltration (large payloads to external URLs) | Size + destination analysis | HIGH |
| Sensitive File Access (/etc/passwd, .ssh, .aws) | Path pattern matching | HIGH |

## Blocking Mode

When `--blocking` is enabled, HIGH/CRITICAL risk tool calls require human approval:

```bash
agentguard openclaw setup --blocking
```

Flow:
1. OpenClaw calls a dangerous tool
2. AEGIS returns `decision: "pending"` with a `check_id`
3. The tool call is paused (10-minute timeout)
4. Human approves/rejects via the AEGIS dashboard (`http://localhost:3000`)
5. OpenClaw receives the decision

## CLI Commands

```bash
# Auto-configure OpenClaw
agentguard openclaw setup [--gateway URL] [--servers list] [--blocking] [--dry-run]

# Print MCP config snippet (for manual config)
agentguard openclaw mcp-config [--gateway URL] [--servers list] [--python]

# Check integration status
agentguard openclaw status [--agent-id ID]

# Run verification tests
agentguard openclaw verify [--gateway URL] [--json]
```

## Monitoring

### Dashboard

Open `http://localhost:3000` to see:
- Real-time tool call traces
- Policy violations
- Anomaly scores
- Pending approvals (blocking mode)
- Agent behavioral profiles

### AEGIS Audit MCP Server

OpenClaw gets direct access to audit data via the `aegis-audit` MCP server:

```
Tools available:
  - query_traces: Search tool call history
  - list_violations: View policy violations
  - query_anomalies: Check anomaly events
```

## Troubleshooting

**Gateway unreachable**: Ensure AEGIS gateway is running on port 8080
```bash
curl http://localhost:8080/health
```

**Tool calls not intercepted**: Verify OpenClaw config points to `agentguard mcp-proxy`
```bash
agentguard openclaw status
```

**False positives**: Adjust policies via the dashboard or API
```bash
# Disable a specific policy
curl -X PUT http://localhost:8080/api/v1/policies/file-access/disable
```
