# Contributing to TreeDB

Thank you for your interest in contributing to the `github.com/tree-db` ecosystem!

## Repository Boundaries

- **`tree-db/treedb` (`module treedb.dev`)**: 100% pure-Go (`CGO_ENABLED=0`), MIT-licensed core engine, query/SQL/object-storage/Wasm layers, and public `cmd/treedb*` binaries. Keep root `go.mod` free of `replace` directives, CGO libraries, and cross-engine benchmark comparators (`module_purity_test.go` enforces this in CI).
- **`tree-db/treedb-bench`**: Cross-engine benchmarks, CGO comparators (SQLite, USearch, LMDB), and profiling harnesses. Use `make work-local TREEDB=../treedb` for local unmerged engine profiling via `go.work`.
- **`tree-db/treedb-integrations`**: Heavy, CGO, or non-Go connectors (`postgres-fdw`, `geth-ethdb`, `python`).
- **`tree-db/treedb-repo-mcp`**: Commit-pinned MCP server and agent memory/trace bus (`treedb.ai`).

## Before Opening a Pull Request

1. Run `CGO_ENABLED=0 go vet ./...` and `CGO_ENABLED=0 go test ./...` in the target repo.
2. For engine changes in `tree-db/treedb`, run `-race` on affected packages and ensure `TestModulePurity` passes.
3. Keep PRs focused, well-tested, and include reproduction commands for performance or bug fixes.
