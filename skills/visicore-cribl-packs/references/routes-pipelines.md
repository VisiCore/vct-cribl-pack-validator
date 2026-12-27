# Routing

Each Source adds a `datatype` field to its events through its `metadata`
setting. Its value comes from a Pack variable. Routes compare the field with
that variable and send events to `output: __group` with
`targetContext: group`.

Ship every Source and every Collector schedule turned off.

A Pack with Sources has no Destination. Its README gives the filter that catches
the Pack's events, as in the [template's README][readme]:
`__packsource=='<pack_id>'`.

Every Source sets this hidden field to the Pack ID from `package.json`. Cribl's
own Packs set the same field. It stays the same when someone installs the Pack
under another name, while Cribl's built-in `__srcPack` changes with that name.

Sending events to the Worker Group's Routes needs Cribl 4.17.0, so set
`minLogStreamVersion` to at least that.

[readme]: https://github.com/VisiCore/vct-visicore-pack-template/blob/main/README.md
