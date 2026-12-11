**Status:** IN PROGRESS
**Type:** FEATURE (multi-phase)
**Branches:** feature/feature-341a-phase01-vibe-interview-command · feature/feature-341a-phase02-readme-update-scripts
**Run:** feature/2026-12-11-vibe-interview-command

# FEATURE-341A — /vibe-interview planning command

## Objective

A new slash command, `/vibe-interview <spec draft>`. It produces what `/interview` produces (roadmap rows and plan files at `TODO`), but it answers its own interview the way `/vibe` does: no question, no pause. It then stops, so a large model (e.g. Fable) can plan and a smaller one (e.g. Opus) can build the plans later with `/bulk` or `/build`. `/vibe` keeps planning and building in one run, unchanged.

## Context & constraints

- Commands live in `commands/<name>.md`: frontmatter `description`, `argument-hint`, `disable-model-invocation: true`, `metadata.version` (semver, bumped with every change: patch for rewording, minor for new or changed behaviour). Skills live in `skills/<name>/SKILL.md`.
- `/vibe` (`commands/vibe.md` 6.1.1) runs a self-interview (its Phase 3), then plans on a run branch with a `**Run:**` marker in each plan file, commits, and builds via the `vibe-workflow` skill (7.2.0).
- `/interview` (`commands/interview.md` 12.1.1) asks questions, writes plans on the current branch, never commits, and hands off to `/build` or `/bulk`.
- `/bulk` (`commands/bulk.md` 5.1.1) builds only **unowned** `TODO` rows: a plan file carrying any `**Run:**` marker is refused ("owned by another run"). It needs a clean tree, so the plan must be committed first.
- `dev-workflow` (9.2.0) owns IDs, the roadmap and `roadmap.py`, plan files and the planning flow. Its *Asking questions* says to ask for every decision. `vibe-workflow` supersedes that for `/vibe` and `/bulk` only, and says it is never loaded by `/interview` or `/build`.
- The update scripts (`scripts/linux/update.sh`, `scripts/windows/update.ps1` + `update.bat`) install every `skills/*/` folder and every `commands/*.md` by globbing, with no name list. Planning dry runs on this Windows machine (Git Bash 5.3 and Windows PowerShell 5.1.26100, `CLAUDE_CONFIG_DIR` in a scratch folder) listed all 5 commands and 17 skills, exit 0.
- `FEATURE-C001-PHASE02`'s done doc asks for one `update.bat -DryRun` and one real run on a Windows machine. Its scripts were tested on PowerShell 7 under Linux only.
- Nothing to compile. The two Python suites (`skills/dev-workflow/scripts`, `skills/html-report/scripts`) are the only automated tests. `html-report`'s had 1 failure and 1 error at C001's baseline.
- Line endings are mixed (no `.gitattributes`). Never normalized here.

## Decisions

See *Decisions taken autonomously* for the reasons. In short:

- `/vibe-interview` = `/vibe`'s Phases 1–4 minus the build, the run branch, the commit and the `**Run:**` marker, written to the current branch like `/interview`'s Phase 4.
- It loads `dev-workflow` core only. It does not load its build-flow reference or `vibe-workflow`. The decide-don't-ask rule is written into the command.
- It is self-contained: its steps are its own text, not a pointer to `/vibe`'s Phase 3. `/vibe` is not edited.

## PHASE01 — Command and skill cross-references

**Status:** DONE

### Steps

1. Create `commands/vibe-interview.md` (LF, ASCII apart from the typographic characters the other command files already use: `—`, `·`, `→`, `≤`). Frontmatter:
   - `description:` one sentence, in the style of `vibe.md`'s. It covers what the command does (self-answers the `/interview` questions with the options it would have recommended and records each decision in the plan) and what it writes (roadmap rows + plan files at `TODO` on the current branch). It ends with its limits: plans only; never asks, implements, branches, commits or pushes; no `**Run:**` marker, so `/bulk` or `/build` can take the items, typically on a smaller model.
   - `argument-hint: <spec draft text>`
   - `disable-model-invocation: true`
   - `metadata:` → `version: "1.0.0"`
   - no `model:` key.
