# Where everything lives

> **Where everything lives** — migrated from the README on 2026-08-31 and verified against the code at tag [v0.1.4](https://github.com/kannamma-labs/cie/blob/main/CHANGELOG.md); if code and wiki ever disagree, the code wins and this page gets a PR.


## Docs

- [Security model](https://github.com/kannamma-labs/cie/blob/main/docs/security.md) — the `run` tool's jail, timeout,
  and (optional) container seam, stated as a threat model: what is
  isolated, what is NOT, and which surface refuses what by default.
- [Benchmarks — urllib3](https://github.com/kannamma-labs/cie/blob/main/docs/benchmarks-urllib3.md) — the third dataset,
  fully regenerable from [`scripts/benchmark.sh`](https://github.com/kannamma-labs/cie/blob/main/scripts/benchmark.sh).
- [Benchmarks — psf/requests](https://github.com/kannamma-labs/cie/blob/main/docs/benchmarks-requests.md) — the same
  methodology re-run on a well-known public repo this project didn't
  write, not a self-referential proof case; a real win and a real recall
  gap, both reported.
- [Benchmarks — urllib3](https://github.com/kannamma-labs/cie/blob/main/docs/benchmarks-urllib3.md) — the third dataset,
  fully regenerable from [`scripts/benchmark.sh`](https://github.com/kannamma-labs/cie/blob/main/scripts/benchmark.sh).
- [Tool-selection accuracy](https://github.com/kannamma-labs/cie/blob/main/docs/tool-selection-accuracy.md) — does
  having 81+ tools instead of ~14 cost an agent selection accuracy?
  Measured, not asserted: 14/14 correct in both conditions, one run —
  the hypothesis that breadth costs accuracy didn't hold up here.
- [Benchmarks](https://github.com/kannamma-labs/cie/blob/main/docs/benchmarks.md) — real tool-call/response-size
  measurements against a real codebase, published honestly (including
  where it didn't win). *(The competitor head-to-head — CodeGraphContext/Serena
  actually installed and run — is maintained locally by the author and is
  not part of this public tree; its published claims are footnoted in the
  remaining benchmark docs.)*
- [Adding a language](https://github.com/kannamma-labs/cie/blob/main/docs/adding-a-language.md) — a complete, verified
  `LanguageAdapter` for a language cie has never seen, no tree-sitter
  grammar or LSP involved.

