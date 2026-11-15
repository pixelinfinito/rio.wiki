[Home](EN-Start) · [Reference](EN-Reference) · **English** · [Português (Brasil)](PT-BR-Qa-Config-Fields-2)

# QA environment fields 2

Use these exact keys with the [profile guide](EN-Profiles) or [QA guide](EN-Qa). See [Modules](EN-Modules) for complete schema tables and semantic rules. `*` marks required fields. Commands and keys are intentionally untranslated.

```text
rules.ignore_console: array; minItems=0; uniqueItems=true
rules.ignore_console[]: string
evidence: object; extra=false
evidence.video: boolean
evidence.retention_days: integer; minimum=1
seed: object; extra=false
seed.manifest: string; pattern="^(?!/)(?![A-Za-z]:)(?!.*(?:^|/)\\.\\.(?:/|$))(?!.*\\\\).+$"; minLength=1
seed.migrations: array; minItems=0; uniqueItems=true
seed.migrations[]: string
seed.max_size: value; oneOf=[{"type":"integer","minimum":1},{"type":"string","pattern":"^[1-9][0-9]* ?(B|KiB|MiB|GiB)$"}]
seed.fallback_rebuild: boolean
seed.cache_version: value; oneOf=[{"type":"string","minLength":1},{"type":"integer","minimum":0}]
```

---
Written for Rio 0.1.0 · [source 1428a76](https://github.com/pixelinfinito/rio/tree/1428a76f4c6557f404d36b9fd5b4748c7a34250f). Check your version with `rio --version`. Docs `f10f49164ba8`.
