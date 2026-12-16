# Datatype Routes and Pipelines

## Source Metadata

Each Source adds a `metadata` entry named `datatype`. The value is a Cribl
JavaScript expression returning the datatype string:

```yaml
metadata:
  - name: datatype
    value: "'macos:unified_log'"
```

## Route and Pipeline Pairs

Create one route and one pipeline for each datatype. Give each pair the same
name and route events with the datatype filter. The route sends to `__group`
with `targetContext: group`.

```yaml
routes:
  - id: macos-unified-log
    name: macos-unified-log
    final: false
    disabled: false
    filter: "datatype=='macos:unified_log'"
    pipeline: macos-unified-log
    output: __group
    targetContext: group
  - id: default
    name: default
    final: true
    disabled: false
    filter: true
    pipeline: passthru
    output: __group
    targetContext: group
```

The `default` route is the only enabled route with a `true` filter. It is the
final route, has `id: default`, and uses the `passthru` pipeline. Each
datatype-specific route and its matching pipeline must be enabled together.

Keep the datapath explicit: add a new datatype only when its Source metadata,
route, and pipeline are all present. Do not rely on Source IDs or input IDs in
route filters.
