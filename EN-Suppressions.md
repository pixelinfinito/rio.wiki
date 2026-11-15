[Home](EN-Start) · [Guides](EN-Guides) · **English** · [Português (Brasil)](PT-BR-Suppressions)

# Apply or decline suppression proposals

On this page:

- [Outcome](#outcome)
- [Prerequisites](#prerequisites)
- [Steps](#steps)
- [Expected results](#expected-results)
- [Troubleshooting](#troubleshooting)
- [Next steps](#next-steps)
- [Screenshots](#screenshots)
- [Command reference](#command-reference)

## Outcome

Turn repeated irrelevant/style feedback into an explicit, reviewable policy change.

## Prerequisites

Endpoint/API token and repository. Applying writes `.rio/profiles/default.yaml`; declining changes endpoint proposal state. Inspect the supporting evidence first.

## Steps

```sh
rio suppressions list --format json
rio suppressions apply PROPOSAL_ID
rio suppressions decline PROPOSAL_ID --note "keep reporting this rule"
```

Choose apply **or** decline for an actual proposal ID. List accepts status `proposed`, `applied` or `declined`. By default, three matching dismissals in 90 days can produce a rule/directory proposal. A proposal alone suppresses nothing.

Apply prints the entry/evidence and asks for confirmation. Only `y` proceeds; other answers leave the file/proposal unchanged and exit 1. `--yes` deliberately bypasses this prompt. If no default profile exists, Rio creates one extending `rio/base`. It writes and validates a temporary sibling before replacing the profile, so validation/write failure preserves the original bytes. Commit the policy change with your code.

## Expected results

Applied entries appear under `suppress`, and the endpoint marks the proposal applied. Declining prevents the same entry from being proposed again for 180 days. The TUI offers proposals through `S` and requires confirmation for application.

## Troubleshooting

Proposal IDs differ from finding IDs. Usage/configuration/validation failures generally exit 2; endpoint/repository/persistence failures exit 3. If local application succeeds but marking the proposal fails remotely, inspect both before retrying: remote failure does not prove the local file is unchanged. Suppression is a policy decision, not evidence that a defect was fixed.

## Next steps

[Validate the resulting profile](EN-Profiles) and [review finding history](EN-Feedback).


## Screenshots

![Inspect proposal evidence before changing the profile.](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/team-p4-suppression-proposals.png)

Inspect proposal evidence before changing the profile. Demo data · actual Rio renderer · [Text transcript](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/team-p4-suppression-proposals.txt).

<!-- commands:start -->

<details>
<summary>All command options</summary>

## Command reference

### `rio suppressions`

| Argument | Meaning | Default / choices |
| --- | --- | --- |
| `--help` | Show command syntax and supported options. | `—` |
### `rio suppressions list`

| Argument | Meaning | Default / choices |
| --- | --- | --- |
| `--status` | Filter lifecycle status using the listed accepted values. | `proposed, applied, declined` |
| `--format` | Choose the output format; supported values are listed. | `terminal, json` |
| `--help` | Show command syntax and supported options. | `—` |
### `rio suppressions apply`

| Argument | Meaning | Default / choices |
| --- | --- | --- |
| `<id>` | Suppression proposal ID to inspect and apply. | `—` |
| `--yes` | Apply a suppression proposal without the confirmation prompt. | `false` |
| `--help` | Show command syntax and supported options. | `—` |
### `rio suppressions decline`

| Argument | Meaning | Default / choices |
| --- | --- | --- |
| `<id>` | Suppression proposal ID to decline with an explanation. | `—` |
| `--note` | Explanation for declining this suppression proposal. | `—` |
| `--help` | Show command syntax and supported options. | `—` |

</details>

<!-- commands:end -->

---
Written for Rio 0.1.0 · [source 1428a76](https://github.com/pixelinfinito/rio/tree/1428a76f4c6557f404d36b9fd5b4748c7a34250f). Check your version with `rio --version`. Docs `f10f49164ba8`.
