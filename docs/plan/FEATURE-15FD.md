**Status:** TODO
**Type:** FEATURE (single phase)
**Branch:** feature/feature-15fd-claude-code-icon
**Run:** feature/2026-12-11-claude-code-icon

# FEATURE-15FD — Claude Code repository icon

## Objective

Commit an icon that stands for Claude Code to this repository, so that Enigma.GitClient can show it on this repository's tile in place of the folder glyph. Document where the icon is and how to give it to the client.

## Context & constraints

- **How Enigma.GitClient takes an icon** (`C:\Dev\EnigmaLibs\Enigma.GitClient`, read at planning time):
  - It does not look inside a repository. Right-click a repository's tile, choose *Choose an icon…* (`RepositoriesPageView.axaml`), and pick a file in the file picker (`RepositoriesPageViewModel.OnChooseIconAsync`).
  - `RepositoryIconStore.SetAsync` keeps a **copy** under `<config>/repository-icons/<hash>.<ext>`. Editing the file in the repo later does not change the tile: choose it again.
  - Kinds taken: `.png .jpg .jpeg .bmp .gif .ico .webp .svg`. An SVG may be at most 1 MB, a picture 10 MB. A file is stored only if `RepositoryIconImages.CanDecode` reads it.
  - SVG goes through `Enigma.Icons`' `SvgIconParser`, which reads paths, the basic shapes (`rect` with `rx`/`ry`, `circle`, `ellipse`, `line`, `polyline`, `polygon`), `g`, `transform`, `opacity`, `fill`, `fill-rule`, `stroke`, `stroke-width`, `stroke-linecap`, `stroke-linejoin` and `viewBox`. It skips `title`/`desc`/`metadata`. It does **not** draw gradients, `clipPath`, `mask`, `defs`/`use`/`symbol`, `text`, `image`, filters, `fill-opacity`/`stroke-opacity`, or `style="…"`. A `style` attribute loses its paint silently: the shape is kept, its colour is not. DTDs are refused.
  - An SVG in which some layer names its own colour is drawn as is (`RepositoryIconArt.Image`). One that names no colour becomes a glyph tinted with the theme's foreground (`RepositoryIconArt.Glyph`).
  - The tile draws the icon at 24 px. Pictures are decoded 48 px wide.
- **This repository** has no build and no .NET project. Its only automated tests are the two Python suites (`skills/dev-workflow/scripts`, `skills/html-report/scripts`). The update scripts copy only `skills/*/` and `commands/*.md` (`scripts/linux/update.sh` lines 123–127, `scripts/windows/update.ps1` lines 167–168), so a new top-level folder is never installed into `~/.claude`.
- README *Maintaining this repository*: versions live in command/skill frontmatter. This item changes no command or skill, so nothing is bumped.
- Tooling on this machine: .NET SDK 10.0.401. The NuGet cache holds Avalonia, Avalonia.Headless and Avalonia.Skia 12.1.4, and Enigma.Icons.Avalonia 1.0.0, which is the set GitClient builds against. Python 3.15 has no PIL.

## Decisions

See *Decisions taken autonomously*. In short: original SVG artwork at `assets/icon.svg`, one file, drawn in its own colours in the subset GitClient reads. It is verified with GitClient's own decoder in a scratch harness that is not committed, and documented in the README.

## PHASE01 — Icon and README note

**Status:** TODO

### Steps

1. Create `assets/icon.svg` (UTF-8, no BOM, no XML declaration, no DTD), an original drawing:
   - `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" width="64" height="64">`, then `<title>ClaudeSkills</title>`;
   - a full-bleed rounded square, `<rect width="64" height="64" rx="14" fill="#D97757"/>`, Claude Code's accent colour;
   - a terminal prompt chevron in the left half: a `<polyline>` with `fill="none"`, `stroke="#FFFFFF"`, a stroke width of about 6, round caps and joins;
   - a six-ray asterisk in the right half, as in the `✻` the CLI prints in its banner: three `<line>`s through one centre at 0°, 60° and 120°, `stroke="#FFFFFF"`, round caps, the same stroke width as the chevron;
   - the shapes keep at least 2 viewBox units of clear space between them, and between them and the tile's edge;
   - presentation attributes only: no `style`, `class`, `defs`, gradient, `text`, `image`, `use`, `clipPath`, `mask` or filter.
2. Verify with a scratch harness in the session scratchpad. It is **not committed**, and nothing is written to the Enigma.GitClient or Enigma.Icons repositories.
   - Setup: a .NET 10 console project with `<Compile Include>` links to GitClient's `src/Enigma.GitClient.Desktop/Services/RepositoryIconImages.cs`, and package references to Avalonia, Avalonia.Headless and Avalonia.Skia 12.1.4 and Enigma.Icons.Avalonia 1.0.0.
   - Run it headless (Skia drawing). It must:
     - call `RepositoryIconImages.CanDecode(bytes, ".svg", out _)` and get `true`;
     - call `RepositoryIconImages.Decode`: `Image` is set and `Glyph` is `null` (drawn in its own colours);
     - call `SvgIconParser.Parse` and print the layers (expected 4: the tile, the chevron and three rays);
     - render the decoded image to 24×24, 48×48 and 256×256 PNGs in the scratchpad.
   - Inspect the PNGs: the chevron and the asterisk are distinct at 24 px, and nothing is cut off.
