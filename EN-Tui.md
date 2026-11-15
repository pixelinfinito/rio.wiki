[Home](EN-Start) · [Guides](EN-Guides) · **English** · [Português (Brasil)](PT-BR-Tui)

# Use the interactive terminal

On this page:

- [Outcome](#outcome)
- [Prerequisites](#prerequisites)
- [Steps](#steps)
- [Expected results](#expected-results)
- [Troubleshooting](#troubleshooting)
- [Next steps](#next-steps)
- [Screenshots](#screenshots)

## Outcome

Move from selection to findings, evidence and export without remembering every CLI option.

## Prerequisites

An interactive terminal with stdin/stdout attached, at least 80×24 cells, no explicit `--format`, and `CI` unset. Review, QA and setup have interactive screens. The UI itself is English; this Wiki translates its explanations.

## Steps

Run `rio review`. Select the source/profile/depth, follow live checks, then open a finding to inspect its hunk and verification. Use export to save the report.

| Key | Action |
| --- | --- |
| `?` / `:` | Help and view map / command palette |
| Tab | Next pane |
| Arrows or `j`/`k` | Move |
| Enter / Esc | Open / back |
| `/` | Search |
| `q` | Quit; offers to save an unsaved report |
| `F` / `S` / `P` | Finding history / suppression proposals / PR publish preview |

Keys depend on the current view; the help/palette shows valid actions. Security detail can open trace and council evidence. Publishing a PR and writing a suppression profile require explicit confirmation.

For QA, open a matrix cell to inspect steps/evidence. Local `p` pauses the queue after the current cell; the budget clock keeps counting. `c` cancels the focused cell. Hosted queues refuse these controls. A completed cell's `r` reruns that cell, while export/exit retain the original run. At narrow widths, `v` switches between details and screenshot.

## Expected results

Leaving the UI restores the terminal and prints a summary with the review exit code. First Ctrl-C cancels running work but keeps partial results; the second exits 130 after stopping processes.

## Troubleshooting

Use `rio review --no-tui` or `RIO_TUI=0` for streaming. Use `--ascii`/`RIO_ASCII=1` for terminals with problematic glyph widths. `NO_COLOR` removes color while preserving state labels. Enlarge the terminal if it is smaller than 80×24. Setup failure can be resumed with the retry action or a later `rio deploy`.

## Next steps

[Understand reports](EN-Results), [inspect team history](EN-Feedback), or [run browser QA](EN-Qa).

## Screenshots

![Choose the change set and profile.](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/review-00-start.png)

Choose the change set and profile. Demo data · actual Rio renderer · [Text transcript](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/review-00-start.txt).

![Follow live checks and model progress.](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/review-01-live-review.png)

Follow live checks and model progress. Demo data · actual Rio renderer · [Text transcript](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/review-01-live-review.txt).

![Connect each finding to its hunk and evidence.](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/review-02-findings.png)

Connect each finding to its hunk and evidence. Demo data · actual Rio renderer · [Text transcript](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/review-02-findings.txt).

![Choose a report export format.](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/review-05-summary-export.png)

Choose a report export format. Demo data · actual Rio renderer · [Text transcript](https://raw.githubusercontent.com/wiki/pixelinfinito/rio/assets/review-05-summary-export.txt).

---
Written for Rio 0.1.0 · [source 1428a76](https://github.com/pixelinfinito/rio/tree/1428a76f4c6557f404d36b9fd5b4748c7a34250f). Check your version with `rio --version`. Docs `f10f49164ba8`.
