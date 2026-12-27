# Routing

Each Source adds a `datatype` field to its events through its `metadata`
setting. Its value comes from a Pack variable. Routes compare the field with
that variable and send events to `output: __group` with
`targetContext: group`.

Ship every Source and every Collector schedule turned off.

A Pack with Sources has no Destination. Users add a Route in their Worker Group
that sends the Pack's events to their own. Copy those steps from the Deployment
section of the [template's README][readme].

That Route filters on `__srcPack=='<pack_id>'`. Cribl sets this internal field to
the ID of the Pack that an event came from, also for metrics and cloned
Collectors. It exists since Cribl 4.17.0, the first version that sends a Pack's
events to the Worker Group's Routes, so set `minLogStreamVersion` to at least
that. Tested on 4.17.0 to 4.21.2 for Stream, and 4.21.2 for Edge. Cribl's docs
don't mention the field, so test the Route again on each new minor version.

[readme]: https://github.com/VisiCore/vct-visicore-pack-template/blob/main/README.md
