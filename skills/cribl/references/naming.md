# Pack Naming

## Build an ID

Use this order to map an owner's request to a pack ID:

|Input|ID component|
|---|---|
|VisiCore owns the pack|`visicore`|
|Community pack without an owning vendor|`cc`|
|Third-party single-word owner|Valid shape; prefix needs approval|
|Third-party owner needs a multi-word prefix|Stop and ask for an accepted prefix|
|Product area is Cribl Edge|`edge`|
|Product area is Cribl Stream|`stream`|
|Pack ships at least one Source or Destination|Add the `-io` suffix|
|Internal VisiCore streamtag or field|`vct` may be used inside the pack|

Join the parts as `<org>-<edge|stream>-<name>`, using lowercase letters and
hyphens. Append `-io` when the pack ships Sources or Destinations. A
third-party single-word org is a valid candidate under this schema, but still
counts as a new prefix and needs approval before use.

Examples:

|Pack contents and owner|Pack ID|
|---|---|
|VisiCore Edge pack with a Source|`visicore-edge-example-io`|
|Community Stream pack without Sources or Destinations|`cc-stream-example`|
|Approved third-party `acme` Edge pack with a Destination|`acme-edge-example-io`|

`vct` is reserved for content inside a pack, such as a `vct_` streamtag or
internal field. It is never the pack prefix.
