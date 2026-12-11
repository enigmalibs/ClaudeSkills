# FEATURE-15FD — Claude Code repository icon

## Summary

This repository now has an icon, `assets/icon.svg`. It is original artwork: a white terminal prompt `>` and a six-ray asterisk on a `#D97757` rounded tile, standing for Claude Code. It uses only the SVG subset Enigma.GitClient reads, so the client can show it on the repository's tile. Enigma.GitClient does not look inside a repository for an icon, so the README now says where the icon is and how to pick it: right-click the tile → *Choose an icon…*. It also says that the client keeps a copy.

## Files/modules touched

- Created: `assets/icon.svg`, `docs/done/FEATURE-15FD.md`
- Modified: `README.md`, `docs/roadmap.md`, `docs/plan/FEATURE-15FD.md`

## Deviations & follow-ups

- Plan drift, adapted:
  - The plan gave this single-phase item a `PHASE01` section with its own Status line, which `roadmap.py set-status` does not flip. It is now `## Phase — single: icon and README note`, the house single-phase shape (as `FEATURE-F1BC`).
  - The plan expected "4" parsed layers for "the tile, the chevron and three rays". That list counts 5, and 5 is what the parser reports. The plan now says 5.
- The README tree names `assets/icon.svg` as a single entry (in the style of `linux/update.sh`), not as an `assets/` line with a separate comment.
- Contrast, for the record: the white marks on the tile are 3.12:1, which meets the criterion. The tile itself is 5.22:1 against a `#202020` dark page and 2.81:1 against a `#F3F3F3` light page. The marks carry the shape, so this is not a criterion. A darker tile would fix it, but at the cost of the recognisable accent colour.
- Follow-up, optional and outside this repository: Enigma.GitClient could pick up a repository's `assets/icon.svg` (or a list of conventional names) when the user has chosen no icon.
- The working tree checks files out with CRLF (no `.gitattributes`), and the new files show Git's "LF will be replaced by CRLF" warning. As before, normalizing is the user's call.

## Decisions taken at build time

| Question                 | Chosen                                                                                          | Why                                                                                                                                         |
|--------------------------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Exact geometry           | 64-unit grid, strokes 6 wide; chevron `13,20 25,32 13,44`; asterisk centre `(43,32)`, radius 11 | Gives 2.5 units between the outer edges, 4 between the nearest strokes and 8.5 or more to the tile edge. The group is centred within 1 unit |
| Shared stroke attributes | One `<g>` carrying `fill="none"` and the stroke attributes                                      | The parser inherits presentation attributes from `<g>`; the harness shows each line with its stroke and `fill=none`                         |
| `<title>`                | `ClaudeSkills`                                                                                  | Names the repository the icon stands for. The parser skips `<title>`                                                                        |
| Harness packages         | Avalonia / Headless / Skia 12.1.4, Enigma.Icons.Avalonia 1.0.0, restored from the NuGet cache   | The set GitClient builds against; nothing was built or written in GitClient's or Enigma.Icons' folders                                      |

## Build/test evidence

Nothing in this repository is built. The run's baseline was taken on `feature/2026-12-11-claude-code-icon` after the planning commit: `py -3 -B -m unittest discover -s skills/dev-workflow/scripts` 51 tests OK, and `… -s skills/html-report/scripts` 34 tests OK. Both gave the same results after the change. Pre-existing warnings and failures: none.

Scratch harness (not committed; .NET SDK 10.0.401, headless Avalonia with Skia drawing). It compiles GitClient's own `src/Enigma.GitClient.Desktop/Services/RepositoryIconImages.cs` as a linked file and was run on `assets/icon.svg`:

```
bytes = 478 (GitClient SVG cap 1048576)
CanDecode = True
Image = DrawingImage 64, 64; Glyph = null
viewBox = 0 0 64 64; layers = 5
  filled=True  fill=#D97757 stroked=False                                     (the tile, rx 14 as four arcs)
  filled=False fill=none    stroked=True stroke=#FFFFFF width=6 cap=Round join=Round   × 4 (chevron, three rays)
```

- The 24, 48 and 256 px renders were inspected, together with the 24 px tile magnified 8× on a dark (`#202020`) and a light (`#F3F3F3`) page. The chevron and the asterisk stay separate at 24 px, nothing is clipped, and the tile reads on both themes.
- `grep -nE 'style=|class=|<defs|<use|Gradient|<text|<image|clipPath|<mask|<filter|-opacity|<!DOCTYPE|<\?xml' assets/icon.svg` printed nothing. `xml.dom.minidom` parses the file as well-formed XML.
- Contrast, computed from WCAG relative luminance: white on `#D97757` is 3.12:1, which meets the 3:1 minimum for graphics. The rejected ivory `#FAF9F5` would have been 2.96:1.
- The README tree's comment column is still aligned at character 33. The decisions table in the plan is padded to 668 characters on every row. `roadmap.py fmt --check` passes.
- Doc sweep (§7): the README was the only doc this dev affected, and the plan's step 3 already covers it. There was nothing else to edit.
