[Home](EN-Start) · [Reference](EN-Reference) · **English** · [Português (Brasil)](PT-BR-Qa-Seed-Fields-1)

# Seed fields 1

Use these exact keys with the [profile guide](EN-Profiles) or [QA guide](EN-Qa). See [Modules](EN-Modules) for complete schema tables and semantic rules. `*` marks required fields. Commands and keys are intentionally untranslated.

```text
version: value *; const=1
datastores: array *; minItems=0
datastores[].name: string *; pattern="^[a-z][a-z0-9-]*$"
datastores[].kind: enum *; enum=["sqlite","postgres","mysql","redis","files","custom"]
datastores[].connection_env: string; pattern="^[A-Za-z_][A-Za-z0-9_]*$"
datastores[].start: string; minLength=1
datastores[].ready: string; minLength=1
datastores[].capture: string; minLength=1
datastores[].restore: string; minLength=1
steps: array *; minItems=0
steps[].command: string; minLength=1
steps[].file: string; pattern="^(?!/)(?![A-Za-z]:)(?!.*(?:^|/)\\.\\.(?:/|$))(?!.*\\\\).+$"; minLength=1
steps[].applies_to: array *; minItems=1; uniqueItems=true
steps[].applies_to[]: string
users: array *; minItems=0
users[].persona: string *; pattern="^[a-z][a-z0-9-]*$"
users[].apply: string *; minLength=1
paths: array *; minItems=0; uniqueItems=true
paths[]: string
```

---
Written for Rio 0.1.0 · [source 1428a76](https://github.com/pixelinfinito/rio/tree/1428a76f4c6557f404d36b9fd5b4748c7a34250f). Check your version with `rio --version`. Docs `f10f49164ba8`.
