# Routing

Each Source adds a `datatype` field to its events through its `metadata`
setting. Its value comes from a Pack variable. Routes compare the field with
that variable and send events to `output: __group` with
`targetContext: group`. See Cribl's [Pack Review Checklist][checklist]
for Route and Pipeline requirements.

Cribl can lose events that leave a Pack this way while the Destination is down.
In the README, tell users to turn on a [persistent queue][queue] in their
Destination and to set its **Mode** to **Always On**.

[checklist]: https://docs.cribl.io/edge/packs-standards/
[queue]: https://docs.cribl.io/edge/persistent-queues-destinations/
