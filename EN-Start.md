[Start](EN-Start) · [English](EN-Start) · [Português (Brasil)](PT-BR-Start)

# Start with Rio

Rio reviews Git changes and explains potential problems with evidence. It can run type checks, linters, tests for changed-code coverage, secret scanning and dependency checks on your machine. With your own endpoint, it can add AI review, independent verification, and PR integration. Browser QA runs with its own Docker and model prerequisites.

## Choose your first task

- [Review my local changes](EN-Review): the shortest path; no cloud account needed.
- [Add AI review](EN-Hosting): connect an existing endpoint or deploy one in your account.
- [Review a pull request with my team](EN-Github): install the GitHub App and choose publication policy.
- [Test an application in a browser](EN-Qa): configure synthetic data and user journeys.
- [Adjust what Rio checks](EN-Profiles): change coverage, exclusions, failure rules and budgets.

New machine? Begin with [installation](EN-Installation). Something failed? Use [troubleshooting](EN-Troubleshooting). Find every guide in [Guides](EN-Guides), and exact commands/settings in [Reference](EN-Reference).

## What runs where?

| Capability | Local CLI | Configured endpoint |
| --- | --- | --- |
| Typecheck, lint, secrets, coverage, graph | Yes, with project tools/dependencies | Isolated runner; missing dependencies may skip checks |
| Dependency vulnerability audit | OSV network access; cached records | May be skipped when analysis has no network |
| AI hypotheses and independent verification | Deferred without endpoint | Configured model routes and budgets |
| PR comments, history, suppression proposals | Endpoint required | GitHub App and appropriate policy |
| Browser QA | Docker/runtime/model prerequisites | Hosted verification and evidence transport |
| Embedded agent documentation | Always offline, no repository needed | Not needed |

`--offline` prevents Rio's own requests. It does **not** isolate project tools/tests from the network. [Privacy and cache](EN-Cache) explains data movement.

## Supported systems and current status

Release targets cover Linux (musl), macOS and Windows on x64/arm64. TypeScript, Python and Rust have built-in adapters. Browser QA requires a Docker host with firewall control; a Windows CLI binary does not imply every QA host configuration works. Consult each guide's prerequisites.

These pages describe the source revision shown below. Existing acceptance records do not establish a stable release pass; council's live A/B gate is still pending. Source implementation, published release availability and validated quality are different things. Check your `rio --version`; [embedded docs](EN-Docs) match that installed binary.

## Learn the vocabulary

A **profile** is review policy, an **endpoint** is your hosted coordinator, a **finding** is a reported issue, and **evidence** describes how strongly it was established. [Glossary](EN-Glossary) explains the rest.

---
Rio `0.1.0` · Source `c773cde4e53c931250ee6fd115db2f0f331bb662` · docs `287451a683fe`. Describes this source revision; see availability on Start.
