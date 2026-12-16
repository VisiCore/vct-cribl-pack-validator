# Source Configuration

Cribl's UI calls these **Sources**. Pack files store them under `inputs`.
These snippets target Cribl Edge and Stream 4.20.4. Comments identify the
pack-required fields and settings to replace for each use case.

## Apple Unified Logs

```yaml
inputs:
  in_apple_unified_logs: # Required: unique input ID within this pack.
    type: apple_unified_logs # Required: Apple Unified Logs Source type.
    disabled: true # Required: every Source ships disabled.
    # Replace with the indexed predicate to collect.
    predicate: 'subsystem == "com.apple.network"'
    # Start at new entries; do not use lastEntry.
    readMode: newest # Required Apple Unified Logs mode.
    metadata: # Required: add the pack datatype to every event.
      - name: datatype # Required metadata field name.
        value: "'macos_unified_logs'" # Required JavaScript string expression.
    description: "Apple Unified Logs example" # Describe the Source's purpose.
    sendToRoutes: true # Required: send through the pack's routing table.
    streamtags: [] # Add pack streamtags when needed.
```

Cribl documents the [Apple Unified Logs Source](https://docs.cribl.io/edge/4.20/sources-apple-unified-logs/)
and the [Edge inputs schema](https://docs.cribl.io/edge/4.20/inputsyml/).

## macOS File Monitor

```yaml
inputs:
  in_example_file_monitor: # Required: unique input ID within this pack.
    type: file # Required: File Monitor Source type.
    disabled: true # Required: every Source ships disabled.
    mode: manual # Required for File Monitor on macOS.
    path: /Library/Logs # Set a macOS OS-default path; see path binding below.
    depth: 0 # Required: keep discovery at the selected directory level.
    filenames: # Required: explicitly allow only intended files.
      - /Library/Logs/example.log # Replace with the pack's target file pattern.
    tailOnly: true # Required: read new entries at the end of existing files.
    interval: 10 # Set the discovery interval in seconds.
    metadata: # Required: add the pack datatype to every event.
      - name: datatype # Required metadata field name.
        value: "'macos:example:log'" # Required JavaScript string expression.
    description: "macOS File Monitor example" # Describe the Source's purpose.
    sendToRoutes: true # Required: send through the pack's routing table.
    streamtags: [] # Add pack streamtags when needed.
```

When Cribl supports a Pack variable binding for the path field, bind the field
to a Pack variable whose default is the hard-coded macOS path. Otherwise, keep
the literal OS path and document that default in the pack README. Do not use an
environment variable for a path.

Cribl documents the [File Monitor Source](https://docs.cribl.io/edge/4.20/sources-file-monitor/)
and its [inputs schema](https://docs.cribl.io/edge/4.20/inputsyml/).

## Exec

```yaml
inputs:
  in_example_exec: # Required: unique input ID within this pack.
    type: exec # Required: Exec Source type.
    disabled: true # Required: every Source ships disabled.
    command: /usr/bin/uptime # Required: use a reviewed, platform-valid command.
    scheduleType: interval # Required: choose interval or cronSchedule.
    interval: 60 # Required when scheduleType is interval; seconds between runs.
    retries: 1 # Set retry behavior for a failing command.
    metadata: # Required: add the pack datatype to every event.
      - name: datatype # Required metadata field name.
        value: "'macos:host:uptime'" # Required JavaScript string expression.
    description: "Host uptime example" # Describe the Source's purpose.
    sendToRoutes: true # Required: send through the pack's routing table.
    streamtags: [] # Add pack streamtags when needed.
```

Exec can run host commands. Review its command, permissions, schedule, and
output before enabling it. Cribl documents the [Exec Source](https://docs.cribl.io/edge/4.20/sources-exec/)
and the [Edge inputs schema](https://docs.cribl.io/edge/4.20/inputsyml/).
