# Norms in Cribl's Own Packs

Cribl's standards page doesn't state most of these. We assume they are norms,
because Cribl's own packs do them. We counted them in December 2026, in 27 packs
that ship Sources.

| Norm | Found in |
| --- | --- |
| Every Source sets the hidden field `__packsource` to `'<pack_id>.<source>'`, such as `'cribl-wiz-rest-io.auditlog'` | 25 of 27 packs |
| Routes filter on `__packsource` | 63 of 63 Routes in those 25 packs |
| Every Collector has retry rules and an Event Breaker ruleset | 68 of 68 Collectors |
| The pack ships that Event Breaker ruleset | 63 of 68 Collectors |
| A Collector runs once at a time and is skippable | 63 of 68 Collectors |
| A Collector tracks state | 56 of 68 Collectors |
| Sources and schedules are off | 78 of 87 Sources |
| A Source ID starts with `in_` | 77 of 87 Sources |
| Every Pipeline starts with a Comment | 106 of 109 Pipelines |
| The Splunk index is a pack variable | 22 of 27 packs |
| `minLogStreamVersion` is 4.17.0 or later | 21 of 27 packs |
| The README names `__packsource` as the field to route on | 22 of 27 packs |
| No Destination in the pack | 20 of 27 packs |

Count again before you add a norm or drop one. The packs are in the
[criblpacks organization][criblpacks] and the
[Dispensary catalog][catalog].

[catalog]: https://packs.cribl.io/api/v1/packs/dispensary
[criblpacks]: https://github.com/criblpacks
