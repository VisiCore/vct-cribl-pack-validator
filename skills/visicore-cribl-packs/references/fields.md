# Fields

| Field | Rule |
|---|---|
| `datatype` | Required. Each Source sets it, and Routes filter on it. |
| `sourcetype` | `sourcetype \|\| datatype`: keep it if set, otherwise copy `datatype`. |
| `index` | A Pack variable, such as `C.vars.vct_index_example`. |
| `metadata.version` | `1.10.0`, the OCSF version, when the Pack adds OCSF fields. |

Some Sources put fields beside `_raw`. Apple Unified Logs does this. End
those Pipelines with a Serialize Function that writes every field into
`_raw` as JSON, then an Eval that removes the top-level copies. Destinations
that send only `_raw` then lose nothing.
