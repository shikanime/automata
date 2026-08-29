<!-- owner: shikanime | zone: internal | purpose: CLI/env/config surface -->

# Reference

## Commands

- `automata update --all [DIR]` — run every updater.
- `automata update kustomization [DIR]` — kustomize image tags + labels.
- `automata update workflows [DIR]` — bump GitHub Actions to latest major.
- `automata update <name> [DIR]` — a single registered updater.
- `automata --help` — list subcommands.

## Environment

- `LOG_LEVEL` — `debug` | `info` | `warn` | `error` (default `info`).
- `GITHUB_TOKEN` — optional PAT/App token for GitHub API auth.

## Config

No config file; behaviour is driven by CLI flags + the two env vars above.
