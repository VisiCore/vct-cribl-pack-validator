---
name: visicore-cribl-packs
description: >-
  Use for VisiCore pack rules only. Generic Cribl guidance and official
  documentation links live in the `cribl` skill.
---

# VisiCore Cribl Pack Rules

Use the [generic Cribl skill](../cribl/SKILL.md) for product guidance. This
skill contains only VisiCore pack rules. VisiCore Packs follow Cribl's Pack
Review Checklist except where a rule below states a difference.

## Rules

- **VisiCore difference from Cribl:** Internal Git-deployed Packs use the
  VisiCore ID scheme. Packs for the Cribl Packs Dispensary follow
  [Cribl’s Pack ID rule](https://docs.cribl.io/edge/packs-standards/)
  instead. See [naming](references/naming.md).
- **VisiCore addition:** Internal fields and streamtags use the `vct_`
  prefix. See [naming](references/naming.md).
- **VisiCore addition:** Sources ship disabled and define `metadata.datatype`;
  route them through `__group` with `targetContext: group`. See
  [Sources](references/sources.md) and [routes](references/routes-pipelines.md).
- **VisiCore difference from Cribl:** The final `default` route uses
  `passthru` only. See [routes](references/routes-pipelines.md).
- **VisiCore decision (deliberate):** Identity passes through by default;
  operators who must mask set the salt and enable the disabled hash group.
  See [identity and paths](references/pii-and-paths.md).
- **VisiCore addition:** Bind OS paths to Pack variables with OS-specific
  defaults; do not use environment variables for paths. See
  [identity and paths](references/pii-and-paths.md).
- **VisiCore addition:** Follow the compatibility and release rules in
  [testing](references/testing.md) and [release](references/release.md).

## References

|Reference|Use it for|
|---|---|
|[naming.md](references/naming.md)|ID scheme and field prefixes|
|[sources.md](references/sources.md)|Source defaults and metadata|
|[routes-pipelines.md](references/routes-pipelines.md)|Routing overlay|
|[pii-and-paths.md](references/pii-and-paths.md)|Identity and OS paths|
|[testing.md](references/testing.md)|Checks and compatibility|
|[release.md](references/release.md)|Version and release flow|

## Stop and Ask

- **VisiCore addition:** Ask before using a new organization prefix.
- **VisiCore addition:** Ask before changing which identity data passes
  through or is masked.
- **VisiCore addition:** Require explicit human authorization before writes
  to a VisiCore repository or deployment.
- **VisiCore addition:** Ask before setting a major release version.
