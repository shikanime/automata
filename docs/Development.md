<!-- owner: shikanime | zone: internal | purpose: local build/test loop -->

# Development

## Prerequisites

- Go `1.24.5` (see `go.mod`).
- `nix` + `direnv` for the repo dev shell (`direnv allow`).

## Local loop

```bash
direnv allow
go build -o automata ./cmd/automata
go test ./...
nix fmt            # treefmt over Go/Markdown/Nix
```

## How to add an updater

1. Add a package under `internal/` (e.g. `internal/<thing>`).
1. Wire it into `internal/updater` so `update --all` invokes it.
1. Add unit tests; run `go test ./...` and `nix flake check`.
1. `nix fmt`, then open a PR (stack workflow in `AGENTS.md`).
