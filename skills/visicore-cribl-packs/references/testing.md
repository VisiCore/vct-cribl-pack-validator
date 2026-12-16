# Testing and Compatibility

## Repository Checks

**VisiCore addition:** When a source repository is available, run these
commands from its root in order:

1. `make test`
2. `python3 -m pytest`
3. `scripts/build-pack.sh`

**VisiCore addition:** Record unavailable commands and failures. Do not
bypass a failing check.

## Compatibility Target

**VisiCore addition:** Test against Cribl Edge and Stream 4.20.4 on public
GitHub-hosted runners. Run the macOS Source gate on a macOS runner. Cover
Apple Unified Logs and File Monitor configuration.

See [GitHub-hosted runner documentation][runners] and the [shared workflow
repository][workflow] for runner and workflow definitions.

[runners]: https://docs.github.com/en/actions/reference/runners/github-hosted-runners
[workflow]: https://github.com/jpe-cribl/.github
