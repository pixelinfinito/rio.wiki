[Start](EN-Start) · [English](EN-Profile-Fields-2) · [Português (Brasil)](PT-BR-Profile-Fields-2)

# Profile fields 2

Use these exact keys with the [profile guide](EN-Profiles) or [QA guide](EN-Qa). See [Modules](EN-Modules) for complete schema tables and semantic rules. `*` marks required fields. Commands and keys are intentionally untranslated.

```text
max_defects: integer; default=5; minimum=1
rounds: object; default={"cap":3,"diff_only_after":1}; extra=false
rounds.cap: integer; default=3; minimum=1
rounds.diff_only_after: integer; default=1; minimum=0
always_human: array; default=[]
always_human[]: string
verify: object; extra=false
verify.voters: integer; default=3; minimum=1
verify.quorum: integer; minimum=1
verify.model: string; minLength=1
council: object; extra=false
council.members: array; minItems=1; maxItems=9
council.members[].uses: string *; pattern="^rio/[a-z][a-z0-9-]*(@[0-9]+\\.[0-9]+\\.[0-9]+(-[0-9A-Za-z.-]+)?)?$"
council.members[].provider: string; pattern="^[a-z][a-z0-9-]*$"
council.members[].model: string; minLength=1
council.members[].family: string; pattern="^[a-z][a-z0-9-]*$"
council.members[].self_hosted: boolean
council.max_findings: integer; default=5; minimum=1
council.max_experiments: integer; default=2; minimum=0
council.max_rounds: integer; default=2; minimum=1; maximum=2
council.min_members: integer; default=3; minimum=1
council.timeout: string; default="90s"; pattern="^([0-9]+(\\.[0-9]+)?)(ms|s|m|h|d)$"
council.vendors_allowed: array; default=[]; uniqueItems=true
council.vendors_allowed[]: string
```

---
Rio `0.1.0` · Source `c773cde4e53c931250ee6fd115db2f0f331bb662` · docs `287451a683fe`. Describes this source revision; see availability on Start.
