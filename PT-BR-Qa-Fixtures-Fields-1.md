[Início](PT-BR-Start) · [Referência](PT-BR-Reference) · [English](EN-Qa-Fixtures-Fields-1) · **Português (Brasil)**

# Campos de fixtures 1

Use estas chaves exatas com o [guia de perfis](PT-BR-Profiles) ou [guia QA](PT-BR-Qa). Veja [Módulos](PT-BR-Modules) para tabelas completas e regras semânticas. `*` marca campos obrigatórios. Comandos e chaves preservam a grafia original.

```text
version: value *; const=1
files: array; minItems=0
files[].name: string *; pattern="^[a-z][a-z0-9-]*$"
files[].path: string; pattern="^\\.rio/qa/fixtures/files/(?!.*(?:^|/)\\.\\.(?:/|$))[^\\\\]+$"
files[].generate: object; extra=false
files[].generate.kind: enum *; enum=["image","pdf","csv","json","text","binary"]
files[].generate.size: integer; minimum=1
files[].generate.width: integer; minimum=1
files[].generate.height: integer; minimum=1
files[].generate.rows: integer; minimum=1
services: array; minItems=0
services[].name: string *; pattern="^[a-z][a-z0-9-]*$"
services[].kind: enum *; enum=["http-mock","smtp-capture","sms-capture","webhook-sink","oauth-provider","s3","custom"]
services[].env: object *
services[].claims: array; minItems=0; uniqueItems=true
services[].claims[]: string
services[].recordings: string; pattern="^(?!/)(?![A-Za-z]:)(?!.*(?:^|/)\\.\\.(?:/|$))(?!.*\\\\).+$"; minLength=1
services[].behaviors: array; minItems=0; uniqueItems=true
services[].behaviors[]: string
services[].default_behavior: string; pattern="^[a-z][a-z0-9-]*$"
services[].start: string; minLength=1
services[].ready: string; minLength=1
capture: object; extra=false
capture.mail: boolean
capture.sms: boolean
capture.webhooks: boolean
defaults: object; extra=false
defaults.time: string; format="date-time"
defaults.timezone: string; minLength=1
defaults.locale: string; minLength=1
defaults.geolocation: object; extra=false
defaults.geolocation.latitude: number *; minimum=-90; maximum=90
defaults.geolocation.longitude: number *; minimum=-180; maximum=180
defaults.geolocation.accuracy: number; minimum=0
defaults.network: enum; enum=["online","slow-3g","offline"]
```

---
Documentação para Rio 0.1.0 · [código 1428a76](https://github.com/pixelinfinito/rio/tree/1428a76f4c6557f404d36b9fd5b4748c7a34250f). Confira sua versão com `rio --version`. Docs `f10f49164ba8`.
