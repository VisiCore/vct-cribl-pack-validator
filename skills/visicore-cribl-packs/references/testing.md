# Testing

When a source repository is available, run these commands from its root in
order, and record any that are unavailable or fail:

1. `make test`
2. `python3 -m pytest`
3. `scripts/build-pack.sh`

The [shared workflows][workflow] define the Cribl versions and runners CI
tests against.

[workflow]: https://github.com/jpe-cribl/.github
