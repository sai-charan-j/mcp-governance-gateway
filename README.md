# mcp-governance-gateway

A self-hosted control plane for AI agents' tool calls. Agents connect to one MCP endpoint, and the gateway checks who the agent is, whether it may call the tool, and whether it is within its budget. It then forwards the call, traces it and writes an audit record. A single command suspends an agent that misbehaves.

> **Status: in design.** There is no release yet and nothing to install. This README describes what v0.1 will do. The roadmap below tracks progress.

## The problem

As teams give agents access to more tools through the Model Context Protocol (MCP), the same questions come up:

- Which agents exist, who owns them, and which tools can each one call?
- How do you stop one agent right now, without redeploying it?
- How do you limit how much an agent can do in a minute or a month?
- Who called what, with which arguments, and what was the result?
- Which team should be charged for the usage?

Each agent and each tool server answering these on its own does not scale. A gateway in the middle answers them in one place.

## What the gateway does

- **Onboarding:** register an agent with an owner and team, and issue it an API key
- **Tool access control:** allow or deny tools per agent, using tool name patterns
- **Rate limits and budgets:** per-minute limits and per-period call or cost budgets, with automatic suspension when a budget is exceeded
- **Kill switch:** suspend an agent immediately from the CLI or the admin API, and re-enable it later
- **Offboarding:** revoke an agent's keys and retire it
- **Audit log:** an append-only record of every call and every decision, with arguments redacted
- **Tracing:** an OpenTelemetry span for every call, sent through [genai-trace-relay](https://github.com/sai-charan-j/genai-trace-relay)
- **Charge-back:** daily usage per agent and team
- **Admin roles:** platform admin, team owner and auditor

## How a tool call flows

```mermaid
sequenceDiagram
  participant A as Agent
  participant G as Gateway
  participant P as Policy engine
  participant DB as Postgres
  participant T as MCP tool server
  participant R as genai-trace-relay
  A->>G: tools/call (agent API key)
  G->>DB: look up agent and status
  alt agent suspended
    G-->>A: error: agent suspended
  end
  G->>P: allow(agent, tool, args)?
  P->>DB: policies and budget used
  alt denied or over budget
    G-->>A: error with reason
  else allowed
    G->>T: forward call
    T-->>G: result
    G-->>A: result
  end
  G->>DB: audit record and usage counter
  G->>R: OTLP span (agent, tool, decision, latency)
```

## Agent lifecycle

```mermaid
stateDiagram-v2
  [*] --> Registered: onboard
  Registered --> Active: policies attached, key issued
  Active --> Suspended: kill switch or budget breach
  Suspended --> Active: owner re-enables
  Active --> Offboarded: keys revoked
  Suspended --> Offboarded
  Offboarded --> [*]
```

## What it stores

State lives in Postgres.

| Table | Key columns | Purpose |
|---|---|---|
| `agents` | id, name, owner, team, status, created_at, suspended_reason | onboarding, offboarding, kill switch |
| `agent_keys` | id, agent_id, key_hash, prefix, expires_at, revoked_at | authentication; only hashes are stored and a key is shown once |
| `tool_servers` | id, name, url, transport, auth_secret_ref, health | registry of upstream MCP servers |
| `tools` | id, server_id, name, schema_hash, risk_level | discovered tools; a schema change is flagged |
| `policies` | id, agent_id, tool_pattern, effect, rate_per_min, requires_approval | allow or deny per tool and rate limits |
| `budgets` | agent_id, period, max_calls, max_cost, used_calls, used_cost | usage limits and automatic suspension |
| `audit_log` | ts, agent_id, tool_id, decision, reason, args_redacted, latency_ms, trace_id | append-only record of every call |
| `usage_daily` | date, agent_id, team, calls, cost | charge-back per team |
| `admins` | id, email, role | access to the admin API |

Secrets for upstream tool servers are referenced by name (`auth_secret_ref`) and read from the environment, never stored in the database.

## Roadmap to v0.1

- [ ] MCP streamable HTTP proxy for one or more upstream servers, with tool discovery
- [ ] Agent registry and API keys
- [ ] Allow and deny policies, per-minute rate limits and call budgets
- [ ] Kill switch and offboarding through a CLI and an admin REST API
- [ ] Admin roles: platform admin, team owner, auditor
- [ ] Audit log and daily usage report per team
- [ ] OTLP spans for every call, sent through genai-trace-relay
- [ ] `docker compose` demo: an agent is blocked from a delete tool, then suspended when it exceeds its budget

## After v0.1

- Human approval step for tools marked as risky
- Sampled scoring of tool calls with [trace-judge](https://github.com/sai-charan-j/trace-judge)
- A small admin UI
- OIDC sign-in for admins

## Planned stack

Python, FastAPI, the MCP Python SDK, Postgres, OpenTelemetry, pytest, ruff, uv.

## Related projects

- [genai-trace-relay](https://github.com/sai-charan-j/genai-trace-relay): carries the gateway's spans to observability backends
- [trace-judge](https://github.com/sai-charan-j/trace-judge): scores agent behaviour from those traces

## Contributing

The design is still taking shape. Issues with questions or ideas are welcome. Pull requests go to the `develop` branch.

## License

[Apache License 2.0](LICENSE)
