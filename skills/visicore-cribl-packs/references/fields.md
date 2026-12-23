# Fields

| Field | Rule |
|---|---|
| `datatype` | Required. A Pack variable that Sources set and Routes filter on. |
| `sourcetype` | Splunk only, off by default. A copy of `datatype`. |
| `index` | Splunk only, off by default. A Pack variable. |
| `metadata.version` | The OCSF version, when the Pack adds OCSF fields. |

Name the variables `vct_datatype_<name>` and `vct_index_<name>`. To use another
name for their events, people change the `datatype` variable, not `sourcetype`.

Keep anything that serves one Destination off by default. For Splunk, use one
Eval Function that sets `sourcetype` and `index`, with the filter
`C.vars.vct_enable_splunk_fields`. That variable is `false` by default.

Some Sources put fields beside `_raw`. Apple Unified Logs does this. End
those Pipelines with a Serialize Function that writes every field into
`_raw` as JSON, then an Eval that removes the top-level copies. Destinations
that send only `_raw` then lose nothing.
