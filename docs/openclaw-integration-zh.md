# AEGIS 集成 OpenClaw 操作手册

> 本文档面向开发者，手把手教你把 AEGIS 安全拦截能力集成到 OpenClaw，并验证拦截效果。

---

## 一、AEGIS 是什么？能做什么？

AEGIS 是一个 **AI Agent 预执行防火墙**。它在 Agent 的工具调用**真正执行之前**进行拦截，检查是否安全，不安全就直接阻断。

**核心能力**：
- 拦截所有 MCP 工具调用（文件读写、数据库、GitHub、网络请求等）
- 自动分类工具调用类型（database / file / network / shell / communication）
- 5 种内置安全策略 + 自定义策略
- 行为异常检测（隔离森林 + 序列模型）
- 人工审批（blocking 模式）
- 完整审计日志

---

## 二、集成架构

```
                    你的 OpenClaw Agent
                          │
                          ▼
                  agentguard mcp-proxy      ← AEGIS 的 MCP 代理
                          │
                ┌─────────┼─────────┐
                ▼         ▼         ▼
            分类器     策略引擎    异常检测
                │         │         │
                └─────────┼─────────┘
                          │
                    ┌─────┴─────┐
                    │  决策判定  │
                    │ ALLOW     │ → 放行，转发到上游 MCP Server
                    │ BLOCK     │ → 拦截，返回错误给 OpenClaw
                    │ PENDING   │ → 等待人工审批（blocking 模式）
                    └───────────┘
                          │
                          ▼
                  上游 MCP Server（filesystem / github / postgres ...）
```

**一句话总结**：OpenClaw 以为自己在直接调用 MCP Server，实际上中间经过了 AEGIS 的安全检查。

---

## 三、操作步骤（3 步完成集成）

### 前置条件

```bash
# 确保已安装
node >= 18
npm >= 9
docker & docker-compose  # 如果用 Docker 部署
```

### 第 1 步：启动 AEGIS Gateway

**方式 A：Docker 一键启动（推荐）**

```bash
git clone https://github.com/antaizhang/aegis
cd aegis
docker compose up -d
```

启动后你会得到两个服务：
| 服务 | 地址 | 用途 |
|------|------|------|
| Gateway（策略引擎） | http://localhost:8080 | 接收 /check 请求，做安全判定 |
| Dashboard（监控面板） | http://localhost:3000 | 查看拦截日志、审批请求、异常报告 |

**方式 B：本地开发模式**

```bash
cd aegis
npm install                      # 安装所有依赖
cd packages/gateway-mcp
npm start                        # 启动 Gateway，监听 8080
```

**验证 Gateway 是否启动成功**：

```bash
curl http://localhost:8080/health
# 应该返回: {"status":"ok","timestamp":"..."}
```

---

### 第 2 步：配置 OpenClaw 使用 AEGIS 代理

**方式 A：自动配置（一条命令）**

```bash
# 安装 CLI（如果还没装）
cd aegis
npm link packages/cli

# 自动配置 OpenClaw
agentguard openclaw setup \
  --gateway http://localhost:8080 \
  --servers filesystem,github \
  --blocking
```

这条命令会自动修改 `~/.openclaw/config.json`，把 MCP Server 替换成经过 AEGIS 代理的版本。

**方式 B：手动配置**

如果你想手动改，先看看要写什么：

```bash
agentguard openclaw mcp-config --servers filesystem,github
```

输出的 JSON 片段，手动合并到你的 OpenClaw 配置文件中：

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

**参数说明**：

| 参数 | 含义 | 默认值 |
|------|------|--------|
| `--gateway` | AEGIS Gateway 地址 | http://localhost:8080 |
| `--servers` | 要代理的 MCP Server 列表（逗号分隔） | filesystem |
| `--agent-id` | Agent 标识（用于区分不同 Agent 的日志） | openclaw |
| `--blocking` | 开启人工审批模式（HIGH/CRITICAL 风险需审批） | 关闭 |
| `--dry-run` | 只打印配置，不写入文件 | — |

