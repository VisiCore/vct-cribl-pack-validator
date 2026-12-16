# VCT Cribl Pack Validator

This repository is the single home for VisiCore Cribl pack rules and the
`vct-cribl` Claude Code marketplace. Its `visicore-cribl` plugin provides a
group skill for pack development and a validator skill for `.crbl` reviews.

## Install

Use the two project settings keys in the [Cribl group skill](skills/cribl/SKILL.md#installing-the-plugin)
to register the marketplace and enable its plugin. They do not install the
plugin. After the project marketplace is registered, run
`claude plugin install visicore-cribl@vct-cribl` once per user. The GitHub
source is private and requires authorized access. Claude Code reads the plugin
entry from [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json).

## Use

Ask Claude Code to use the `cribl` skill when creating, testing, releasing, or
deploying a pack. In plugin mode, invoke the validator with
`/visicore-cribl:validate-pack <path-to-crbl>`. The
[validator skill](skills/validate-pack/SKILL.md) defines the review workflow
and report format.

Legacy `.claude/skills` directory discovery continues to provide
`/validate-pack`; that path remains a compatibility symlink to the canonical
plugin skill.

## Repository Guidance

The [group skill](skills/cribl/SKILL.md) links to the authoritative pack rules
and references. Keep each rule in one home and link to it from other documents.
