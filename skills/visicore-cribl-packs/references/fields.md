# Fields

| Field | Rule |
| --- | --- |
| `datatype` | Required, and VisiCore's own. A Pack variable that Sources set and Routes filter on. |
| `__packsource` | Required, and a [norm in Cribl's Packs](../../cribl/references/pack-norms.md). Fixed text, `'<pack_id>.<source>'`, that every Source sets. |
| `sourcetype` | Splunk only, off by default. `sourcetype` = `datatype` by default; to override it, change the `datatype` variable. |
| `index` | Splunk only, off by default. A Pack variable. |
| `metadata.version` | The OCSF version, when the Pack adds OCSF fields. |

Name a `datatype` like a Splunk `sourcetype`: `<vendor>:<data>`, such as
`dynatrace:problems`. This gives users familiar names, and the Pack still works
the same for every Destination.

Name the variables `vct_datatype_<name>` and `vct_index_<name>`. When people
change a `datatype` variable, the Routes and `sourcetype` follow.

Leave destination-specific formatting off by default. For Splunk, use one Eval
Function that sets `sourcetype` and `index`, with the filter
`C.vars.vct_enable_splunk_fields`. That variable is `false` by default.

Some Sources put data fields beside `_raw`. `_time`, `datatype`, `host`,
`source`, and the Splunk fields don't count. End those Pipelines with a Serialize Function that writes every field into
`_raw` as JSON, then an Eval that removes the top-level copies. Destinations
that send only `_raw` then lose nothing. Events without `_raw` don't need this:
Splunk HEC then [sends every field as JSON][hec].

[hec]: https://docs.cribl.io/stream/destinations-splunk-hec/#event-format
