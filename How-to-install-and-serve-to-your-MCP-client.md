# How-to: install and serve to your MCP client

> Verified live 2026-08-31 against real Claude Code 2.1.251 (spawn,
> handshake, tool call). Cursor/Codex config shapes verified, those
> apps weren't on the test machine.

## One-time install (per machine)

```bash
uv tool install "cie-mcp[mcp] @ git+https://github.com/kannamma-labs/cie.git@v0.1.4"
```

Puts `cie` and `cie-mcp` on PATH. Plain pip works too (see the README
install section). Once the PyPI upload lands, this collapses to
`uv tool install "cie-mcp[mcp]"`.

## Per project: index, then register

```bash
cd /path/to/your/project
cie index .        # ~1.9s on a 110-file repo; writes .cie/graph.db
```

Either register automatically:

```bash
cie init .         # detects Claude Code (.mcp.json) / Cursor (~/.cursor/mcp.json),
                   # writes spawn-robust entries + AGENTS.md/CLAUDE.md blocks
```

…or the one-liner inside Claude Code (local scope, connects
immediately):

```bash
claude mcp add cie -- $(command -v cie-mcp) "$PWD" --backend embedded --policy readonly
claude mcp list    # expect: cie: ... ✔ Connected
```

Codex: `cie init` prints the exact `[mcp_servers.cie]` TOML snippet —
it never auto-edits that file.

**Spawn-robustness**: `cie init` writes an absolute command (or the
interpreter via `-m cie.mcp_server` when the script isn't on PATH), so
GUI-launched clients with a minimal PATH still spawn the server.

## Multiple projects?

Run `cie init` (or the one-liner) inside each — clients namespace
tools by server name, so `cie-web` and `cie-api` coexist:
`mcp__cie-web__search_symbol` vs `mcp__cie-api__search_symbol`
(verified live with two projects in one Claude Code session).

## Next

- [Choose your storage backend](How-to-choose-your-storage-backend)
- [Troubleshoot](How-to-troubleshoot) if `claude mcp list` doesn't say Connected