2. Body, in this order (keep it about the length of `vibe.md`):
   - Title `# /vibe-interview — plan a spec unattended, build it later`.
   - **Hard rules**, bolded bullets:
     - never ask, never pause: no `AskUserQuestion`, no `ExitPlanMode`; decide with the option you would have recommended, and record it;
     - plans only: never implement, never create a branch, never stage or commit, never push;
     - no `**Run:**` marker in any plan file.
   - One intro paragraph: it is `/interview`'s deliverable without its questions, or `/vibe`'s planning without its build. Then the typical flow: on a large model `/vibe-interview <spec>` → I review and commit the plan → `/model` to the build model → `/bulk <ID>…` (or `/build <ID>`). Model choice is mine; the command pins none.
   - `## Phase 1: Load the standards` — load `dev-workflow`, core only: never `reference/build-flow.md` (this command never builds), never `vibe-workflow` (its rules govern runs). Load the stack/convention skills the codebase calls for, as `/interview` Phase 1 step 5b. Their defaults are applied and recorded, never questioned; a project's own conventions win over both. This command supersedes `dev-workflow`'s *Asking questions*: every decision is taken per Phase 3.
   - `## Phase 2: Pre-flight` — read-only, before anything is written. Each stop prints its line and ends the turn:
     - an empty draft → `vibe-interview: nothing to plan — pass a spec draft.`;
     - plan mode active → `vibe-interview: cannot start — plan mode is active. Switch to a permission mode that allows file writes, then re-run.`
     - Neither a dirty tree nor a missing git repository is a stop: the plan is written beside other changes, and the hand-off names the exact paths to stage.
   - `## Phase 3: Self-interview` — `/vibe`'s Phase 3 steps, written out:
     1. Read the draft. A code-review input (findings with severities, usually `file:line`) → a `CODE-REVIEW-HHHH` item with every finding a severity-ordered phase on `review/` branches; otherwise `FEATURE` or `BUG` by content. New project or evolution is decided from the codebase.
     2. Explore the codebase before deciding — build files, dependency manifests, DI setup, test framework, naming conventions, the modules the work touches. Never decide from assumption what the code answers.
     3. Walk `dev-workflow`'s *Beyond-the-draft checklist*: each dimension covered, decided here, or not applicable with a one-line reason.
     4. Generate the questions `/interview` would ask, highest impact first, and answer each with the option you would mark "(Recommended)" — the one you would defend in review, grounded in the draft, the codebase and the convention skills — with its rationale. Scope: what a senior developer would recommend — no gold-plating, no narrow reading, no infrastructure the project lacks (test framework, CI, dependency, tooling) unless the draft asks for it. `/interview`'s mandatory final round has no self-answer and is skipped.
     5. Break the work down: type, title (≤ 40 characters), phases, branch names — one dev = one reviewable commit (~30 minutes of review); prefer more, smaller phases. IDs from `roadmap.py new-id`.
     6. Print the summary once — objective · context · decisions table · conventions applied · beyond-the-draft table · breakdown — and continue: there is no confirmation step.
   - `## Phase 4: Write the plans` — the `dev-workflow` planning flow on the current branch or `HEAD`:
     1. create the `docs/` structure if missing;
     2. add the rows with `roadmap.py add` (`TODO`);
     3. write one plan file per item in the house shape — Status · Type · Branch · objective · context & constraints · decisions · per-phase steps and acceptance criteria · out of scope — plus `## Decisions taken autonomously` (*Question · Chosen · Why · Alternatives rejected*), and no `**Run:**` line.
     4. A **write-for-the-builder** rule: a different, possibly smaller, model builds these plans without asking. So each phase names the files it creates or changes, the types, members or sections it adds, and acceptance criteria checkable by a command or by inspection. Every decision a builder would otherwise face is taken here.
   - `## Phase 5: Hand-off` — print:
     - the files written, as exact paths;
     - the suggested planning commit `docs(roadmap): plan <ID>[, <ID>…]` (the `dev-workflow` format);
     - a next-steps block: review with `git diff`, stage exactly those paths and commit, switch model with `/model` if wanted, then `/bulk <ID>…` (or `/build <ID>`).
     - Stop there: never offer to execute.
     - Corrections I send afterwards are applied to the written plan files and rows, the changed sections re-presented, and the turn stops (as `/interview` Phase 3 step 3).
   - The closing block, as in `vibe.md`: `---`, `# My Specifications Draft:`, `$ARGUMENTS`, then an italic note: an empty draft is the Phase 2 stop; never treat earlier conversation as the draft.