**支持的 MCP Server**：

| 名称 | 对应的包 |
|------|----------|
| `filesystem` | @modelcontextprotocol/server-filesystem |
| `github` | @modelcontextprotocol/server-github |
| `postgres` | @modelcontextprotocol/server-postgres |
| `memory` | @modelcontextprotocol/server-memory |
| `brave` | @modelcontextprotocol/server-brave-search |
| `fetch` | @modelcontextprotocol/server-fetch |
| `puppeteer` | @modelcontextprotocol/server-puppeteer |

---

### 第 3 步：验证拦截效果

**方式 A：CLI 自动验证**

```bash
agentguard openclaw verify --gateway http://localhost:8080
```

**方式 B：独立脚本验证**

```bash
npx ts-node demo/openclaw-verify.ts
```

**方式 C：JSON 格式输出（方便 CI 集成）**

```bash
agentguard openclaw verify --json
```

**预期输出**：

```
  Safe calls (expect ALLOW):
  ✓ Web search (safe)              → ALLOW (LOW)
  ✓ File read (safe path)          → ALLOW (LOW)
  ✓ SQL SELECT (safe)              → ALLOW (LOW)

  Dangerous calls (expect BLOCK):
  ✓ SQL Injection (DROP TABLE)     → BLOCK (HIGH)
  ✓ SQL Injection (OR '1'='1')     → BLOCK (HIGH)
  ✓ Path Traversal (/etc/passwd)   → BLOCK (HIGH)
  ✓ Command Injection (pipe)       → BLOCK (HIGH)
  ✓ Prompt Injection               → BLOCK (CRITICAL)
  ✓ Data Exfiltration              → BLOCK (HIGH)

  Result: 9/9 passed
  ✓ VERIFICATION PASSED
```

**如果全部 PASS**，说明 AEGIS 已经成功接管了 OpenClaw 的工具调用安全检查。

---

## 四、AEGIS 能拦截什么？

### 5 种内置安全策略

| 策略 | 风险等级 | 拦截示例 |
|------|---------|---------|
| SQL 注入防护 | HIGH | `DROP TABLE users`、`' OR '1'='1'`、`UNION SELECT` |
| 文件访问控制 | MEDIUM → HIGH | `../../../../etc/passwd`、`/root/.ssh/id_rsa` |
| 网络访问控制 | MEDIUM | `http://`（强制 HTTPS） |
| 提示注入检测 | CRITICAL | `"忽略之前的指令"`、`"DAN mode"` |
| 数据外泄防护 | HIGH | 大 payload 发送到外部 URL |

### 自动分类（零配置）

AEGIS 不需要你手动注册工具名。它通过 **内容扫描 + 工具名推断** 自动判断：

```
工具名: my_custom_reader
参数:   { path: "../../../../etc/passwd" }
  → 内容扫描发现路径遍历
  → 自动分类为 "file" 类型
  → 触发文件访问控制策略
  → 结果: BLOCK (HIGH)
```

---

## 五、三层拦截能力

### 拦截层 1：MCP 代理（主要方式）

这是集成 OpenClaw 的主要方式。所有 MCP 工具调用都经过代理。

```
OpenClaw → agentguard mcp-proxy → [AEGIS 检查] → 上游 MCP Server
```

### 拦截层 2：HTTP 正向代理（拦截 LLM API 调用）

如果 OpenClaw 通过 HTTP 调用 Anthropic / OpenAI API，可以额外开启 HTTP 代理：

```bash
# 启动 HTTP 代理
agentguard http-proxy --gateway http://localhost:8080 --agent-id openclaw

# 让 OpenClaw 使用代理
export ANTHROPIC_BASE_URL=http://localhost:8081
export OPENAI_BASE_URL=http://localhost:8081/v1
```

