# Pack Releases

Use each pack's existing version line. A new pack starts at `0.1.0`; do not
reset an existing pack's version.

The release flow is driven by the `package.json` version on `main`. A version
bump creates the `v<version>` tag. The shared jpe-cribl release workflow builds
the `.crbl` artifact and moves the `latest` tag to that release.

Do not use release-please. Agents do not set a major version. Stop and ask
before any major-version release. The [shared jpe-cribl workflows](https://github.com/jpe-cribl/.github)
own artifact building and tag movement.
