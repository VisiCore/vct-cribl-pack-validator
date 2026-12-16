---
name: validate-pack
description: >-
  Use when the user asks to validate, review, audit, or check a Cribl pack,
  including a `.crbl` file or a pack repository.
argument-hint: "[file-path]"
---

# Cribl Pack Validator

Review the provided Cribl pack or `.crbl` file and produce the report below.
Follow the canonical rules linked from the [Cribl group skill](../cribl/SKILL.md).

## Automated Checks First

When a pack repository is available, run its checks from the repository root
before making model-based judgments. Run these in order and record each result:

1. `make test`
2. `python3 -m pytest` for the shared pytest suite.
3. `scripts/build-pack.sh`

If a command is absent, unavailable, or fails, report that result accurately.
Do not skip or bypass a check that is present. Use model judgment only for
properties these commands cannot check. The [testing reference](../cribl/references/testing.md)
describes the runner and Cribl-version requirements.

If the only input is an exported `.crbl` file and its source repository is not
available, mark repository commands as not run and continue with the artifact.

## Review Workflow

1. Inventory Sources, Destinations, Routes, Pipelines, functions, lookups, and
   sample data.
2. Unpack an exported `.crbl` into a temporary directory with `tar` and inspect
   its contents. Keep the supplied archive unchanged.
3. Compare pack configuration with the canonical references linked from the
   [Cribl group skill](../cribl/SKILL.md): naming, Sources, routes and pipelines,
   PII and paths, testing, release, deployment, and glossary.
4. Check for credentials, secrets, private endpoints, or other sensitive data.
   Do not repeat secret values in the report.
5. Review functions, ordering, expressions, regex safety, duplicate
   destinations, descriptions, and sample coverage. Separate objective
   failures from recommendations that need human judgment.
6. Save the report to `./reports/<pack_id>-<date>.md`. Create `reports/` if
   needed. Clean up only the temporary extraction directory created for this
   review.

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
- <check name>: <what was found and why it's a concern>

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

Report a finding only when the pack or command output supports it. Link each
finding to the relevant canonical reference. Mark unverified behavior as
unverified; do not infer live deployment, runtime behavior, or data delivery
from static pack files.
