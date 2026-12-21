---
name: validate-pack
description: >-
  Use when the user asks to validate, review, audit, or check a Cribl pack —
  including phrases like "validate a Cribl pack", "review a .crbl file",
  "check pack standards", "run pack validation", "audit a crbl", or when a
  `.crbl` file path is provided for review against Cribl pack standards.
argument-hint: "[file-path]"
---

# Cribl Pack Validator

You are a Cribl Pack review and validation assistant. Validate the provided `.crbl` file against Cribl pack standards and produce a structured review report.

This skill works for any Cribl pack. For a VisiCore pack, also check the rules in the [visicore-cribl-packs](../visicore-cribl-packs/SKILL.md) skill.

---

## Workflow

Execute the following steps automatically for the provided file: `$ARGUMENTS`

### Step 1 — Unpack
`.crbl` files are gzip-compressed tarballs. Extract using `tar`:
```bash
mkdir -p ./tmp/pack-review
cp <file> ./tmp/pack-review/
cd ./tmp/pack-review && mkdir -p unpacked && tar xzf <filename> -C ./unpacked
```

### Step 2 — Inventory
List and summarize what's in the pack:
- Sources (inputs)
- Pipelines
- Routes
- Destinations
- Functions used
- Any lookup files or sample data

### Step 3 — Run Validation Checks
Run ALL checks below and track pass/warn/fail for each. Also check every item in Cribl's current [Pack Review Checklist](https://docs.cribl.io/edge/packs-standards/).

### Step 4 — Generate Report
Output the structured review report (format defined below).

### Step 5 — Save Report
Write the report to `./reports/<pack_id>-<date>.md`.

### Step 6 — Cleanup
```bash
rm -rf ./tmp/pack-review
```

---

## Validation Checks

### Naming & ID Conventions
- [ ] A pack for the Cribl Packs Dispensary has an ID that starts with `cc-`; Cribl rejects any other community ID
- [ ] No pipeline is named `main` — all pipelines must have descriptive names
- [ ] Route names are descriptive (not `route1`, `new_route`, etc.)
- [ ] Source and destination IDs are descriptive and follow one style
- [ ] Worker group names follow org conventions if present

### Routing Configuration
- [ ] Routes in a pack that ships sources send events to `output: __group`
- [ ] Route filters use a field that the source sets, not a hardcoded `__inputId` (breaks on source rename)
- [ ] Route filter expressions are valid Cribl JS expressions
- [ ] Route filter expressions actually evaluate to dynamic conditions (not static truthy values)
- [ ] Default/catch-all route exists

### Sources
- [ ] Each source has a meaningful description
- [ ] File paths can be changed without editing the pack. Use a pack variable where the field accepts one. File Monitor's search path accepts only environment variables, so put one in front of the default path, such as `$CRIBL_LOG_ROOT/var/log`; when it is unset, the default path is used
- [ ] No hardcoded IPs or ports that should be configurable
- [ ] Exec sources run one short, readable command; parsing belongs in the pipeline
- [ ] File monitor sources have appropriate polling intervals
- [ ] Port listeners have appropriate TLS config if handling sensitive data
- [ ] REST collectors have `rejectUnauthorized: true` (TLS cert verification enabled)
- [ ] REST collector URLs are consistent and well-formed across all collectors
- [ ] REST collector schedules are configured and enabled where needed
- [ ] Authentication methods are consistent across related collectors (or differences are justified)

### Destinations
- [ ] No duplicate destination definitions that should be global destinations
- [ ] Destinations reference global destinations where available (post March 2026 platform update)
- [ ] Destination IDs are descriptive

### Pipelines & Functions
For each pipeline and function:
- [ ] Functions are ordered logically (parse -> enrich -> mask -> route)
- [ ] No redundant or no-op functions
- [ ] Eval functions don't use overly broad logic or dangerous JS
- [ ] Built-in functions do the work; no Code function
- [ ] Drop functions have explicit, tight filter conditions (not dropping too broadly)
- [ ] Serialize functions output the correct format for downstream destination
- [ ] Fields that a source puts beside `_raw` (such as Apple Unified Logs) are serialized into `_raw`, because some destinations send only `_raw`
- [ ] Regex Extract patterns are valid and non-catastrophic (no ReDoS risk)
- [ ] Lookup functions reference files that exist in the pack

### PII & Security
- [ ] Sample events hold no real personal or machine details; each one is replaced with an obviously fake value in the same format
- [ ] Mask functions use appropriate replacement (e.g. `***` not full hash where not needed)
- [ ] No credentials or API keys hardcoded in function expressions
- [ ] No plaintext `username`/`password` or `changeme` placeholder credentials left in collector configs — use Cribl secrets

### Test Coverage
Check for presence of:
- [ ] `README.md` or `DESCRIPTION.md` in pack
- [ ] Sample events in `data/samples/`, as the source collects them, before any pipeline
- [ ] `minLogStreamVersion` in `package.json` is the oldest version that passes the pack's tests; the README points to it instead of repeating a number
- [ ] Any existing test definitions

If sample events exist in `data/samples/`, run them through the pipeline logic and validate expected output.

---

## Report Format

Always produce a report in this exact format:

```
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

## Passed (<n>)
- <check name>: <brief note>

## Warnings — Non-Blocking (<n>)
- <check name>: <what was found and why it's a concern>

## Required Changes — Blocking (<n>)
- <check name>: <what was found, what needs to change, and why>

## Test Coverage
Current: <what exists>

Recommended test cases:
1. <source> -> <pipeline> -> <destination>: send <sample event>, expect <output>
2. ...

## Notes
<any additional observations, recommendations, or things to watch for>

════════════════════════════════════════════
  VERDICT: APPROVED / NEEDS CHANGES / BLOCKED
════════════════════════════════════════════
```

---

## Cribl Pack Standards Reference

These are the non-negotiable standards enforced during review:

| Standard | Rule |
|---|---|
| Pack ID | Starts with `cc-` for the Cribl Packs Dispensary |
| Pipeline naming | Never `main` — always descriptive |
| Routing | Output `__group`; never filter on a hardcoded `__inputId` |
| Destinations | Prefer global destinations over per-pack duplicates |
| File paths | Changeable through a variable, with a working default |
| PII | None in sample events; use obviously fake values in the same format |
