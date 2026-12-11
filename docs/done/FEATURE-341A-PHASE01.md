# FEATURE-341A-PHASE01 — Command and skill cross-references

## Summary

New command `commands/vibe-interview.md` (1.0.0). It plans a spec without asking anything: it answers `/interview`'s questions with the options it would have recommended, records them under `## Decisions taken autonomously`, writes the roadmap rows and plan files at `TODO` on the current branch, and stops. It never implements, branches, commits or pushes. Its plan files carry no `**Run:**` marker, so `/bulk` (or `/build`) can take the items, typically on a smaller model than the one that planned. `/vibe` and `/interview` are unchanged.

The command is built like `vibe.md`:
- hard rules;
- Phase 1, standards: `dev-workflow` core only, never its build-flow reference or `vibe-workflow`;
- Phase 2, pre-flight: an empty draft or plan mode is a stop; a dirty tree or no repository is not;
- Phase 3, the self-interview, `/vibe`'s six steps written out with the decide rule inline;
- Phase 4, the plans, with a *write for the builder* rule;
- Phase 5, the hand-off: paths, commit message, `/model` → `/bulk <ID>…`.

Cross-references, patch bumps:
- `commands/bulk.md` 5.1.2 accepts plans from `/vibe-interview` in its description, contract sentence and typical flow.
- `skills/vibe-workflow/SKILL.md` 7.2.1: never loaded by `/vibe-interview`. §9 leaves its rows to `/build`/`/bulk`, and the four §10 messages name it.
- `skills/dev-workflow/SKILL.md` 9.2.1: its description, intro and *Two flows* name it as a planning-flow command.

## Files/modules touched

- Created: `commands/vibe-interview.md`, `docs/done/FEATURE-341A-PHASE01.md`
- Modified: `commands/bulk.md`, `skills/vibe-workflow/SKILL.md`, `skills/dev-workflow/SKILL.md`, `docs/roadmap.md`, `docs/plan/FEATURE-341A.md`

## Deviations & follow-ups

- **Line endings:** the plan said the new command would be LF. It is LF in the working tree, but its sibling `commands/*.md` are stored CRLF. Recommendation only: a `.gitattributes` rule (`*.md text`) would make them consistent.
- **README** now undercounts the commands ("5 slash commands", "All five commands"). PHASE02 rewrites those sections, so the §7 sweep edited nothing here.
- **Run baseline** (taken on `feature/2026-12-11-vibe-interview-command` at `8b7b5ae`, before this branch): `dev-workflow` suite 51 tests OK; `html-report` suite 34 tests OK. The 1 failure + 1 error that `FEATURE-C001` recorded on Linux do not occur on this Windows machine. The strict rule applies to this run.

## Decisions taken at build time

| Question                                     | Chosen                                                                                       | Why                                                                                                                                    |
|----------------------------------------------|----------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| Phase 3 wording                              | Opens "Run `/interview`'s Phase 1 in spirit and answer it yourself", as `vibe.md` does       | Same entry as `/vibe`'s self-interview, so the two commands read alike; `/interview`'s Phase 1 loads `dev-workflow` core only, as here |
| Hand-off shape                               | A fenced next-steps block with `git add` of exact paths, the commit, then `/bulk` / `/build` | The tree may hold other changes (no dirty-tree stop), so the paths to stage must be explicit                                           |
| Where the "corrections afterwards" rule sits | The end of Phase 5                                                                           | It follows the hand-off in time; `/interview` puts it at the end of its summary phase                                                  |
| Cross-reference edits to CRLF files          | Exact string replacements that keep each file's CRLF endings                                 | `git diff --stat` shows only the edited lines (bulk 3, vibe-workflow 8, dev-workflow 4 lines each side)                                |

## Build/test evidence

Nothing to compile: prompt and documentation files only. Verified as follows:

- **Frontmatter** of the four touched files parses as `---`-delimited key/value blocks. The keys of `vibe-interview.md` are `description`, `argument-hint`, `disable-model-invocation`, `metadata` (version `"1.0.0"`), with no `model:`. The versions read 5.1.2, 7.2.1, 9.2.1.
- **Prohibitions:** in `vibe-interview.md`, `grep -n "AskUserQuestion|ExitPlanMode|commit|Run:|branch|push|model:"` hits only:
  - the hard rules;
  - descriptive uses ("one reviewable commit", "on a run branch", "branch names");
  - the hand-off's suggested `git add`/`git commit` for the user.
- **Characters:** non-ASCII in the new file is limited to `· — … → ≤`, all already used by `vibe.md`/`bulk.md`.
- **Cited names exist:**
  - `dev-workflow` `## Asking questions (both flows)`, `### Beyond-the-draft checklist`, `reference/build-flow.md`, and the `roadmap.py` subcommands `new-id` and `add`;
  - `/interview` Phase 1 step 5 (b), and its corrections rule (Phase 3 step 3).
- **`/bulk` compatibility:** the prescribed plan shape has no `**Run:**` line (`/bulk` Phase 3 step 2 refuses only marked plans) and keeps the `**Status:**` line that `roadmap.py set-status` flips.
- **Unchanged:** `git diff --stat -- commands/vibe.md commands/interview.md` is empty.
- **Suites:** `py -3 -B -m unittest discover -s skills/dev-workflow/scripts` → 51 tests OK; `… -s skills/html-report/scripts` → 34 tests OK. Same as the baseline.
