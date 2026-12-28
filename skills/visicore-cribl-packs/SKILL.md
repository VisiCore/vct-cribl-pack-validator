---
name: visicore-cribl-packs
description: >-
  Use for VisiCore pack rules only. Generic Cribl guidance and official
  documentation links live in the `cribl` skill.
---

# VisiCore Cribl Packs

Start a new pack from the
[VisiCore pack template](https://github.com/VisiCore/vct-visicore-pack-template).

Before you build or change a pack, look at how Cribl's newest packs do it. The
[Dispensary catalog](https://packs.cribl.io/api/v1/packs/dispensary) lists every
pack with its `date` and its download path in `Key`. Also check that nobody
already publishes the same pack.

Use the [generic Cribl skill](../cribl/SKILL.md) for product guidance, and
[cribl-pack-standards](../cribl-pack-standards/SKILL.md) for Cribl's rules.
Where a rule below differs from Cribl's, the rule below wins. Check a finished
pack with [validate-pack](../validate-pack/SKILL.md) and the rules below.

In a pack's `AGENTS.md`, write only what is true for that pack alone. Never repeat
a rule from these skills there.

Write a README for a Cribl admin. Cover only what is special about this pack:
its variables, its datatypes, and what its data looks like. Tell people what to do,
and leave out how Cribl itself works, such as menu paths, commits, and queues.

|Reference|Use it for|
|---|---|
|[naming.md](references/naming.md)|Pack, Source, Destination, Pipeline and Route names|
|[routes-pipelines.md](references/routes-pipelines.md)|Routing by `datatype`, and out of the pack|
|[fields.md](references/fields.md)|Fields that every Pipeline sets|
|[samples.md](references/samples.md)|Sample events|
|[testing.md](references/testing.md)|Repository checks|
|[release.md](references/release.md)|Version and release flow|
