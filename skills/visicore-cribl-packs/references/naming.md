# Naming

| Object | Name |
| --- | --- |
| Pack ID and repository | `vct-visicore-<edge or stream>-<name>` |
| App ID and repository | `vct-visicore-<name>` |
| Source | `_vct_in_<name>` |
| Destination | `_vct_out_<name>` |
| Pipeline ID and Route ID | `vct_<name>`, the same for both |
| Route name | Words with spaces, such as `macOS Unified Logs` |
| Variable that people may change | `vct_<name>` |
| Variable that people leave alone | `_vct_<name>` |
| Internal field of the Pack's own | `__vct_<name>` |
| `datatype` value | no prefix |

Append `-io` to the Pack ID when the Pack includes a Source or Destination.

The `_` in front of a Source or Destination marks an original. People clone
it, name the clone without the `_`, and change only the clone. An upgrade then
updates the originals and keeps the clones.

Only the Cribl HTTP and Cribl TCP Destinations [send on][internal] fields that
start with `__`. `datatype` has no `__`, because people may want to send it to
other Destinations too.

[internal]: https://docs.cribl.io/stream/destinations-cribl-http/
