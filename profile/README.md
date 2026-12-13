# TreeDB

**One pure-Go database engine for key-value, documents, SQL, full-text search, vectors, and columnar analytics — plus commit-pinned MCP intelligence for AI coding agents.**

- **Engine & Docs:** [treedb.dev](https://treedb.dev) (`go get treedb.dev`) · **Pre-Alpha Developer Preview**
- **Agent Intelligence (MCP):** [treedb.ai](https://treedb.ai) (`tree-db/treedb-repo-mcp`)
- **Live Zero-Server Wasm Showcases:** [math.treedb.dev](https://math.treedb.dev) · [law.treedb.dev](https://law.treedb.dev)

## Repositories

| Repository | Role |
| --- | --- |
| [`tree-db/treedb`](https://github.com/tree-db/treedb) | Flagship pure-Go (`CGO_ENABLED=0`, MIT) database engine (`module treedb.dev`): KV, `collections`, `query`, `sql`, `objstore` (S3 / HTTP 206 `Range`), `readonly` (Wasm), `pgwire`, `nativewire`, `mongo_gateway`, and `cmd/treedb` |
| [`tree-db/treedb-bench`](https://github.com/tree-db/treedb-bench) | Cross-engine comparative benchmark harnesses (`unified_bench`, `benchprof`, MongoDB/SQLite/USearch/ClickBench comparators) and `go.work` local engine profiling |
| [`tree-db/treedb-integrations`](https://github.com/tree-db/treedb-integrations) | Ecosystem connectors: PostgreSQL 17 FDW, `go-ethereum/ethdb` adapter, and Python clients |
| [`tree-db/treedb-repo-mcp`](https://github.com/tree-db/treedb-repo-mcp) | Commit-pinned multi-repo code search, AST symbols, GitHub sync, persistent agent memory, and OTLP trace MCP server (`treedb.ai`) |
| [`tree-db/treedb-site`](https://github.com/tree-db/treedb-site) | Unified Cloudflare Worker & documentation site for `treedb.dev` and `treedb.ai` |
| [`tree-db/frontier-math`](https://github.com/tree-db/frontier-math) · [`tree-db/lean-us-law-index`](https://github.com/tree-db/lean-us-law-index) | Zero-server browser Wasm + HTTP 206 `Range` TreeDB showcase atlases |

> **Pre-Alpha Notice:** TreeDB (`treedb.dev` `v0.1.x`) is currently in **Pre-Alpha Developer Preview**. On-disk formats and public APIs may evolve between pre-alpha releases; use `treedb collections-export-jsonl` and `treedb collections-import-jsonl` for logical collection migrations.
