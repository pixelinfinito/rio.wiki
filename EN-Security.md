[Home](EN-Start) · [Guides](EN-Guides) · **English** · [Português (Brasil)](PT-BR-Security)

# Review security with evidence

## Outcome

Assess relevant security controls and understand which catalog items were actually examined.

## Prerequisites

Hosted AI setup for the security agent; local secret scanning is available separately. The security profile also enables council placeholders, which need vendor opt-in to run. Evidence may reach configured providers.

## Steps

```sh
rio profile show rio/security
rio review --profile rio/security
```

The `rio/security` step is disabled in `rio/base`. Its built-in security profile uses thorough posture and `asvs-5.0`; the step also supports `owasp-top10-2025`. These are catalog IDs, not arbitrary file paths. When customizing a profile's steps, preserve every desired step and verification dependency.

Read the security section's assessed, unassessed and not-applicable catalog items. A trace explains source, intermediate steps and sink; missing protection is not automatically a reproduced exploit. Severity and evidence answer different questions.

## Expected results

Security has its own evidence/presentation pool. `with.fail_on` on the security step defaults to plausible-or-stronger new/worsened security findings. Either that policy or general failure policy can fail a finding before presentation caps. Plausible entries remain risks for human judgment; a scan is not certification.

Owner guidance is considered with evidence, but cannot enable tools or bypass budgets/policy. Unassessed items explain budget/evidence/tool limitations and must not be presented as a passed security review. Fork PR security analysis is static-only.

## Troubleshooting

Check profile enablement, model route, catalog ID and verification dependencies. Missing vendors affect council separately from the security agent. Pending acceptance gates remain pending even when implementation/tests exist. Do not replace unassessed controls with claims of coverage.

## Next steps

[Understand council](EN-Council), [adjust policy](EN-Profiles), or [inspect results](EN-Results).

## Screenshots

![Read the trace and council evidence together.](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/team-p1-security-council.png)

Read the trace and council evidence together. Demo data · actual Rio renderer · [Text transcript](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/team-p1-security-council.txt).

---
Written for Rio 0.1.0 · [source 1428a76](https://github.com/pixelinfinito/rio/tree/1428a76f4c6557f404d36b9fd5b4748c7a34250f). Check your version with `rio --version`. Docs `f10f49164ba8`.