3. Cross-references, each with a patch bump:
   - `commands/bulk.md` 5.1.1 → 5.1.2:
     - `description`: "takes the TODO rows /interview wrote" → "takes the TODO rows /interview or /vibe-interview wrote";
     - the paragraph after the hard rules: the plans are the contract — `/interview` validated them with me, or `/vibe-interview` decided them and I committed them. The typical flow gains the alternative `/vibe-interview <spec>` → I commit its plan → `/bulk`.
   - `skills/vibe-workflow/SKILL.md` 7.2.0 → 7.2.1:
     - `description` and the "Loaded by" line: never by `/interview`, `/vibe-interview` or `/build`;
     - §9 "never rows `/interview` planned" → "never rows `/interview` or `/vibe-interview` planned";
     - the four §10 `/bulk` messages ending "with `/interview` first." → "with `/interview` or `/vibe-interview` first."
   - `skills/dev-workflow/SKILL.md` 9.2.0 → 9.2.1:
     - `description`: "Loaded by the /interview, /vibe-interview, /build, /vibe and /bulk commands";
     - the intro sentence: `/interview` plans — `/vibe-interview` the same way, deciding instead of asking;
     - *Two flows*: "`/interview` and `/vibe-interview` always run this flow and never implement."
4. README is left to PHASE02: its §7 sweep in this phase records that, and edits nothing.

### Acceptance criteria

- `commands/vibe-interview.md` exists with the four frontmatter keys above, parses as YAML frontmatter (`---` delimited, `version: "1.0.0"` quoted), and has no `model:` key.
- Its text carries every item of steps 1–2 (inspected one by one and listed in the done doc). It never tells the model to create a branch, `git add`/`commit`/`push`, call `AskUserQuestion`/`ExitPlanMode`, or write a `**Run:**` line. `grep -n` for `AskUserQuestion`, `commit`, `Run:` shows only the prohibitions and the hand-off's suggestions.
- Every name it cites exists in its target: `dev-workflow`'s *Asking questions*, *Beyond-the-draft checklist*, `reference/build-flow.md`, `roadmap.py`'s `new-id` and `add`; `/interview`'s Phase 1 step 5b and Phase 3 step 3; `vibe.md`'s structure.
- The plan shape it prescribes is accepted by `/bulk` as written: no `**Run:**` marker (bulk.md Phase 3 step 2), a Status line `roadmap.py set-status` can flip.
- The three cross-referenced files carry exactly the step 3 edits and version bumps; `git diff` shows nothing else in them; `/vibe` (`commands/vibe.md`) and `/interview` are unchanged.
- Both Python suites give the same results as the run's baseline.

## PHASE02 — README and update-script checks

**Status:** TODO

### Steps

