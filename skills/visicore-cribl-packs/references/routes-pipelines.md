# Routing

Each Source adds a `datatype` field to its events through its `metadata`
setting. Its value comes from a Pack variable. Routes compare the field with
that variable and send events to `output: __group` with
`targetContext: group`.

Ship every Source and every Collector schedule turned off.

Never ship a Destination in a published Pack. Users set up their own after they
install the Pack, and Cribl's own recent Packs work the same way. Say so in the
README's Deployment section. For Edge, write Fleet instead of Worker Group:

> The Pack includes Collectors but no Destination. Its events go to your Worker
> Group's Routes, so one of those must send them to your Destination. Don't also
> select the Pack as a Pipeline in a Worker Group Route: its events would be
> processed twice.

Cribl can lose events that leave a Pack this way while the Destination is down.
In the README, tell users to turn on a [persistent queue][queue] in their
Destination and to set its **Mode** to **Always On**.

[queue]: https://docs.cribl.io/edge/persistent-queues-destinations/
