# Testing and Compatibility

## Automated Checks

Run these pack checks first, in order:

1. `make test`
2. `python3 -m pytest` for the shared pytest suite.
3. `scripts/build-pack.sh`

Record unavailable commands and failures. Do not bypass a failing check.
Model judgment covers only properties these checks cannot verify.

## CI Runners

Run CI on public GitHub-hosted runners. Pack checks should cover both Cribl
Edge and Stream 4.20.4. The Edge gate that exercises macOS Source behavior
runs on a macOS GitHub-hosted runner. This gate must cover Apple Unified Logs
and the macOS File Monitor configuration.

The Edge and Stream compatibility target is 4.20.4. An older-version matrix
is later work. See [GitHub-hosted runners](https://docs.github.com/en/actions/reference/runners/github-hosted-runners)
and the shared [jpe-cribl workflow repository](https://github.com/jpe-cribl/.github)
for runner and workflow definitions.