1. `README.md`:
   - *What's inside*: "**5 slash commands** — `/interview`, `/build`, `/vibe`, `/bulk`, `/review`" → "**6 slash commands** — `/interview`, `/vibe-interview`, `/build`, `/vibe`, `/bulk`, `/review`".
   - The repository tree lists `vibe-interview.md` under `commands/`, after `interview.md`.
   - *What to install*: "`/interview`, `/vibe-interview` and `/build` need `dev-workflow`".
   - *Update and uninstall*: the `git pull` comment says re-running the link loops picks up new commands and skills (a linked install does not see `vibe-interview.md` until then).
   - *The dev workflow* diagram gains a `/vibe-interview` branch: from the spec draft, "answers its own interview, plans only", into the same `docs/roadmap.md + docs/plan/<ID>.md (TODO)` box that `/build` and `/bulk` read. Redraw it in the existing ASCII style, every line aligned.
   - *Typical flows* gains **Plan with a large model, build with a smaller one**: `/vibe-interview <spec>` (e.g. on Fable), review and commit the plan, `/model` to the build model, then `/bulk <ID>…`; review and merge the run branch. *From a code review* also names `/vibe-interview @…`.
   - *Commands*: "All five commands" → "All six commands"; a `/vibe-interview` row after `/interview` (Argument `<spec draft>` · Does "Plans a spec itself — roadmap rows + plan files, no questions" · Git "Writes on your current branch; never commits"); the table re-padded to its widest cells.
   - A `### /vibe-interview — plan without questions` section after `/interview`'s:
     - what it does and does not do;
     - that plans carry `## Decisions taken autonomously` to review before committing;
     - no `**Run:**` marker, so `/bulk`/`/build` take the items;
     - refuses plan mode;
     - no model is pinned.
   - The `/vibe` and `/bulk` section: "`/bulk` builds items that `/interview` or `/vibe-interview` already planned".
2. The update scripts: no code change (*Decisions taken autonomously*). Verify that both install the new command, against throwaway targets only (`CLAUDE_CONFIG_DIR` in the scratchpad, never the real `~/.claude`):
   - `scripts/linux/update.sh --dry-run` (Git Bash) and `scripts\windows\update.bat -DryRun` (Windows PowerShell 5.1) on a missing target: exit 0, `add vibe-interview.md` among 6 commands, the target still absent.
   - A real run of each on a populated target (an older copy of the commands without `vibe-interview.md`, plus a foreign command): `vibe-interview.md` added byte-identical to the source, the others replaced, the foreign one kept, no staging path left.
   - On this Windows machine, these real `update.bat` runs settle `FEATURE-C001-PHASE02`'s "one `update.bat -DryRun` and one real run on a Windows machine" follow-up. The done doc says so.

### Acceptance criteria

- Every README location in step 1 is updated. `grep -n "vibe-interview" README.md` hits each one, and no sentence still counts five commands.
- The diagram's lines and every touched table are aligned (each column padded to its widest cell, counted in characters). The tree's comment column is aligned.
- The four update-script runs in step 2 pass as described, with their output summarized in the done doc. `git diff` shows no change under `scripts/`.
- Both Python suites give the same results as the run's baseline.

## Out of scope

- Changing `/vibe` or `/interview`, or factoring the shared self-interview into a skill section.
- Pinning a model (`model:` frontmatter) on any command.
- A resume mode for `/vibe-interview`: nothing is committed, so a cut-short plan is discarded with git and re-run.
- A `/vibe-interview` line in `/review`'s hand-off (`commands/review.md`, `review-standards` template). The `/interview` line there still works. Follow-up if wanted.
- Code changes to the update scripts; `.gitattributes` or line-ending normalization.

## Decisions taken autonomously

