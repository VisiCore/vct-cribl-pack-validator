# Routing

Each Source adds a `datatype` field to its events through its `metadata`
setting. Its value comes from a Pack variable. Routes compare the field with
that variable and send events to `output: __group` with
`targetContext: group`. See Cribl's [Pack Review Checklist][checklist]
for Route and Pipeline requirements.

Leave Destinations out of a Pack unless it needs one. Each user has their own.

Start every Pipeline with a Comment Function that sums up the whole Pipeline.
When a Pipeline or Route table is long, put related items in groups and start
each Function group with a Comment. A handful of items needs no groups.

Cribl can lose events that leave a Pack this way while the Destination is down.
In the README, tell users to turn on a [persistent queue][queue] in their
Destination and to set its **Mode** to **Always On**.

[checklist]: https://docs.cribl.io/edge/packs-standards/
[queue]: https://docs.cribl.io/edge/persistent-queues-destinations/