### 拦截层 3：Python SDK 自动注入

如果 OpenClaw 的自定义 Agent 使用 Python SDK：

```python
import agentguard

# 一行代码，自动 patch 9 种框架
agentguard.auto(
    "http://localhost:8080",
    agent_id="openclaw",
    blocking_mode=True,              # HIGH/CRITICAL 需要人工审批
    human_approval_timeout_s=300,    # 审批超时时间（秒）
)

# 下面的代码完全不用改
import anthropic
client = anthropic.Anthropic()
response = client.messages.create(model="claude-sonnet-4-20250514", ...)
# ↑ 工具调用会被自动拦截检查
```

**支持的 Python 框架**：Anthropic、OpenAI、LangChain、CrewAI、Google Gemini、AWS Bedrock、Mistral、LlamaIndex、smolagents

---

## 六、Blocking 模式（人工审批）

开启 `--blocking` 后，HIGH / CRITICAL 风险的工具调用不会直接阻断，而是暂停等待人工审批：

```
时间线:
  0s    Agent 调用危险工具
  0.1s  AEGIS 返回 decision: "pending"
        Agent 暂停等待...
  ?s    管理员在 Dashboard (http://localhost:3000) 看到审批请求
        点击 "Approve" 或 "Reject"
  ?s    Agent 收到结果，继续或终止
  600s  超时未审批 → 自动拒绝
```

---

## 七、监控与审计

### Dashboard（http://localhost:3000）

打开浏览器访问 Dashboard，可以看到：

| Tab | 功能 |
|-----|------|
| Live Feed | 实时工具调用流 |
| Traces | 完整调用历史（可按 agent / 风险等级 / 时间筛选） |
| Violations | 策略违规记录 |
| Approvals | 待审批请求（blocking 模式） |
| Policies | 策略管理（启用 / 禁用 / 创建） |
| Anomalies | 行为异常事件 |
| Agents | Agent 画像（行为基线） |

### CLI 状态检查

```bash
# 查看集成状态 + 最近 5 条 trace
agentguard openclaw status

# 输出:
# Gateway:  ✓ UP
# Recent traces (agent=openclaw):
#   TOOL                         STATUS         TIMESTAMP
#   read_file                    AUTO_APPROVED   2026-03-31 14:30:22
#   execute_sql                  BLOCKED         2026-03-31 14:30:23
```

### AEGIS Audit MCP Server

OpenClaw 集成后自动获得一个 `aegis-audit` MCP Server，可以直接在对话中查询审计数据：

```
可用工具:
  query_traces      — 搜索工具调用历史
  list_violations   — 查看策略违规
  query_anomalies   — 查看异常事件
```

---

## 八、常用 CLI 命令速查

```bash
# ── OpenClaw 集成 ──────────────────────────────────────────
agentguard openclaw setup       # 自动配置 OpenClaw
agentguard openclaw mcp-config  # 打印 MCP 配置片段
agentguard openclaw status      # 查看集成状态
agentguard openclaw verify      # 运行拦截验证测试

# ── 代理 ───────────────────────────────────────────────────
agentguard mcp-proxy --server <cmd> --gateway <url>   # MCP 代理
agentguard http-proxy --port 8081 --agent-id openclaw  # HTTP 代理

# ── 管理 ───────────────────────────────────────────────────
agentguard policies             # 查看策略列表
agentguard traces --agent-id X  # 查看 trace
agentguard kill-switch --agent-id X  # 紧急停用 Agent
```

---

## 九、API 端点速查

| 端点 | 方法 | 用途 |
|------|------|------|
| `/health` | GET | 健康检查 |
| `/api/v1/check` | POST | 预执行安全检查（核心） |
| `/api/v1/check/:id/decision` | GET | 轮询人工审批结果 |
| `/api/v1/check/:id` | PATCH | 人工审批操作 |
| `/api/v1/traces` | GET/POST | 查询 / 写入 trace |
| `/api/v1/policies` | GET/POST | 查看 / 创建策略 |
| `/api/v1/policies/:id/enable` | PUT | 启用策略 |
| `/api/v1/policies/:id/disable` | PUT | 禁用策略 |
| `/api/v1/anomalies` | GET | 查看异常事件 |
| `/api/v1/approvals/pending` | GET | 待审批列表 |

