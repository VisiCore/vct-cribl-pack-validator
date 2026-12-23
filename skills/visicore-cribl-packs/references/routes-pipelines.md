# Routing

Each Source adds a `datatype` field to its events through its `metadata`
setting. Its value comes from a Pack variable. Routes compare the field with
that variable and send events to `output: __group` with
`targetContext: group`. See Cribl's [Pack Review Checklist][checklist]
for Route and Pipeline requirements.

[checklist]: https://docs.cribl.io/edge/packs-standards/