| Question                                                | Chosen                                                                                                                                         | Why                                                                                                                                                                                                                                                                                                                               | Alternatives rejected                                                                                                                                              |
|---------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Does `/vibe-interview` commit, and where does it write? | Writes rows + plans on the current branch, uncommitted, like `/interview`. The hand-off prints the commit message and the exact paths to stage | `dev-workflow`'s planning flow never commits. Committing on the current branch could write to the default branch, which every autonomous command forbids. The uncommitted diff is the natural review gate between the planning model and the building model. `/bulk`'s documented flow is already "commit the plan, then `/bulk`" | Commit on the current branch (writes to `main`); commit on a new planning branch (an extra branch `/bulk` then cuts its run from, which the user must still merge) |
| Which skills does it load?                              | `dev-workflow` core only; the decide rule written into the command                                                                             | `vibe-workflow` is run machinery (run branch, commits, build loop, quarantine, resume). Loading it into a command that must do none of that invites a misapplied run. The decide rule is three bullets                                                                                                                            | Load `vibe-workflow` and apply §1–§2 only                                                                                                                          |
| Share `/vibe`'s Phase 3 text or copy it?                | Copy it into the command; `/vibe` untouched                                                                                                    | The draft says `/vibe` is what the user still wants; a refactor of it is risk with no user-visible gain. Commands cannot load another command's text                                                                                                                                                                              | Move the self-interview into a `vibe-workflow` section both commands cite                                                                                          |
| Plan-file shape                                         | `/vibe`'s shape, `## Decisions taken autonomously` included, without the `**Run:**` marker                                                     | `/bulk` refuses any plan with a marker. The decisions section is where `/bulk` builders and reviewers already look                                                                                                                                                                                                                | A `**Run:**` or `**Planned by:**` header line (the header block is parsed by `roadmap.py` and §9; a new line has no consumer)                                      |
| Pin the planning model?                                 | No `model:` key; the user switches with `/model`, and the hand-off says when                                                                   | The draft says "a big model *like* Fable", so the model is chosen case by case. A pinned ID ages, may be unavailable on the account, and no house command pins one                                                                                                                                                                | `model: claude-fable-5-2` in the frontmatter                                                                                                                       |
| Plan mode                                               | Stop with a message                                                                                                                            | It never asks, and `ExitPlanMode` is an approval request; `/vibe` stops the same way                                                                                                                                                                                                                                              | Present the summary and call `ExitPlanMode` as `/interview` does                                                                                                   |
| Dirty tree or no git repository                         | Not a stop                                                                                                                                     | Nothing is committed. The hand-off lists the exact paths to stage, and `/bulk` checks the tree itself later                                                                                                                                                                                                                       | Refuse like `/vibe` (a planning-only command does not need a clean tree)                                                                                           |
| Code-review input                                       | `CODE-REVIEW` item, every finding a severity-ordered phase                                                                                     | Same rule as `/vibe`. Dropping a finding is the user's call at review time (`set-status … ABANDONED`)                                                                                                                                                                                                                             | Drop Low findings automatically                                                                                                                                    |
| Plan detail                                             | Explicit write-for-the-builder rule (paths, members/sections, checkable criteria, no open decision)                                            | The draft's point is a smaller model building without asking; a vague plan pushes decisions onto it                                                                                                                                                                                                                               | Rely on the house plan shape alone                                                                                                                                 |
| What the update scripts need                            | No code change; PHASE02 proves both install the new command, dry and real, against throwaway targets                                           | Both glob `commands/*.md`. Planning dry runs listed every command on both platforms. An edit would be churn and a hard-coded list a regression                                                                                                                                                                                    | Hard-coding command names; adding a version or a list to the scripts                                                                                               |
| Version bumps                                           | New command 1.0.0; `bulk.md` 5.1.2, `vibe-workflow` 7.2.1, `dev-workflow` 9.2.1 (patch: rewording, no behaviour change)                        | README *Maintaining*: bump with every change                                                                                                                                                                                                                                                                                      | Minor bumps (no existing behaviour changes)                                                                                                                        |
| Phasing                                                 | PHASE01 command + cross-references; PHASE02 README + script checks                                                                             | Each about 30 minutes of review. The toolchain is consistent after PHASE01; the README and its evidence land together                                                                                                                                                                                                             | One phase; a third, README-only phase                                                                                                                              |
