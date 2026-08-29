<!-- owner: shikanime | zone: internal | purpose: install/run/release -->

# Runbook

## Install

```bash
go build -o automata ./cmd/automata
# or
go install github.com/shikanime-studio/automata/cmd/automata@latest
```

## Run

```bash
./automata update --all [DIR]          # everything
./automata update kustomization [DIR] # only kustomize tags/labels
./automata update <subcommand> [DIR]  # a single updater
LOG_LEVEL=debug ./automata update --all .
```

## Release

Tag a release; consumers install via `go install @<tag>` or `nix build`.
No published binary assets required.

## Branch protection

`main` is protected (review + linear history + signed commits). Land with
`gh stack merge`.
