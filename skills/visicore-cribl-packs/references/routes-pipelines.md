# Routing Overlay

**VisiCore addition:** Sources set `metadata.datatype`; route filters use the
resulting `datatype` event field.

**VisiCore addition:** Send datatype routes to `output: __group` with
`targetContext: group`.

**VisiCore difference from Cribl:** The final route with `id: default` must
use `pipeline: passthru`. Follow Cribl’s [Pack Review Checklist][checklist]
for generic Route/Pipeline requirements.

[checklist]: https://docs.cribl.io/stream/packs-standards/
