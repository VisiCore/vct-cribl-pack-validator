# PII and Paths

## Identity Fields

User identity fields may pass through a Source pipeline only when every
pipeline that carries them includes a **disabled hash group**. Use
`C.Mask.sha256` over the identity value plus the Pack variable
`vct_hash_salt`:

```text
C.Mask.sha256(username + C.vars.vct_hash_salt)
```

The disabled group must cover direct and nested user-name fields. It must also
include patterns that find and hash user names inside `eventMessage` and
`_raw`, while preserving the rest of each message. Keep the group disabled.
This is a deliberate operator decision: identity passes through by default,
and operators who must mask it set `vct_hash_salt` and enable the group.
Any change to which identity data may pass through requires a new PII decision.

Mask or suppress other personal data before it reaches a Destination. Keep
credentials and API keys out of expressions and configuration values. Cribl
documents [Mask expressions](https://docs.cribl.io/stream/expressions-mask/).

## OS Paths

Use a Pack variable binding with a hard-coded OS-default value when Cribl
supports variable binding in the field. If the field cannot bind a Pack
variable, keep a literal OS-default path and document it in the pack README.
Do not use environment variables for paths.

Use Cribl's Pack-local variable scope for values owned by the Pack. `C.vars`
references Pack-local variables in JavaScript-enabled fields; use Cribl's
field-binding control for fields that do not evaluate JavaScript. Cribl's
[Pack variable guidance](https://docs.cribl.io/edge/pack-config-management-plan/)
explains binding and runtime values.
