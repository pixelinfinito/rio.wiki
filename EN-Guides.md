[Home](EN-Start) · [Reference](EN-Reference) · **English** · [Português (Brasil)](PT-BR-Guides)

# Guides by task

On this page:

- [Start](#start)
- [Configure](#configure)
- [Host and collaborate](#host-and-collaborate)
- [Browser QA](#browser-qa)
- [Operate and automate](#operate-and-automate)

Choose a task, then follow its prerequisites and next steps.

## Start

- [Install, update and remove Rio](EN-Installation) — Local setup: install, verify, update or remove Rio.
- [Your first local review](EN-Review) — Local: choose your changes and run a first review without an account.
- [Diagnose tools and readiness](EN-Doctor) — Local diagnostics, plus endpoint checks when configured.
- [Understand findings and reports](EN-Results) — All workflows: read evidence, incomplete checks and exit codes.
- [Use the interactive terminal](EN-Tui) — Terminal controls for selecting, inspecting and exporting results.

## Configure

- [Adjust checks with profiles](EN-Profiles) — Local configuration: select checks, inheritance and failure policy.
- [Configure your machine](EN-Configuration) — Machine settings, environment variables and precedence.
- [Steps, rules, adapters and schema fields](EN-Modules) — Reference: pipeline modules, adapters and complete schema tables.
- [Tune depth, time and model usage](EN-Budgets) — AI review: control depth, verification and model resource limits.
- [Choose model providers and routes](EN-Providers) — Needs an endpoint: configure provider credentials and model routes.

## Host and collaborate

- [Add AI review: connect or deploy](EN-Hosting) — AI setup: connect a team endpoint or deploy in your account.
- [Review pull requests with your team](EN-Github) — Needs endpoint + App: automatic PR reviews or a review from the CLI.
- [Respond to findings and follow history](EN-Feedback) — Needs endpoint: record feedback and follow findings across rounds.
- [Apply or decline suppression proposals](EN-Suppressions) — Needs endpoint: review proposals before writing repository policy.
- [Review security with evidence](EN-Security) — Hosted AI: select security catalogs and interpret evidence tiers.
- [Use the independent council](EN-Council) — Optional hosted AI: configure independent vendors and read partial results.

## Browser QA

- [Your first browser QA run](EN-Qa) — Needs Linux Docker + model access: prepare and run browser journeys.
- [Maintain journeys and owner guidance](EN-Qa-Journeys) — QA: author, validate and synchronize user journeys and guidance.
- [Prepare synthetic data and service fixtures](EN-Qa-Seeds) — QA: create synthetic data and restore isolated services/files.
- [Inspect QA evidence and UX recommendations](EN-Qa-Evidence) — QA: inspect screenshots, DOM, traces and verification status.

## Operate and automate

- [Use Rio in CI and code scanning](EN-Ci) — Automation: choose formats, exit policy and code-scanning uploads.
- [Understand data, cache and offline behavior](EN-Cache) — All workflows: understand stored data and the limits of offline mode.
- [Give an agent documentation through the CLI](EN-Docs) — Always offline: give agents small, version-matched answers from the binary.
- [Evaluate Rio with labeled cases](EN-Evaluation) — Contributors: run labeled evaluations and understand pending quality gates.
- [Troubleshooting and frequently asked questions](EN-Troubleshooting) — Find the symptom, run a diagnostic, and choose a recovery step.
- [Glossary](EN-Glossary) — Explain profiles, endpoints, findings, evidence and other terms.
- [Maintain and publish documentation](EN-Maintenance) — Contributors: edit, translate, validate, capture and publish documentation.

Command option tables are generated from the CLI parser on each owning guide. Schema and module fields are under [Modules](EN-Modules). Internal `rio prepare` is runner-only and is not a normal user command.

---
Written for Rio 0.3.0 · [source dc04f0b](https://github.com/pixelinfinito/rio/tree/dc04f0b552a99a174b27e565d5ec7cc69e95fcaa). Check your version with `rio --version`. Docs `c99898ba629c`.
