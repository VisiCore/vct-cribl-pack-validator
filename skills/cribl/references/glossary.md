# Glossary

**Source / input:** Cribl's UI calls a collector a Source. Pack configuration
stores it in `inputs` and identifies it by an input ID.

**`datatype` / `data_type`:** The Source metadata key is `datatype`. The Cribl
pack field is not named `data_type`.

**Pack variable / environment variable / secret:** A Pack variable is owned by
the Pack. An environment variable belongs to the host or process. A secret
holds sensitive authentication material.

**Edge / Stream:** Edge collects data on nodes. Stream processes and routes
data in a centralized deployment.

**Pack / app:** A Pack bundles Cribl configuration for reuse. A Claude Code
plugin is a separate wrapper that distributes these skills.
