# FEATURE-341A-PHASE02 — README and update-script checks

## Summary

The README now documents `/vibe-interview`:
- the command count (6) and the repository tree;
- *What to install*: it needs `dev-workflow`;
- the update comment: re-run the link loops to pick up new commands, not only new skills;
- the workflow diagram: a `/vibe-interview` branch feeding the same `docs/roadmap.md + docs/plan/<ID>.md` box that `/build` and `/bulk` read;
- a new typical flow, *Plan with a large model, build with a smaller one*, and `/vibe-interview @…` in the code-review flow;
- the commands table, "All six commands", and a `/vibe-interview — plan without questions` section;
- `/bulk` building what `/interview` or `/vibe-interview` planned.

The update scripts needed no code change. Both install every `commands/*.md` by globbing. Dry and real runs on both platforms, against throwaway targets, show `vibe-interview.md` installed byte-identical. `git diff` shows nothing under `scripts/`.

## Files/modules touched

- Created: `docs/done/FEATURE-341A-PHASE02.md`
- Modified: `README.md`, `docs/roadmap.md`, `docs/plan/FEATURE-341A.md`

## Deviations & follow-ups

- **`FEATURE-C001-PHASE02`'s Windows follow-up is settled.** That follow-up asked for one `update.bat -DryRun` and one real run on a Windows machine. Both ran here on Windows PowerShell 5.1.26100, through `update.bat`, against throwaway targets. One junction check was added, outside the plan's list: a junction into the checkout is `linked` and left; a junction elsewhere is replaced by a copy and its target folder is kept.
- **Different sort order per platform:** `update.ps1` lists `vibe.md` before `vibe-interview.md` (culture-aware `Sort-Object` ignores the hyphen), while `update.sh` lists `vibe-interview.md` first. This is cosmetic, so the scripts were not changed.
- As already recorded in C001, `update.bat` started with `cmd /c` from another shell pauses at the end ("Press any key"). This is harmless with no stdin.
- **Not in this item:** a `/vibe-interview` line in `/review`'s hand-off (`commands/review.md`, `review-standards` template). The plan's *Out of scope* leaves it as a follow-up.
- Baseline: see `docs/done/FEATURE-341A-PHASE01.md` (51 + 34 tests OK, strict rule).

## Decisions taken at build time

| Question                             | Chosen                                                                                                            | Why                                                                                                               |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| Where the diagram's new branch joins | An up-arrow under the docs box, left of the existing `/build` / `/bulk` fan-out                                   | Shows that `/vibe-interview` writes the same artifacts `/interview` does, which `/build` and `/bulk` then read    |
| Model names in the README            | "on Fable, say" / "to Opus, say" in the typical flow only; the command section says it pins no model              | Matches the draft's own example without implying the command chooses a model                                      |
| Linked installs                      | The `git pull` comment now says re-running the link loops picks up new commands and skills                        | A linked install has no `vibe-interview.md` link until the loop runs again; the old comment mentioned skills only |
| Populated target for the real runs   | The five commands and `vibe-workflow` from `3028bc8` (before this run), a stale file, a foreign command and skill | Reproduces an install that predates `/vibe-interview`, so `add`, `replace` and `keep` are all exercised           |

## Build/test evidence

Nothing to compile. Scenario harness `check_update.sh` (session scratchpad, not committed). `CLAUDE_CONFIG_DIR` pointed at scratch folders; the real `~/.claude` was never touched.

- **`update.sh` (Git Bash 5.3), 12 passed, 0 failed:**
  - dry run on a missing target: exit 0, `add vibe-interview.md` among 6 commands, the target still absent;
  - real run on a populated target: exit 0, `vibe-interview.md` byte-identical (`cmp`), every command and skill equal to its source (`diff -r`, the stale file gone), foreign command and skill unchanged (SHA-1), no staging path left. Summary line: `Done: 17 added, 6 replaced, 0 linked, 2 kept.`
- **`update.bat` → `update.ps1` (Windows PowerShell 5.1.26100), 12 passed, 0 failed:** the same checks and summary line.
- **Junctions (Windows PowerShell 5.1, through `update.bat`):**
  - `skills/dev-workflow` as a junction into the checkout: reported `linked`, still a junction;
  - `skills/wpf` as a junction elsewhere: reported `replace … its target is kept`, now a real folder matching the source (hash), the junction's target file unchanged;
  - the checkout intact; exit 0.
- **README:**
  - `grep -n vibe-interview README.md` hits the command count, tree, *What to install*, diagram, typical flows (2), table and the new section;
  - no "five" / "5 slash" left;
  - every table passes the character-width padding check, and the tree's comment column stays at column 33.
- **`git diff --stat -- scripts/`** is empty.
- **Suites:** `dev-workflow` 51 tests OK; `html-report` 34 tests OK. Same as the baseline.
