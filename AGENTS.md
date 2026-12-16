# Cribl Pack Validator — Repo Maintenance

This repository hosts the VisiCore Cribl plugin and three separate skills.
Generic Cribl guidance and VisiCore pack rules must never share a skill.

## Repo Structure

```text
vct-cribl-pack-validator/
├── .claude-plugin/             ← marketplace and plugin manifests
├── skills/
│   ├── cribl/                  ← generic Cribl guidance and official links
│   ├── visicore-cribl-packs/   ← VisiCore-only pack rules
│   └── validate-pack/          ← validator scoped to VisiCore packs
├── .claude/skills/             ← legacy validation skill path
├── AGENTS.md                   ← repository guidance
└── README.md                   ← user-facing docs
```

## Editing Rules

- Put generic Cribl guidance and official product links in `skills/cribl/`.
- Put VisiCore pack rules in `skills/visicore-cribl-packs/`.
- `skills/validate-pack/SKILL.md` holds every validation check. It also
  links to Cribl's current checklist and the VisiCore pack rules.
- The old `.claude/skills/validate-pack/SKILL.md` path remains a compatibility
  symlink to the canonical validator skill.

## Using the Skills

In plugin mode, invoke the validator with
`/visicore-cribl:validate-pack <path-to-crbl>`. Legacy `.claude/skills`
discovery continues to provide `/validate-pack`. See `README.md` for setup
details.
