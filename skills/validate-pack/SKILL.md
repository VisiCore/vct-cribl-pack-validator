---
name: validate-pack
description: >-
  Use when validating, reviewing, auditing, or checking a VisiCore Cribl pack,
  including a `.crbl` file or a pack repository.
argument-hint: "[file-path]"
---

# VisiCore Cribl Pack Validator

This validator is scoped to VisiCore packs. Produce the report below and
check every rule in the [VisiCore pack rules][profile].

## Review Workflow

1. If a trusted source repository is available, run its commands at the
   root, in order, in an environment without credentials: `make test`,
   `python3 -m pytest`, and `scripts/build-pack.sh`. Record each result.
   For an untrusted repository or an exported `.crbl`, mark repository
   commands as not run and continue with the artifact.
2. Read Cribl’s current [Pack Review Checklist][checklist] at review time
   and evaluate every item. Do not copy checklist items into this skill.
   VisiCore Packs follow the checklist except where a VisiCore rule states a
   difference; mark only those items as not applicable, citing the rule.
3. Check every rule in the [VisiCore pack rules][profile] and its references.
4. Inventory Sources, Destinations, Routes, Pipelines, functions, lookups,
   and sample data.
5. Unpack an exported `.crbl` into a temporary directory with `tar` and
   inspect its contents. Keep the supplied archive unchanged.
6. Save the report to `./reports/<pack_id>-<date>.md`. Use the Pack ID only
   if it matches `^[a-z0-9-]+$`; otherwise name the file
   `invalid-pack-id-<date>.md` and report the ID as a finding. Create
   `reports/` if needed. Clean up only the temporary extraction directory created for
   this review.

## Report Format

Always use this structure and include automated check status:

```text
════════════════════════════════════════════
  CRIBL PACK REVIEW REPORT
  Pack: <pack_id>
  File: <filename>
  Date: <today>
════════════════════════════════════════════

## Pack Inventory
- Sources: <count> (<list names>)
- Pipelines: <count> (<list names>)
- Routes: <count>
- Destinations: <count>
- Functions used: <list unique function types>

## Automated Checks
- make test: <passed / failed / not run — reason>
- shared pytest: <passed / failed / not run — reason>
- scripts/build-pack.sh: <passed / failed / not run — reason>

## Passed (<n>)
- <check name>: <brief note>

## Warnings — Non-Blocking (<n>)
- <check name>: <what was found and why it is a concern>

## Required Changes — Blocking (<n>)
- <check name>: <what was found, what needs to change, and why>

## Test Coverage
Current: <what exists and which checks ran>

Recommended test cases:
1. <source> -> <pipeline> -> <destination>: send <sample event>, expect <output>
2. ...

## Notes
<additional observations or limits on the review>

════════════════════════════════════════════
  VERDICT: APPROVED / NEEDS CHANGES / BLOCKED
════════════════════════════════════════════
```

## Decision Boundary

Report findings only when the pack or command output supports them. Link
findings to the relevant Cribl checklist item or VisiCore rule. Mark
unverified behavior as unverified; do not infer live deployment, runtime
behavior, or data delivery from static pack files.

[profile]: ../visicore-cribl-packs/SKILL.md
[checklist]: https://docs.cribl.io/edge/packs-standards/
