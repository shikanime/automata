<!-- owner: shikanime | zone: internal | purpose: package layout and design -->

# Architecture

`automata` is a single Go binary (`cmd/automata`) built on subcommands under
`internal/`:

- `internal/config` — loads config and environment (`LOG_LEVEL`,
  `GITHUB_TOKEN`).
- `internal/updater` — orchestrates the `update` subcommands.
- `internal/kio` — reads/writes `kustomization.yaml` (image tags, labels).
- `internal/github` — queries the GitHub API for Actions versions.
- `internal/helm` — Helm chart/tag handling.
- `internal/container` — container image reference parsing.
- `internal/fsutil` — filesystem walking and `.gitignore` detection.

## Design intent

One `update --all [DIR]` walks a tree: for each `kustomization.yaml` it
refreshes image tags + recommended labels; for each workflow it bumps
Actions to the latest major; and it runs any `update.sh` it finds. Pure Go,
vendored deps under `vendor/`, no external services required (GitHub calls
optional behind `GITHUB_TOKEN`).
