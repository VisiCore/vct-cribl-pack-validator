# Cribl Pack Validator — Repo Maintenance

This repository is the VisiCore Cribl rules home and Claude Code plugin
marketplace. It contains the `cribl` group skill and `/validate-pack` skill.

## Repo Structure

```text
vct-cribl-pack-validator/
├── .claude-plugin/        ← marketplace and plugin manifests
├── skills/
│   ├── cribl/              ← group skill and its references
│   └── validate-pack/      ← pack validation skill
├── .claude/skills/         ← legacy validation skill path
├── AGENTS.md               ← repository guidance
└── README.md               ← user-facing docs
```

## Editing Validation Rules

Group rules live in `skills/cribl/SKILL.md` and its `references/` directory.
Validation steps and report format live in `skills/validate-pack/SKILL.md`.
The old `.claude/skills/validate-pack/SKILL.md` path remains as a compatibility
symlink to the canonical skill.

## Using the Skill

The validator is invoked with `/validate-pack <path-to-crbl>` from any Claude
Code session where this plugin is enabled. See `README.md` for setup details.
