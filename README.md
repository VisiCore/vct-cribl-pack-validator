# VCT Cribl Pack Validator

AI-powered Cribl pack review and validation using Claude Code. Point it at a `.crbl` file, get a structured review report back.

The repo ships one plugin, `visicore-cribl`, for Claude Code, Codex, and Antigravity, with these skills:

- `cribl-pack-standards` — Cribl's Packs Publication Standards as a checklist, with example files
- `validate-pack` — the pack review below
- `validate-app` — app review against Cribl's guides
- `visicore-cribl-packs` — VisiCore pack rules (naming, routing, releases, testing)
- `cribl` — generic Cribl guidance and official documentation links

The plugin version is in `.claude-plugin/plugin.json`.

---

## What It Does

Validates Cribl packs against Cribl's [Packs Publication Standards](https://docs.cribl.io/stream/packs-standards/), plus extra checks of our own.

Coverage areas:

- **Naming & ID conventions** — pack IDs, pipeline names, route names
- **Routing configuration** — filters, `__group` output
- **Source & destination review** — hardcoded paths, duplicate destinations
- **Pipeline & function audit** — ordering, redundancy, risky logic
- **PII & security check** — fake values in sample events, credential hygiene
- **Test coverage gap analysis** — what tests exist and what's missing

---

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code), Codex, or Antigravity installed
- A Cribl `.crbl` pack file to validate

---

## Installation

Install the skills once, for the tool you use:

```bash
# Claude Code
claude plugin marketplace add VisiCore/vct-cribl-pack-validator
claude plugin install visicore-cribl@visicore-cribl

# Codex
codex plugin marketplace add VisiCore/vct-cribl-pack-validator
codex plugin add visicore-cribl@visicore-cribl

# Antigravity
agy plugin install https://github.com/VisiCore/vct-cribl-pack-validator
```

---

## Usage

From any Claude Code session:

```text
/visicore-cribl:validate-pack my-pack.crbl
/visicore-cribl:validate-pack /path/to/your-pack.crbl
```

Inside this repo, `/validate-pack` also works.

The skill unpacks the `.crbl`, runs all validation checks, outputs the report, saves it to `./reports/`, and cleans up automatically.

---

## Report Output

Reports are saved to `./reports/<pack_id>-<date>.md` and look like this:

```text
════════════════════════════════════════════
  CRIBL PACK REVIEW REPORT
  Pack: vct-visicore-edge-http-collector-io
  File: example-http-collector.crbl
  Date: 2026-03-05
════════════════════════════════════════════

## Pack Inventory
- Sources: 2 (http-in, file-monitor)
- Pipelines: 3 (parse-http, mask-pii, enrich)
- Routes: 4
- Destinations: 1
- Functions used: Eval, Mask, Regex Extract, Drop

## Passed (8)
...

## Warnings — Non-Blocking (2)
...

## Required Changes — Blocking (1)
- Routing uses __inputId: Route 'to-splunk' filters on a source ID.
  Filter on a field that the source sets, so a rename does not break it.

## Test Coverage
...

════════════════════════════════════════════
  VERDICT: NEEDS CHANGES
════════════════════════════════════════════
```

---

## Repo Structure

```text
vct-cribl-pack-validator/
├── .claude-plugin/        ← marketplace and plugin manifests
├── skills/
│   ├── cribl-pack-standards/  ← Cribl's own rules, with example files
│   ├── validate-pack/         ← review steps, report format, extra checks
│   ├── validate-app/          ← app review
│   ├── visicore-cribl-packs/  ← VisiCore pack rules
│   └── cribl/                 ← generic Cribl guidance
├── CLAUDE.md              ← repo context (no validation logic)
└── README.md              ← this file
```

---

## Contributing

Each rule lives in one place. Cribl's own rules are in
`skills/cribl-pack-standards/`. The report format and every other check are in
`skills/validate-pack/SKILL.md`.

Pull requests welcome for additional validation checks and improvements.

---

## Background

This tool was built to address the bottleneck of manual pack review. Cribl's
pack ecosystem is growing significantly and the manual review process (naming
script + human eyeballs) doesn't scale. This gives reviewers an automated first
pass so human review time is focused on edge cases and judgment calls.

Pairs well with the Cribl platform's March 2026 update introducing global
destination access from packs and pack-to-pack routing.
