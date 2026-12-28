# Fields

| Field | Rule |
| --- | --- |
| `datatype` | Required, and VisiCore's own. A pack variable that Sources set and Routes filter on. |
| `__packsource` | Required, and a [norm in Cribl's packs](../../cribl/references/pack-norms.md). Always the text `'<pack_id>.<source>'`, written directly. |
| `sourcetype` | Splunk only, off by default. Always set from `datatype`, never from `__packsource`. To override it, change the `datatype` variable. |
| `index` | Splunk only, off by default. A pack variable. |
| OCSF fields | Optional, off by default. `metadata.version` holds the OCSF version, because OCSF requires that name. |

Control everything optional with a variable, `vct_enable_<name>`, that is
`false` by default. Never tell people to remove or edit a part of the pack. Put
notes for pack authors in these rules, never in a file that ships.

Add all OCSF fields in one Eval Function with the filter
`C.vars.vct_enable_ocsf_fields`. That variable is `false` by default.

Keep the OCSF version in one pack variable, `_vct_ocsf_metadata_version`. Every
Pipeline that adds OCSF fields sets `metadata.version` from it. The `_` tells
people to leave a variable as it is. They can change any variable that starts
with `vct_`.

Write the `__packsource` value directly in the Source, and in each filter that
reads it: `__packsource=='<pack_id>.<source>'`. Don't make a variable for it. If a
pack needs one anyway, its name starts with `__`, like the field:
`__packsource_<source>`.

A pack may filter its Routes on `__packsource` instead of `datatype`, as The Mac
Pack does. It then sets `datatype` only for data that has a real Splunk
`sourcetype`.

Use the `sourcetype` names of the vendor's Splunk add-on as `datatype` values,
such as `dynatrace:problem` and `dynatrace:metrics_v2`. Do this also when the data
doesn't go to Splunk. Look the names up in the add-on's `inputs.conf`,
`props.conf`, and code. Make up a name only for data that the add-on doesn't
collect, in the same style: `<vendor>:<data>`.

Name the variables `vct_datatype_<name>` and `vct_index_<name>`. When people
change a `datatype` variable, the Routes and `sourcetype` follow.

Leave destination-specific formatting off by default. For Splunk, use one Eval
Function that sets `sourcetype` and `index`, with the filter
`C.vars.vct_enable_splunk_fields`. That variable is `false` by default.

Some Sources put data fields beside `_raw`. `_time`, `datatype`, `host`,
`source`, and the Splunk fields don't count. End those Pipelines with a
Serialize Function that writes every field into `_raw` as JSON, then an Eval
that removes the top-level copies. Destinations that send only `_raw` then lose
nothing. Events without `_raw` don't need this: Splunk HEC then
[sends every field as JSON][hec].

[hec]: https://docs.cribl.io/stream/destinations-splunk-hec/#event-format
