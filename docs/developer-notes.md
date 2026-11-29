# Math Tutor: developer notes

For version 1.0.1. The version shows in the app under **About answers** and in the comment at the top of `page/index.html`. Bump both, and add an entry to `docs/changelog.md`, for each release.

For anyone (person or Claude) changing the code. Everything lives in `page/index.html`: markup, CSS and JavaScript, with no build step.

## Layout of `index.html`

1. **`<head>`**
   - The MIT notice in a comment.
   - The theme script. It sets `data-theme` to `prairie` or `dark` before any CSS loads, following the system setting unless the person picked one.
   - The desktop-app manifest (`full-access`, for folder grading).
   - Google Fonts: Caveat for the teacher's pen, STIX Two Text for math.
2. **`<style>`** is in layers, and later rules win:
   - Base layout and the three screen sizes:
     - 1100px and wider: a left rail.
     - 641 to 1099px: one row of sections.
     - 640px and narrower: a bottom tab bar.
   - The notebook look. Each colour has one meaning:
     - `--given` for numbers you're given
     - `--unknown` for the unknown and the answer
     - `--greenpen` for correct
     - `--redpen` for wrong
     - `--hl` for the highlighter
   - Feature styles: Homework, Teacher, math keys, grading.
   - **Last block: spreck79 Prairie and Prairie dark.** The `--s79-*` tokens, mapped onto the app's own variables. Change colours here.
3. **Markup.** One `<section class="panel">` per section: Ask (`panel-ask`), Homework (`panel-homework`), Topics, the Calculators tabs (`panel-arith`, `-algebra`, `-equations`, `-calculus`, `-series`, `-matrix`) and Teacher (`panel-docs`).
4. **Script.**
   - **`E`** is the math engine, wrapping math.js and nerdamer. It provides `evaluate`, `solve`, `equivalent`, `compareValues` (with rounding rules in `roundOk`) and `ctx`.
   - **The app** (one IIFE), in this order:
     - Visual helpers: colouring math, number lines, graphs and diagrams.
     - Calculator runners: `runArith`, `runAlgebra`, `runEquations`, `runCalculus`, `runSeries`, `runMatrix`.
     - **Answer reading** (`tidyTyping`, `wordsToNumbers`, `cleanAnswer`): every answer box goes through it.
     - Inequalities: `ineqEngine` and `ineqGrade`.
     - The tutor, `startOwnProblem`. It is used by Ask, Homework and Topics, with options for the target box, label, callbacks and the "Show me how" button.
     - Sync (`SYNC`, `syncInit`, the `kv*` functions).
     - Homework (`hw*`).
     - Topics.
     - Teacher's file pipeline. `runDocument` builds the prompt and asks Claude for answers and marks. A plan for each format (`planImage`, `planPdf`, `planOffice`, `planXlsx`, `planText`) then writes the marks into the file. `runFolder` grades a batch.
     - Math keys (touch screens only).
     - Desktop app helpers.
     - Routing (`selectTab`, hash links like `#homework`, `#topics`, `#teacher`).

## Where data is kept

Nothing personal is in the file. A new copy starts empty.

**On the device (localStorage):**

| Key | What |
| --- | --- |
| `mathtutor.homework.v1` | Homework sets and each problem's status (cached; synced) |
| `mathtutor.topics.v2` | Added topics, written lessons, practice problems (cached; synced) |
| `mathtutor.progress.v1` | Progress squares (cached; synced) |
| `mathtutor.sync.v1` | When topics and progress last changed, for merging |
| `mathtutor.level`, `mathtutor.topic` | Last level and topic picked |
| `mathtutor.mathpad` | Keyboard or math pad, as last used |
| `mathtutor.pin`, `mathtutor.unlocked` | PIN fallback when the online store isn't available |
| `s79-theme` | Light or dark, if picked by hand |

**In the artifact's online store (`db`):**

| Path | What |
| --- | --- |
| `settings/lock` | The Teacher PIN, hashed. Only the owner can write it. |
| `data/users/<id>/hw-<setId>` | One homework set. Private to each person. |
| `data/users/<id>/kv-topics`, `kv-topics-<n>` | Topics, split into parts under 180 KB. |
| `data/users/<id>/kv-progress`, `kv-progress-<n>` | Progress. |

Storage merge rules:

- The newer copy wins.
- On a person's first visit, both copies are merged.
- A homework set removed on one device is removed everywhere.

Browser storage can come back empty after a new version is published, so the online copy is what keeps work through updates.

## Capabilities

`capabilities.json` is the exact declaration, and README.md says what each one is for. If you publish without `sample`, everything Claude does stops working: photos, lessons, hints and grading. The math engine keeps working.

## Things to know

- **The PIN is a speed bump.** The hashed PIN in `settings/lock` can be read by anyone who can open the artifact, and a 4-digit PIN is quick to guess. For real control, gate Teacher on `user.isOwner()`.
- **Answer reading was tested against 1,157 student-style answers** typed into Ask, Calculators and Topics. Change `cleanAnswer` carefully: one rule can break another (for example, "seconds" once read as `sec(onds)`).
- **Rounding rules** (`roundOk`):
  - At least 2 significant figures.
  - Money to the cent.
  - Whole numbers only for answers of 10 or more.
  - Truncating is fine after 3 or more decimals.
  - "Simplest form" questions reject decimals and roots that aren't simplified.
- **Old connector code:** Egnyte and SharePoint links are no longer used (`mcpApi` is always null), but the functions are still there. They are safe to remove.
- **Needs checking on real devices:**
  - The math keys with an iPhone keyboard.
  - Save to Photos (the iPhone share sheet).
  - Folder grading in the installed desktop app.
  - Claude's grading on real handwriting.

## Releases

Keep the version label short and plain when you republish (for example "Homework tab", "Reads how students type"). The artifact keeps every earlier version, so any of them can be restored.
