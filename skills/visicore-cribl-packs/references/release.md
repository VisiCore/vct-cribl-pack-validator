# Pack Releases

**VisiCore addition:** New internal Packs start at `0.1.0`; preserve the existing
version line when updating a Pack.

**VisiCore addition:** The `package.json` version on `main` drives the
`v<version>` tag. The shared release workflow builds the `.crbl` artifact and
moves the `latest` tag.

**VisiCore addition:** Do not use release-please. Agents do not set a major
version; ask before a major release.

**VisiCore addition:** The [shared release workflows][workflow] own artifact
building and tag movement.

[workflow]: https://github.com/jpe-cribl/.github
