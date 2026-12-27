# Routing

Each Source adds a `datatype` field to its events through its `metadata`
setting. Its value comes from a Pack variable. Routes compare the field with
that variable and send events to `output: __group` with
`targetContext: group`.

Ship every Source and every Collector schedule turned off.

Never ship a Destination in a published Pack. Users set up their own after they
install the Pack, and Cribl's own recent Packs work the same way. Copy the text
that explains this, and how to keep events while a Destination is down, from the
Deployment section of the [template's README][readme].

[readme]: https://github.com/VisiCore/vct-visicore-pack-template/blob/main/README.md
