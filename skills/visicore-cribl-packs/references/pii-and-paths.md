# Identity and Paths

## Identity Fields

**VisiCore decision (deliberate): pass-through by default.** Operators who
must mask set `vct_hash_salt` and enable the group.

**VisiCore addition:** Every pipeline carrying identity must include a
disabled hash group using `C.Mask.sha256` and the Pack variable
`C.vars.vct_hash_salt`. Operators set the salt before enabling the group.
Without a salt, the group redacts the value instead of hashing it.

```text
username == null
  ? username
  : !C.vars.vct_hash_salt
    ? 'REDACTED'
    : C.Mask.sha256(String(username) + C.vars.vct_hash_salt)
```

**VisiCore addition:** Cover direct and nested identity fields, plus identity
patterns inside `eventMessage` and `_raw`, while preserving the rest of each
message. Keep the group disabled by default.

See Cribl’s [Mask expressions][mask] and [Pack variable guidance][variables]
for product details.

## OS Paths

**VisiCore addition:** Bind OS paths to Pack variables with OS-specific
default values. Do not use environment variables for paths. See Cribl’s
[Pack variable guidance][variables] for field binding.

[mask]: https://docs.cribl.io/edge/4.20/expressions-mask/
[variables]: https://docs.cribl.io/edge/4.20/pack-config-management-plan/
