---
name: cribl
description: >-
  Use when creating, updating, reviewing, testing, releasing, or deploying a
  Cribl Edge or Stream pack under the VisiCore pack rules.
---

# VisiCore Cribl Pack Rules

This plugin is the single home for VisiCore Cribl pack rules. Use the
[validator skill](../validate-pack/SKILL.md) to review a `.crbl` file.

## Installing the Plugin

Add the following two keys to `.claude/settings.json` or your user-level
Claude Code settings. These project settings register the marketplace and
enable its plugin; they do not install it. The source is private, so users
need authorized GitHub access.

```json
{
  "extraKnownMarketplaces": {
    "vct-cribl": {
      "source": {
        "source": "github",
        "repo": "VisiCore/vct-cribl-pack-validator"
      }
    }
  },
  "enabledPlugins": {
    "visicore-cribl@vct-cribl": true
  }
}
```

After the project marketplace is registered, install the plugin once per user:

```sh
claude plugin install visicore-cribl@vct-cribl
```

See the [Claude Code settings reference](https://code.claude.com/docs/en/settings-reference)
for marketplace registration and enabled plugin settings, and the
[marketplace guide](https://code.claude.com/docs/en/plugins/create-marketplace)
for plugin namespacing.

## Current Rules

- IDs use `<org>-<edge|stream>-<name>`: VisiCore uses `visicore`; other
  prefixes are `cc` or a third-party owner's single lowercase word. Add `-io`
  for Sources or Destinations; use `vct` only inside packs. See [naming](references/naming.md).
- Sources set `metadata.datatype`. See [routes](references/routes-pipelines.md).
- Datatype routes use `datatype=='<value>'`, `output: __group`, and
  `targetContext: group`, with same-named pipelines. The only enabled `true`
  filter is final `id: default` with `pipeline: passthru`. See [routes](references/routes-pipelines.md).
- Bind Pack variables with hard-coded OS defaults when supported; otherwise
  document literal OS paths in the README. Do not use environment variables.
  See [PII and paths](references/pii-and-paths.md).
- Usernames may pass only with a disabled `C.Mask.sha256` group using Pack
  variable `vct_hash_salt` in every carrying pipeline, including patterns in
  `eventMessage` and `_raw`. See [PII and paths](references/pii-and-paths.md).
- Sources ship disabled. Apple Unified Logs uses `readMode: newest`; macOS
  File Monitor uses manual mode, an allowlist, depth 0, and `tailOnly: true`.
  See [Sources](references/sources.md).
- Edge and Stream target 4.20.4 on public GitHub runners, with the Edge gate
  on macOS. See [testing](references/testing.md).
- Bump `package.json` on `main` for `v<version>`; shared jpe-cribl builds the
  `.crbl` and moves `latest`. Do not use release-please; agents do not set major.
  See [release](references/release.md).
- New packs start at 0.1.0; existing packs keep their version line. See [release](references/release.md).
- Use the pinned HelloPacks and Knowledge Pack commits as Git deployment
  references only; see [deployment guidance](references/deployment-gitops.md).

## References

|Reference|Use it for|
|---|---|
|[naming.md](references/naming.md)|Pack ID inputs and naming decisions|
|[sources.md](references/sources.md)|Copy-paste Source YAML|
|[routes-pipelines.md](references/routes-pipelines.md)|Datatype routes and pipelines|
|[pii-and-paths.md](references/pii-and-paths.md)|Identity handling and OS paths|
|[testing.md](references/testing.md)|Test commands, runners, and Cribl baseline|
|[release.md](references/release.md)|Versions and release flow|
|[deployment-gitops.md](references/deployment-gitops.md)|Pinned Git deployment references|
|[glossary.md](references/glossary.md)|Cribl terms used by these rules|

## Stop and Ask

- A pack needs a new organization prefix.
- A change adds, removes, or changes PII handling.
- A requested step writes to any VisiCore repository or deployment.
- A release would set a major version.
