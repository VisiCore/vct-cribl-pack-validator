# Source Overlay

**VisiCore addition:** Every Source ships with `disabled: true` and sets a
`metadata` entry named `datatype`.

## Apple Unified Logs

**VisiCore addition:** Leave `readMode` unset. Cribl's default, "From last
entry", reads only new events, so enabling a Source does not backfill the log
store. See Cribl's [Apple Unified Logs Source][apple] documentation.

```yaml
# Other supported fields:
# https://docs.cribl.io/edge/4.20/sources-apple-unified-logs/
# https://docs.cribl.io/edge/4.20/inputsyml/
inputs:
  in_macos_unified_logs:
    type: apple_unified_logs
    disabled: true
    metadata:
      - name: datatype
        value: "'macos_unified_logs'"
```

## macOS File Monitor

**VisiCore addition:** Use `mode: manual`, `depth: 0`, `tailOnly: true`, and
an explicit `filenames` allowlist.

**VisiCore addition:** Bind `path` and `filenames` to Pack variables with
macOS defaults. Do not use environment variables for paths. Follow Cribl’s
[Pack variable guidance][variables] for field binding.

```yaml
# Other supported fields:
# https://docs.cribl.io/edge/4.20/sources-file-monitor/
# https://docs.cribl.io/edge/4.20/inputsyml/
# Pack variable binding:
# https://docs.cribl.io/edge/4.20/pack-config-management-plan/
inputs:
  in_example_file_monitor:
    type: file
    disabled: true
    mode: manual
    path: /Library/Logs
    __template_path: macos_logs_path
    depth: 0
    filenames:
      - /Library/Logs/example.log
    __template_filenames: macos_logs_allowlist
    tailOnly: true
    metadata:
      - name: datatype
        value: "'macos_example_log'"
```

**VisiCore addition:** Define `macos_logs_path` and `macos_logs_allowlist` as
Pack variables with macOS defaults.

[apple]: https://docs.cribl.io/edge/4.20/sources-apple-unified-logs/
[variables]: https://docs.cribl.io/edge/4.20/pack-config-management-plan/
