[Home](EN-Start) · **English** · [Português (Brasil)](PT-BR-Reference)

# Commands and settings reference

On this page:

- [Common lookups](#common-lookups)
- [Configuration files](#configuration-files)
- [Environment variables](#environment-variables)
- [Exit codes](#exit-codes)
- [Command lookup](#command-lookup)
- [Complete schema tables](#complete-schema-tables)
- [Command reference](#command-reference)

Look up an exact command, file, setting, or exit code. For a walkthrough, use [Guides](EN-Guides). Open **All command options** in a linked guide for its complete parser-generated argument table.

## Common lookups

| Find | Reference |
| --- | --- |
| Review selection: working tree, staged files, branch or PR | [Review commands](EN-Review#command-reference) |
| Keyboard shortcuts and interactive screens | [Terminal UI](EN-Tui) |
| Findings, evidence, incomplete results, exit codes and export formats | [Results](EN-Results) |
| Profile inheritance, defaults and list replacement | [Profiles](EN-Profiles) |
| Machine settings, environment variables and precedence | [Configuration](EN-Configuration) |
| Model routes, verification and resource limits | [Providers](EN-Providers) · [Budgets](EN-Budgets) |
| Steps, modules, adapters and all schema fields | [Module and schema reference](EN-Modules) |
| Local agent documentation and JSON envelopes | [Embedded docs](EN-Docs) |

## Configuration files

| File or location | Purpose | Details |
| --- | --- | --- |
| `.rio/profiles/default.yaml` | Repository review policy and default steps | [Profiles](EN-Profiles) |
| `.rio/profiles/NAME.yaml` | Named repository profile | [Profiles](EN-Profiles) |
| User config directory: `config.toml`, `profiles/` | Endpoint, cache, machine limits and personal profiles | [Paths and precedence](EN-Configuration) |
| `.rio/qa.yaml` | App startup, personas and browser configuration | [QA setup](EN-Qa) |
| Journey YAML and `REVIEW.md` | User journeys and owner guidance | [Journeys](EN-Qa-Journeys) |
| Seed and fixture contracts | Synthetic app data and service/file fixtures | [Seeds and fixtures](EN-Qa-Seeds) |
| `.rio/cache` | Default repository cache, not user configuration | [Cache and privacy](EN-Cache) |

## Environment variables

| Group | Keys | Details |
| --- | --- | --- |
| Machine configuration | `RIO_CONFIG_DIR`, `XDG_CONFIG_HOME`, `RIO_ENDPOINT_URL`, `RIO_PARALLELISM`, `RIO_OUTPUT_LIMIT` | [Configuration](EN-Configuration) |
| Cache | `RIO_CACHE_DIR`, `RIO_CACHE_MAX_AGE`, `RIO_CACHE_MAX_SIZE`, `RIO_CACHE_RETAIN_RAW_OUTPUT` | [Configuration](EN-Configuration) · [Cache](EN-Cache) |
| Terminal | `RIO_TUI`, `RIO_ASCII`, `NO_COLOR` | [Terminal UI](EN-Tui) |
| Installation | `RIO_VERSION`, `RIO_INSTALL_DIR`, `RIO_DOWNLOAD_BASE` | [Installation](EN-Installation) |
| Credentials | `RIO_API_TOKEN`, provider keys and runner secrets | [Connection and deployment](EN-Hosting) · [Providers](EN-Providers). Supply secrets privately. |

## Exit codes

Codes depend on the command. A nonzero review exit may indicate findings or incomplete checks; `doctor` uses different codes, and publication can fail after a passing review. See the [command-specific exit-code table](EN-Results). For `rio docs`, see its [retrieval and error contract](EN-Docs).

<!-- command-index:start -->

## Command lookup

| Command | Guide / options |
| --- | --- |
| `rio` | [Commands and settings reference](EN-Reference#rio) |
| `rio docs` | [Give an agent documentation through the CLI](EN-Docs#rio-docs) |
| `rio review` | [Your first local review](EN-Review#rio-review) |
| `rio qa` | [Your first browser QA run](EN-Qa#rio-qa) |
| `rio qa init` | [Your first browser QA run](EN-Qa#rio-qa-init) |
| `rio qa validate` | [Your first browser QA run](EN-Qa#rio-qa-validate) |
| `rio qa list` | [Your first browser QA run](EN-Qa#rio-qa-list) |
| `rio qa show` | [Your first browser QA run](EN-Qa#rio-qa-show) |
| `rio qa fixtures` | [Prepare synthetic data and service fixtures](EN-Qa-Seeds#rio-qa-fixtures) |
| `rio qa fixtures status` | [Prepare synthetic data and service fixtures](EN-Qa-Seeds#rio-qa-fixtures-status) |
| `rio qa rules` | [Your first browser QA run](EN-Qa#rio-qa-rules) |
| `rio qa seed` | [Prepare synthetic data and service fixtures](EN-Qa-Seeds#rio-qa-seed) |
| `rio qa seed build` | [Prepare synthetic data and service fixtures](EN-Qa-Seeds#rio-qa-seed-build) |
| `rio qa seed export` | [Prepare synthetic data and service fixtures](EN-Qa-Seeds#rio-qa-seed-export) |
| `rio qa seed prune` | [Prepare synthetic data and service fixtures](EN-Qa-Seeds#rio-qa-seed-prune) |
| `rio qa seed status` | [Prepare synthetic data and service fixtures](EN-Qa-Seeds#rio-qa-seed-status) |
| `rio qa evidence` | [Inspect QA evidence and UX recommendations](EN-Qa-Evidence#rio-qa-evidence) |
| `rio qa evidence prune` | [Inspect QA evidence and UX recommendations](EN-Qa-Evidence#rio-qa-evidence-prune) |
| `rio qa sync` | [Maintain journeys and owner guidance](EN-Qa-Journeys#rio-qa-sync) |
| `rio profile` | [Adjust checks with profiles](EN-Profiles#rio-profile) |
| `rio profile list` | [Adjust checks with profiles](EN-Profiles#rio-profile-list) |
| `rio profile show` | [Adjust checks with profiles](EN-Profiles#rio-profile-show) |
| `rio profile validate` | [Adjust checks with profiles](EN-Profiles#rio-profile-validate) |
| `rio doctor` | [Diagnose tools and readiness](EN-Doctor#rio-doctor) |
| `rio init` | [Add AI review: connect or deploy](EN-Hosting#rio-init) |
| `rio deploy` | [Add AI review: connect or deploy](EN-Hosting#rio-deploy) |
| `rio feedback` | [Respond to findings and follow history](EN-Feedback#rio-feedback) |
| `rio findings` | [Respond to findings and follow history](EN-Feedback#rio-findings) |
| `rio suppressions` | [Apply or decline suppression proposals](EN-Suppressions#rio-suppressions) |
| `rio suppressions list` | [Apply or decline suppression proposals](EN-Suppressions#rio-suppressions-list) |
| `rio suppressions apply` | [Apply or decline suppression proposals](EN-Suppressions#rio-suppressions-apply) |
| `rio suppressions decline` | [Apply or decline suppression proposals](EN-Suppressions#rio-suppressions-decline) |
| `rio eval` | [Evaluate Rio with labeled cases](EN-Evaluation#rio-eval) |
| `rio eval noise` | [Evaluate Rio with labeled cases](EN-Evaluation#rio-eval-noise) |
| `rio eval import-incident` | [Evaluate Rio with labeled cases](EN-Evaluation#rio-eval-import-incident) |

<!-- command-index:end -->

<!-- schema-topics:start -->

## Complete schema tables

- [Profile fields](EN-Modules#profile-fields)
- [QA environment fields](EN-Modules#qa-environment-fields)
- [Journey fields](EN-Modules#journey-fields)
- [Seed fields](EN-Modules#seed-fields)
- [Fixture fields](EN-Modules#fixture-fields)

<details>
<summary>Earlier compact lookup pages</summary>

These existing URLs remain available. Prefer the complete tables above for reading; agents can retrieve small sections with `rio docs`.

- [profile-fields-1](EN-Profile-Fields-1)
- [profile-fields-2](EN-Profile-Fields-2)
- [qa-config-fields-1](EN-Qa-Config-Fields-1)
- [qa-journey-fields-1](EN-Qa-Journey-Fields-1)
- [qa-seed-fields-1](EN-Qa-Seed-Fields-1)
- [qa-fixtures-fields-1](EN-Qa-Fixtures-Fields-1)
- [qa-config-fields-2](EN-Qa-Config-Fields-2)

</details>

<!-- schema-topics:end -->

Internal `rio prepare` is a runner-only command. It is not part of normal user workflows.

<!-- commands:start -->

<details>
<summary>All command options</summary>

## Command reference

### `rio`

| Argument | Meaning | Default / choices |
| --- | --- | --- |
| `--help` | Show command syntax and supported options. | `—` |
| `--version` | Show Rio version, target triple and build commit. | `—` |

</details>

<!-- commands:end -->

---
Written for Rio 0.3.0 · [source dc04f0b](https://github.com/pixelinfinito/rio/tree/dc04f0b552a99a174b27e565d5ec7cc69e95fcaa). Check your version with `rio --version`. Docs `c99898ba629c`.
