# cie — Code Insight Engine

> The only code graph that knows which tasks and tests actually
> implement your code. This wiki is the developer home: architecture
> from the codebase, and how-tos for everything. The
> [README](https://github.com/kannamma-labs/cie) stays lean — demo,
> install, contributors — everything else lives here.

**New here?** Watch the 30-second demo on the README, install with one
command, then read [Architecture](Architecture) — it's written from the
codebase with file references, not marketing.

## Navigation

| Start with | Page |
|---|---|
| How the pieces fit (graph → policy → front-ends) | [Architecture](Architecture) |
| Install + serve to Claude Code / Cursor / Codex | [How-to: install and serve to your MCP client](How-to-install-and-serve-to-your-MCP-client) |
| Embedded SQLite vs Neo4j — the one selection rule | [How-to: choose your storage backend](How-to-choose-your-storage-backend) |
| Ask "what breaks, and which tests catch it?" | [How-to: ask impact questions](How-to-ask-impact-questions) |

### How-tos

- [Install and serve to your MCP client](How-to-install-and-serve-to-your-MCP-client) — one-click, the one-liner, multi-project
- [Choose your storage backend](How-to-choose-your-storage-backend) — auto, `--backend`, `CIE_BACKEND`, and when Neo4j
- [Run the Neo4j team mode](How-to-run-the-Neo4j-team-mode) — shared graph, `--project` namespaces, env config
- [Index and keep it fresh](How-to-keep-the-index-fresh) — index, reindex, watch, freshness_report
- [Ask impact questions](How-to-ask-impact-questions) — callers/affected_by/test_map workflows
- [Use the task & QA layer](How-to-use-the-task-and-QA-layer) — tasks, PRD hierarchy, traceability
- [Enable semantic search](How-to-enable-semantic-search) — env-gated embeddings, hybrid retrieval
- [Share a snapshot or serve HTTP](How-to-share-a-snapshot-or-serve-over-HTTP) — export-html, the HTTP tool-mount
- [Understand policies and the write boundary](How-to-understand-policies-and-the-write-boundary) — readonly vs full, server-side enforcement
- [Troubleshoot](How-to-troubleshoot) — real errors and their real fixes

### Reference

- [Extraction pipeline](Extraction-pipeline) — three passes, 9 languages
- [Data model](Data-model) — node kinds, edge kinds, confidence
- [Tool reference](Tool-reference) — the ~135-tool surface
- [Security and determinism](Security-and-determinism)
- [Two tiers](Two-tiers) · [Project layout](Project-layout) · [Where everything lives](Docs-index)
- [Contributing (details)](Contributing-%28details%29) — dev setup, suite, conformance harness, the honesty bar
- [Benchmarks](Benchmarks) — headline numbers with links to raw artifacts

## Where the truth lives

This wiki is narrative. **Evidence stays in the repo**: benchmark
methodology + raw JSON
([docs/benchmarks.md](https://github.com/kannamma-labs/cie/blob/main/docs/benchmarks.md)),
the demo's uncut casts + production log
([docs/demo](https://github.com/kannamma-labs/cie/tree/main/docs/demo)),
and the dated record of every change
([CHANGELOG.md](https://github.com/kannamma-labs/cie/blob/main/CHANGELOG.md)).
If wiki and code ever disagree, the code wins — then this wiki gets a
fix.