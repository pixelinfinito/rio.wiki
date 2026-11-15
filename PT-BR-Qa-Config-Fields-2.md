[Início](PT-BR-Start) · [Referência](PT-BR-Reference) · [English](EN-Qa-Config-Fields-2) · **Português (Brasil)**

# Campos do ambiente QA 2

Use estas chaves exatas com o [guia de perfis](PT-BR-Profiles) ou [guia QA](PT-BR-Qa). Veja [Módulos](PT-BR-Modules) para tabelas completas e regras semânticas. `*` marca campos obrigatórios. Comandos e chaves preservam a grafia original.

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
Documentação para Rio 0.1.0 · [código 1428a76](https://github.com/pixelinfinito/rio/tree/1428a76f4c6557f404d36b9fd5b4748c7a34250f). Confira sua versão com `rio --version`. Docs `f10f49164ba8`.