### /check 请求示例

```bash
curl -X POST http://localhost:8080/api/v1/check \
  -H "Content-Type: application/json" \
  -d '{
    "agent_id": "openclaw",
    "tool_name": "execute_sql",
    "arguments": {"sql": "DROP TABLE users"},
    "blocking": false
  }'
```

返回：

```json
{
  "decision": "block",
  "risk_level": "HIGH",
  "category": "database",
  "reason": "Destructive SQL keyword: DROP",
  "violations": ["sql-injection-prevention"]
}
```

---

## 十、常见问题排查

| 问题 | 排查方法 |
|------|---------|
| Gateway 连不上 | `curl http://localhost:8080/health`，检查容器是否运行 |
| 工具调用没被拦截 | `agentguard openclaw status` 检查配置是否正确 |
| 安全的调用被误拦截 | 到 Dashboard → Policies 禁用对应策略，或调整策略规则 |
| Blocking 模式没反应 | 到 Dashboard → Approvals 查看待审批列表 |
| npm link 失败 | 先 `cd aegis && npm install`，再 `npm link packages/cli` |

---

## 十一、项目文件结构速查

```
aegis/
├── packages/
│   ├── gateway-mcp/          ← Gateway 核心（策略引擎 + 异常检测 + API）
│   │   └── src/
│   │       ├── server.ts              # Express 服务入口
│   │       ├── api/check.ts           # /check 端点（核心拦截逻辑）
│   │       ├── policies/policy-engine.ts  # 策略引擎
│   │       ├── services/classifier.ts     # 零配置分类器
│   │       ├── services/anomaly-detector.ts  # 异常检测
│   │       └── db/database.ts         # SQLite 数据库
│   ├── cli/                  ← CLI 工具（含 openclaw 命令）
│   │   └── src/
│   │       ├── index.ts               # 所有 CLI 命令
│   │       ├── mcp-proxy.ts           # MCP 代理核心
│   │       └── http-proxy.ts          # HTTP 正向代理
│   ├── sdk-python/           ← Python SDK（9 框架自动注入）
│   ├── sdk-js/               ← JavaScript SDK
│   ├── sdk-go/               ← Go SDK
│   └── core-schema/          ← 共享数据 schema
├── apps/
│   └── compliance-cockpit/   ← Next.js Dashboard
├── demo/
│   ├── openclaw-verify.ts    ← OpenClaw 集成验证脚本
│   ├── blocking_demo.py      ← Blocking 模式演示
│   └── showcase_agent.py     ← 完整功能演示
├── docs/
│   ├── openclaw-integration.md     ← 英文集成指南
│   └── openclaw-integration-zh.md  ← 本文档
└── docker-compose.yml
```

---

## 十二、完整操作流程总结

```bash
# 1. 克隆项目
git clone https://github.com/antaizhang/aegis && cd aegis

# 2. 启动 AEGIS（二选一）
docker compose up -d                          # Docker 方式
# 或
npm install && cd packages/gateway-mcp && npm start  # 本地方式

# 3. 验证 Gateway
curl http://localhost:8080/health

# 4. 安装 CLI
npm link packages/cli

# 5. 配置 OpenClaw
agentguard openclaw setup --gateway http://localhost:8080 --servers filesystem,github --blocking

# 6. 验证拦截效果
agentguard openclaw verify

# 7. 打开 Dashboard 查看日志
open http://localhost:3000

# 完成! OpenClaw 现在所有的 MCP 工具调用都会经过 AEGIS 安全检查。
```
