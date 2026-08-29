<!-- owner: shikanime | zone: internal | purpose: known failure modes -->

# Troubleshooting

## GitHub API rate limited

Unauthenticated calls hit low rate limits. Export `GITHUB_TOKEN` (a PAT or
App token) to raise the ceiling; the CLI logs `warn` on 403s.

## `update.sh` not running

Scripts run only when executable (`chmod +x`) and discovered by the tree
walk. A non-executable `update.sh` is skipped silently.

## Wrong image tag bumped

`internal/kio` edits `kustomization.yaml` image entries by name. If a tag is
pinned by digest or set outside `images:`, Automata leaves it untouched —
adjust the kustomization instead.

## Build fails on Go version

`go.mod` pins `go 1.24.5`. Use the repo dev shell (`direnv allow`) to get
the matching toolchain.
