# Pack Naming

## Build an ID

Use this order to map an owner's request to a pack ID:

|Input|ID component|
|---|---|
|VisiCore owns the pack|`visicore`|
|Community pack without an owning vendor|`cc`|
|Third-party owner has a single-word name|That lowercase owner name|
|Third-party owner needs a new or multi-word prefix|Stop and ask for the prefix|
|Product area is Cribl Edge|`edge`|
|Product area is Cribl Stream|`stream`|
|Pack ships at least one Source or Destination|Add the `-io` suffix|
|Internal VisiCore streamtag or field|`vct` may be used inside the pack|

Join the parts as `<org>-<edge|stream>-<name>`, using lowercase letters and
hyphens. Append `-io` when the pack ships Sources or Destinations.

Examples:

|Pack contents and owner|Pack ID|
|---|---|
|VisiCore Edge pack with a Source|`visicore-edge-example-io`|
|Community Stream pack without Sources or Destinations|`cc-stream-example`|
|Third-party `acme` Edge pack with a Destination|`acme-edge-example-io`|

`vct` is reserved for content inside a pack, such as a `vct_` streamtag or
internal field. It is never the pack prefix.
