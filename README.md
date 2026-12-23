# VCT Cribl Pack Validator

AI-powered Cribl pack review and validation using Claude Code. Point it at a `.crbl` file, get a structured review report back.

The repo ships one Claude Code plugin, `visicore-cribl`, with these skills:

- `validate-pack` — the pack review below
- `validate-app` — app review against Cribl's guides
- `visicore-cribl-packs` — VisiCore pack rules (naming, routing, releases, testing)
- `cribl` — generic Cribl guidance and official documentation links

The plugin version is in `.claude-plugin/plugin.json`.

---

## What It Does

Validates Cribl packs against the official pack standards published by Cribl:

- [Cribl Stream pack standards](https://docs.cribl.io/stream/packs-standards/)
- [Cribl Edge pack standards](https://docs.cribl.io/edge/packs-standards/)

Coverage areas:

- **Naming & ID conventions** — pack IDs, pipeline names, route names
- **Routing configuration** — filters, `__group` output
- **Source & destination review** — hardcoded paths, duplicate destinations
- **Pipeline & function audit** — ordering, redundancy, risky logic
- **PII & security check** — fake values in sample events, credential hygiene
- **Test coverage gap analysis** — what tests exist and what's missing

---

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- A Cribl `.crbl` pack file to validate

---

## Installation

Clone the repo:

```bash
git clone https://github.com/VisiCore/vct-cribl-pack-validator
cd vct-cribl-pack-validator
```

To use the skills from **any directory**, add the marketplace and plugin to your Claude Code settings (`~/.claude/settings.json`, or a repo's `.claude/settings.json`):

```json
{
  "extraKnownMarketplaces": {
    "visicore-cribl": {
      "source": { "source": "github", "repo": "VisiCore/vct-cribl-pack-validator" }
    }
  },
  "enabledPlugins": { "visicore-cribl@visicore-cribl": true }
}
```

Or install it once per user: `claude plugin install visicore-cribl@visicore-cribl`.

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

## Pack Standards Enforced

| Standard | Rule |
|---|---|
| Pack ID | Unique, lowercase, with hyphens |
| Pipeline naming | Never `main` — always descriptive |
| Routing | Output `__group`; never filter on a hardcoded `__inputId` |
| Destinations | Prefer global destinations (post March 2026) |
| File paths | Changeable through a variable, with a working default |
| PII | None in sample events; use obviously fake values in the same format, or public samples as-is |

---

## Repo Structure

```text
vct-cribl-pack-validator/
├── .claude-plugin/        ← marketplace and plugin manifests
├── skills/
│   ├── validate-pack/
│   │   └── SKILL.md   ← validation checks (single source of truth)
│   ├── validate-app/          ← app review
│   ├── visicore-cribl-packs/  ← VisiCore pack rules
│   └── cribl/                 ← generic Cribl guidance
├── CLAUDE.md              ← repo context (no validation logic)
└── README.md              ← this file
```

---

## Contributing

All validation logic lives in a single file:
`skills/validate-pack/SKILL.md`. Update checks, report format, or
standards there — no duplication to keep in sync.

Pull requests welcome for additional validation checks and improvements.

---

## Background

This tool was built to address the bottleneck of manual pack review. Cribl's
pack ecosystem is growing significantly and the manual review process (naming
script + human eyeballs) doesn't scale. This gives reviewers an automated first
pass so human review time is focused on edge cases and judgment calls.

Pairs well with the Cribl platform's March 2026 update introducing global
destination access from packs and pack-to-pack routing.
