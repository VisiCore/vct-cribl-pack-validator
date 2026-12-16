# VCT Cribl Pack Validator

This repository is the single home for VisiCore Cribl pack rules and the
`vct-cribl` Claude Code marketplace. Its `visicore-cribl` plugin provides a
group skill for pack development and a validator skill for `.crbl` reviews.

## Install

Register the marketplace and enable `visicore-cribl@vct-cribl` with the two
settings keys shown in the [Cribl group skill](skills/cribl/SKILL.md#installing-the-plugin).
Claude Code reads the plugin entry from
[`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).

## Use

Ask Claude Code to use the `cribl` skill when creating, testing, releasing, or
deploying a pack. Invoke the validator with `/validate-pack <path-to-crbl>`.
The [validator skill](skills/validate-pack/SKILL.md) defines the review
workflow and report format.

Existing users who registered the repository's
`.claude/skills` directory can keep that setting. Its
`validate-pack/SKILL.md` file remains a compatibility symlink to the canonical
plugin skill.

## Repository Guidance

The [group skill](skills/cribl/SKILL.md) links to the authoritative pack rules
and references. Keep each rule in one home and link to it from other documents.
