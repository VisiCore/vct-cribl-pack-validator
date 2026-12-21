# Naming

| Object | Name | Example |
|---|---|---|
| Pack ID and repository | `vct-visicore-<edge or stream>-<name>` | `vct-visicore-edge-example-io` |
| Source | `vct_in_<name>` | `vct_in_example` |
| Destination | `vct_out_<name>` | `vct_out_example` |
| Pipeline and Route | `vct_<datatype>` | `vct_example` |
| Variable | `vct_<name>` | `vct_index_example` |
| `datatype` value | no prefix | `example` |

Append `-io` to the Pack ID when the Pack includes a Source or Destination.

A Pack for the Cribl Packs Dispensary needs an ID that starts with `cc-`.
Cribl rejects any other community ID. See its
[Pack Review Checklist][standards].

[standards]: https://docs.cribl.io/edge/packs-standards/
