# VCT Cribl Pack Validator

This repository distributes three Claude Code skills:

- `cribl` links to generic Cribl guidance and official product documentation.
- `visicore-cribl-packs` contains only VisiCore pack rules.
- `validate-pack` checks VisiCore packs against Cribl’s current checklist and
  the VisiCore rules.

Keep generic Cribl guidance in `cribl` and VisiCore rules in
`visicore-cribl-packs`.

## Install

Register the marketplace and enable the plugin in Claude Code settings:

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

Then install the plugin once per user:

```sh
claude plugin install visicore-cribl@vct-cribl
```

See the [Claude Code settings reference][settings] and [marketplace
guide][marketplace]. The GitHub source is private and requires authorized
access.

## Use

Use the [generic Cribl skill](skills/cribl/SKILL.md) for official Cribl
guidance. Use the [VisiCore pack rules](skills/visicore-cribl-packs/SKILL.md)
for local requirements. In plugin mode, invoke the validator with
`/visicore-cribl:validate-pack <path-to-crbl>`.

Legacy `.claude/skills` discovery continues to provide `/validate-pack`; it
remains a compatibility symlink to the canonical skill.

## Repository Guidance

See [AGENTS.md](AGENTS.md) for repository structure and the rule that generic
Cribl guidance and VisiCore-specific rules live in separate skills.

[settings]: https://code.claude.com/docs/en/settings-reference
[marketplace]: https://code.claude.com/docs/en/plugins/create-marketplace
