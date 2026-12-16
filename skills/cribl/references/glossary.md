# Glossary

Use the official [Edge `inputs.yml` schema][schema], [Routes guide][routes],
and [Pack variable plan][variables] for full product behavior.

- **Source / input:** Cribl’s UI calls a collector configuration a Source;
  serialized Pack configuration stores it under `inputs` ([schema][schema]).
- **`metadata.datatype` / `data_type`:** A Source metadata entry named
  `datatype` creates the `datatype` event field; `data_type` is a legacy name,
  not an alias ([schema][schema], [Routes][routes]).

[schema]: https://docs.cribl.io/edge/4.20/inputsyml/
[routes]: https://docs.cribl.io/edge/4.20/routes/
[variables]: https://docs.cribl.io/edge/4.20/pack-config-management-plan/
