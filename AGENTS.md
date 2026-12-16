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
- Put VisiCore-only choices in `skills/visicore-cribl-packs/`. Label each as
  a VisiCore difference or addition.
- Keep `skills/validate-pack/` scoped to VisiCore packs. It links to the
  current Cribl checklist and every VisiCore rule. Do not copy checklist
  items into the skill.
- The old `.claude/skills/validate-pack/SKILL.md` path remains a compatibility
  symlink to the canonical validator skill.

## Using the Skills

In plugin mode, invoke the validator with
`/visicore-cribl:validate-pack <path-to-crbl>`. Legacy `.claude/skills`
discovery continues to provide `/validate-pack`. See `README.md` for setup
details.
