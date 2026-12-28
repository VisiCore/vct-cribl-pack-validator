# Routing

Each Source adds a `datatype` field to its events through its `metadata`
setting. Its value comes from a Pack variable. Routes compare the field with
that variable and send events to `output: __group` with
`targetContext: group`.

Ship every Source and every Collector schedule turned off. The README tells
people to clone the Sources they need and turn on the clones. A clone keeps its
fields, so the Pack's Routes still match, whatever its name is.

In a long list of Routes, group the ones for the same product.

A Pack with Sources has no Destination. Users route its events to their own by
`datatype` or by `__packsource`. The README gives both values.

Set `minLogStreamVersion` to at least the version that every feature needs:

| Feature | Needs Cribl |
| --- | --- |
| Sending events to the Worker Group's Routes | 4.17.0 |
| Apple Unified Logs Source | 4.18.0 |

Add a row when you use a feature that needs a newer version.
