# Routing

Each Source adds a `datatype` field to its events through its `metadata`
setting. Routes filter on that field and send events to `output: __group`
with `targetContext: group`. See Cribl's [Pack Review Checklist][checklist]
for Route and Pipeline requirements.

[checklist]: https://docs.cribl.io/edge/packs-standards/
