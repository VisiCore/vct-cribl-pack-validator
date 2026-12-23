# Cribl Pack Validator — Repo Maintenance

This repository hosts the VisiCore Cribl plugin and its skills. Generic
Cribl guidance and VisiCore pack rules must never share a skill.

## Repo Structure

```text
vct-cribl-pack-validator/
├── .claude-plugin/             ← marketplace and plugin manifests
├── skills/
│   ├── cribl/                  ← generic Cribl guidance and official links
│   ├── visicore-cribl-packs/   ← VisiCore-only pack rules
│   ├── validate-app/           ← app validator
│   └── validate-pack/          ← pack validator
├── .claude/skills/             ← legacy validation skill path
├── AGENTS.md                   ← repository guidance
└── README.md                   ← user-facing docs
```

## Editing Rules

- Put generic Cribl guidance and official product links in `skills/cribl/`.
- Put VisiCore pack rules in `skills/visicore-cribl-packs/`. No other skill
  mentions VisiCore.
- `skills/validate-pack/SKILL.md` holds every pack validation check.
- The old `.claude/skills/validate-pack/SKILL.md` path remains a compatibility
  symlink to the canonical validator skill.

## Using the Skills

In plugin mode, invoke the validator with
`/visicore-cribl:validate-pack <path-to-crbl>`. Legacy `.claude/skills`
discovery continues to provide `/validate-pack`. See `README.md` for setup
details.
