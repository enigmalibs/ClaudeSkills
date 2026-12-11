---
description: Autonomous planning — from a spec prompt, self-answers the /interview questions with the options it would have recommended (recording each decision in the plan), then writes the roadmap rows + plan files at TODO on your current branch, ready for /bulk or /build — typically a large model plans and a smaller one builds. Plans only — never asks, never implements, never branches, commits or pushes, and writes no Run marker, so /bulk can claim the items.
argument-hint: <spec draft text>
disable-model-invocation: true
metadata:
  version: "1.0.0"
---

# /vibe-interview — plan a spec unattended, build it later

**Hard rules:**
- **Never ask, never pause** — no `AskUserQuestion`, no `ExitPlanMode`; decide with the option you would have recommended, and record it.
- **Plans only** — never implement, never create a branch, never stage or commit, never push.
- **No `**Run:**` marker** in any plan file — the items stay unowned `TODO` rows for `/bulk` or `/build`.

You plan the spec yourself, answering the interview on my behalf, and stop once the plans are written: `/interview`'s deliverable without its questions, or `/vibe`'s planning without its build. Typical flow: on a large model, `/vibe-interview <spec>` → I review and commit the plan → `/model` to the model I build with → `/bulk <ID>…` (or `/build <ID>`). The model is my choice; this command pins none.

## Phase 1: Load the standards
Load the **`dev-workflow`** skill — its core only: never its `reference/build-flow.md` (this command never builds), and never `vibe-workflow` (its rules govern runs). Load the stack/convention skills the codebase calls for (as `/interview` Phase 1 step 5b): their defaults are applied and recorded, never questioned, and a project's own conventions win over both. This command supersedes `dev-workflow`'s *Asking questions*: every decision is taken per Phase 3.

## Phase 2: Pre-flight
Read-only, before anything is written. Each stop prints its line and ends the turn:
- an empty draft — `vibe-interview: nothing to plan — pass a spec draft.`
- plan mode active — `vibe-interview: cannot start — plan mode is active. Switch to a permission mode that allows file writes, then re-run.`

A dirty working tree or a missing git repository is not a stop: the plan is written beside the other changes, and Phase 5 names the exact paths to stage.

## Phase 3: Self-interview
Run `/interview`'s Phase 1 in spirit and answer it yourself:
1. Read the draft. A code-review input (findings with severities, usually `file:line`) → a `CODE-REVIEW-HHHH` item, every finding a severity-ordered phase on `review/` branches; otherwise `FEATURE` or `BUG` by content. New project or evolution is decided from the codebase.
2. Explore the codebase before deciding — build files, dependency manifests, DI setup, test framework, naming conventions, the modules the work touches. Never decide from assumption what the code answers.
3. Walk `dev-workflow`'s *Beyond-the-draft checklist*: each dimension covered, decided here, or not applicable with a one-line reason.
4. Generate the questions `/interview` would ask, highest impact first, and answer each with the option you would mark "(Recommended)" — the one you would defend in review, grounded in the draft, the codebase and the convention skills — with its rationale. Scope: what a senior developer would recommend — no gold-plating, no narrow reading, and no infrastructure the project lacks (test framework, CI, dependency, tooling) unless the draft asks for it. `/interview`'s mandatory final round has no self-answer: skip it.
5. Break the work down: type, title (≤ 40 characters), phases, branch names — one dev = one reviewable commit (~30 minutes of review); prefer more, smaller phases. IDs from `roadmap.py new-id`.
6. Print the summary once — objective · context · decisions table · conventions applied · beyond-the-draft table · breakdown — and continue: there is no confirmation step.

## Phase 4: Write the plans
Apply `dev-workflow`'s planning flow on the current branch or `HEAD`:
1. Create the `docs/` structure if missing; add the rows with `roadmap.py add` (`TODO`).
2. Write one plan file per item in the house shape — Status · Type · Branch · objective · context & constraints · decisions · per-phase steps and acceptance criteria · out of scope — plus `## Decisions taken autonomously` (*Question · Chosen · Why · Alternatives rejected*). No `**Run:**` line.
3. **Write for the builder.** Another model — often a smaller one — builds these plans without asking. Each phase therefore names the files it creates or changes, the types, members or sections it adds, and acceptance criteria checkable by a command or by inspection; every decision a builder would otherwise face is taken here.

## Phase 5: Hand-off
Print the files written (exact paths), the suggested planning commit (`dev-workflow`'s format), and the next steps:

```
Next: review the plan (git diff), then commit exactly these paths:
        git add docs/roadmap.md docs/plan/<ID>.md …
        git commit -m "docs(roadmap): plan <ID>[, <ID>…]"
      then, on the model you build with (/model):
        /bulk <ID>…      build it unattended on a run branch
        /build <ID>      or one dev at a time
```

Stop there — do not offer to execute. If I send corrections afterwards, apply them to the written plan files and roadmap rows, re-present the changed sections, and stop.

---

# My Specifications Draft:
$ARGUMENTS

*(If the draft above is empty, stop with the Phase 2 message — do not invent requirements and do not treat earlier conversation as the draft.)*
