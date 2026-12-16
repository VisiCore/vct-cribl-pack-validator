---
name: cribl
description: >-
  Use when creating, updating, reviewing, testing, releasing, or deploying a
  Cribl Edge or Stream pack under the VisiCore pack rules.
---

# VisiCore Cribl Pack Rules

This plugin is the single home for VisiCore Cribl pack rules. See the
[pack validator skill](../validate-pack/SKILL.md) when reviewing a `.crbl`.

## Installing the Plugin

Add the following two keys to `.claude/settings.json` or your user-level
Claude Code settings. The source uses the public GitHub repository.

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

See the [Claude Code settings reference](https://code.claude.com/docs/en/settings)
for marketplace registration and enabled plugin settings.

## Current Rules

The pack rules and references will be listed here.
