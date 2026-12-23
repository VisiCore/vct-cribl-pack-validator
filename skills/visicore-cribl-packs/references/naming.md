# Naming

| Object | Name |
|---|---|
| Pack ID and repository | `vct-visicore-<edge or stream>-<name>` |
| Source | `vct_in_<name>` |
| Destination | `vct_out_<name>` |
| Pipeline and Route | `vct_<datatype>` |
| Variable | `vct_<name>` |
| `datatype` value | no prefix |

Append `-io` to the Pack ID when the Pack includes a Source or Destination.

A Pack for the Cribl Packs Dispensary needs an ID that starts with `cc-`.
Cribl rejects any other community ID. See its
[Pack Review Checklist][standards].

[standards]: https://docs.cribl.io/edge/packs-standards/