3. `README.md`:
   - The repository tree gains an `assets/` line after `scripts/`, aligned with the tree's comment column: `assets/  icon.svg — this repository's icon`.
   - *Maintaining this repository* gains a bullet, **The repository icon**. It says that `assets/icon.svg` is this repository's icon, drawn in the SVG subset Enigma.GitClient reads (shapes and strokes in presentation attributes; no `style`, gradients or text). To show it on the repository's tile, right-click the tile → *Choose an icon…* → pick the file. The client keeps a copy, so after a change to the file, choose it again.
4. No other file changes: no command or skill, no version bump, no change under `scripts/`.

### Acceptance criteria

- `assets/icon.svg` exists, is under 1 KB and well under GitClient's 1 MB SVG cap, and is well-formed XML with no DTD.
- `grep -nE 'style=|class=|<defs|<use|Gradient|<text|<image|clipPath|<mask|<filter|-opacity' assets/icon.svg` prints nothing.
- The harness in step 2 reports `CanDecode = true`, `Image` set, `Glyph` null, and 4 parsed layers. Its 24/48/256 px renders were inspected. The done doc records the output and the checks.
- Contrast, computed from WCAG relative luminance and recorded in the done doc: the white marks on the tile are at least 3:1 (non-text graphics).
- The README tree and *Maintaining this repository* carry the step 3 text, and the tree's comment column stays aligned.
- `git diff --stat` against the run branch lists only `assets/icon.svg`, `README.md`, the roadmap, this plan and `docs/done/FEATURE-15FD.md`.
- Both Python suites give the same results as the run's baseline.

## Out of scope

- Teaching Enigma.GitClient to find an icon inside a repository by itself (e.g. `assets/icon.svg` by convention). That is a GitClient feature, and a follow-up there if wanted.
- Anthropic's official Claude or Claude Code logo, or the CLI's mascot artwork.
- PNG, ICO or other raster exports; a dark-theme variant.
- Icons for the other EnigmaLibs repositories.
- Line-ending normalization.

## Decisions taken autonomously

| Question                      | Chosen                                                                                                                | Why                                                                                                                                                                                                                                                                                                                                                                                      | Alternatives rejected                                                                                                                 |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Generate the icon or get one? | Generate original artwork                                                                                             | The official Claude / Claude Code marks are Anthropic trademarks under brand guidelines, so they should not be committed to a third-party repo. An unattended run should not depend on fetching assets from the web. A drawing made here can also be held to the subset GitClient's parser reads. A downloaded logo typically uses gradients, `style` or `<defs>`, which GitClient drops | Download the official logo; hand-trace it (still the trademark); use the CLI's pixel-art mascot                                       |
| What says "Claude Code"?      | A terminal prompt `>` and a six-ray asterisk, white on a `#D97757` rounded tile                                       | Claude Code is a terminal tool, and its banner prints a `✻`. Its accent colour is this terracotta. Two bold shapes stay legible at the tile's 24 px                                                                                                                                                                                                                                      | The asterisk alone (reads as a generic star, not a CLI); `>_` with a cursor (a third element blurs at 24 px)                          |
| Own colours or theme-tinted?  | Own colours, on a tile of its own                                                                                     | GitClient draws an SVG that names a colour as it is, so the tile carries the identity and reads in both themes. A colourless glyph would be tinted with the theme's foreground and lose the brand colour                                                                                                                                                                                 | A monochrome `currentColor`-style glyph                                                                                               |
| Mark colour                   | `#FFFFFF`                                                                                                             | White on `#D97757` is about 3.1:1, which meets WCAG's 3:1 for graphics. Ivory `#FAF9F5` is about 2.97:1, just under                                                                                                                                                                                                                                                                      | Ivory `#FAF9F5`; darkening the tile (loses the recognisable accent)                                                                   |
| Format                        | One SVG                                                                                                               | GitClient reads SVG natively. It is text (diffable, under 1 KB) and sharp at any scale. A raster export needs a rasterizer the repository does not have                                                                                                                                                                                                                                  | PNG (binary, fixed size); ICO; SVG plus a PNG fallback (two sources to keep in step)                                                  |
| Where in the repository       | `assets/icon.svg`                                                                                                     | `assets/` is the common name for such files and keeps the root, which the README tree shows, to code folders. `icon.svg` names the file's role. A non-hidden folder shows in every file picker                                                                                                                                                                                           | Root `icon.svg` (clutters the root); `.github/` (hidden in GTK pickers on Linux; no GitHub folder here); `docs/` (the workflow's own) |
| How to verify it              | Scratch harness that compiles GitClient's own `RepositoryIconImages.cs` under headless Avalonia + Skia, not committed | It exercises the exact code that will read the file. All its packages are already cached. The repository has no .NET project, and adding one only for this check is infrastructure it lacks                                                                                                                                                                                              | Parser-only check (misses `Geometry.Parse`); browser preview only (a browser draws what GitClient drops); a committed test project    |
| Documentation                 | README tree line + a *Maintaining this repository* bullet                                                             | GitClient never finds the file by itself, so someone has to know where it is and how to pick it, and that the client keeps a copy                                                                                                                                                                                                                                                        | No docs; a separate `assets/README.md`                                                                                                |
| Phasing and versions          | One phase; no version bump                                                                                            | One small file and a README note is well under 30 minutes of review. No command or skill changes, and README versions only those                                                                                                                                                                                                                                                         | Separate icon and README phases                                                                                                       |
