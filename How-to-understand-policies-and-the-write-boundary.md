# How-to: policies and the write boundary

> `cie/tool_policy.py` — enforcement is **server-side**: tools a
> caller may not use are never registered, not "registered then
> denied".

## The policies

| policy | sees | for |
|---|---|---|
| `readonly` (what `cie init` registers) | 85 read tools | MCP clients — safe default |
| `inspector` (HTTP default) | 85 read tools | network callers |
| `full` | all 135, incl. writes | your own agents, opted-in |

WRITE_TOOLS (tool_policy.py:18) is the fixed write list — file
writes, task pushes, result records. `permits()` (:110) checks it on
every registration and call. Historical aliases (forge/orchestrator/
miner/inspector) still resolve.

## Why "never registered" matters

The client's tool list IS the permission boundary — a read-only agent
can't be tricked or prompted into a write tool that isn't in its
vocabulary. Verified on the demo's readonly server: 85 tools, zero
write tools (`push_tasks` absent).

## Opting a client into writes

```bash
cie-mcp /path --backend embedded --policy full
```

or pass `--policy full` to `cie init`. Deliberate, never default.
