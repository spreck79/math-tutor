# Math Tutor

**Version 1.0.1** (November 29, 2026). See [the changelog](docs/changelog.md).

A math tutor that teaches instead of handing out answers. Type a problem or snap a photo of homework, and Math Tutor walks you through it with hints, checks your answers, and keeps the full solution locked until you get it right.

One HTML file. Runs as a Claude artifact on phone, tablet and computer, in light and dark.

![Math Tutor on a computer](docs/screenshots/desktop-light.png)

## What it does

| Section | For | What it does |
| --- | --- | --- |
| **Ask** | Students | Type any problem in words or symbols. Try an answer, get hints, check as often as you like. |
| **Homework** | Students | Take a photo or upload homework. Each problem becomes a card you solve one at a time. "Check my work" points to the first mistake without giving the answer away. Progress is saved for 30 days. |
| **Topics** | Students | 25 built-in topics with lessons at Beginner, Intermediate and Advanced, plus practice problems. Add your own topic and Claude writes its lesson. |
| **Calculators** | Everyone | Arithmetic, algebra, equations and inequalities, calculus, series and matrices. Check your own answer, with hints first. |
| **Teacher** | Parents and teachers | Locked with a PIN. Solve, check or grade worksheets, tests and whole folders, marked right on the paper in pen, with a score and notes. |

Also:

- **Math keys on phones.** A key row under the answer box (x, ², √, π, brackets) and a full math pad.
- **Reads answers the way students type them.** For example `x = 4`, `four`, `48 1/2`, `±3`, `no solution`, `x > 4`, `25 m` and `$59.50`.
- **Saves to your Claude account.** Homework, topics and progress follow you between devices and through updates.
- **Desktop app.** Install it from the Claude desktop app to grade a whole folder of papers into a "Graded" subfolder.

## What's in this repo

| Folder | What's there |
| --- | --- |
| `page/` | The app: `index.html` and `capabilities.json`. This is what gets published as the artifact. |
| `docs/` | The [install guide](docs/install.md), [changelog](docs/changelog.md), [developer notes](docs/developer-notes.md) and screenshots |
| `assets/` | The Math Tutor icon (light and dark) and design previews |

## Get it running

Math Tutor needs Claude to read photos, write lessons and give hints, so it runs as a **Claude artifact**.

**Copy and paste:** start a new chat in Claude, paste this, and press send:

```
Make me my own copy of Math Tutor from https://github.com/spreck79/math-tutor . Clone it (git clone --depth 1 https://github.com/spreck79/math-tutor), then publish its page/index.html from disk, unchanged, as a new artifact titled "Math Tutor", and declare the capabilities exactly as listed in its page/capabilities.json. Do not rewrite, retype or "improve" the file. When it is done, give me the link.
```

Claude copies the files from this repo and publishes your own Math Tutor, then gives you the link. Needs a Claude account with **Code execution and file creation** on.

**By hand** (if that doesn't work):

1. Download `page/index.html` and `page/capabilities.json` from this repo.
2. In a Claude chat, attach both files and say:
   > Publish index.html as an artifact titled "Math Tutor" and declare the capabilities in capabilities.json.
3. Open the artifact. That's it.

**Step-by-step guide:** see [the install guide](docs/install.md) for making your copy, sharing it, installing it as a Mac or Windows app, and adding it to an iPhone or Android home screen.

**What starts empty:** your copy has no homework, no added topics, no progress and no PIN. The first time someone opens Teacher, they pick a 4-digit PIN.

**Without Claude:** if the page is opened in a plain browser, the math engine still works (Ask with typed problems, Calculators, built-in practice). Reading photos, lessons, hints and grading need Claude.

### What each capability is for

| Capability | Used for |
| --- | --- |
| `sample` (with images) | Claude reads homework photos and files, writes lessons and hints, and grades papers |
| `db` | Saves the Teacher PIN (`settings/lock`, only the owner can change it), and each person's own homework, topics and progress (private to each person) |
| `user` | Knows who is signed in, so each person's saved work stays their own |
| `downloads` | Saves marked-up papers and pictures |
| `desktop` | Lets it install as a desktop app, and read and write folders on that computer for folder grading |

## Sharing with students

- **Give each student their own Claude account**, and share your Math Tutor with them as a **Contributor**. Their homework and progress are then saved to their account. A Viewer can still use it, but their work stays on that one device.
- **The PIN is a light lock, not real security.** Anyone who can read code can get around it. The real control is accounts: you own the artifact, and students use their own accounts.
- **Answers are inside the page**, because the page checks work on the device. A determined student with developer tools could find them. The tutor is built to teach, and showing work on paper is still the real check.

## Privacy

- Everything a person saves is kept in their own private space in the artifact's storage, plus their browser. Nothing is sent anywhere else.
- Photos and files go to Claude only to be read. They are not stored.
- Pages you grade stay on your device, or in the folder you picked.

## Make it yours

The code is MIT licensed (see `LICENSE`). The **spreck79** name, logo, the Math Tutor icon and the "A side quest by" badge are **not** covered. If you publish your own version:

- Change the title and the header name.
- Replace the icon: the `<link rel="icon">` in `<head>`, the two `<span class="logo">` SVGs in the header, and `drawAppIcon()` for the desktop app.
- Remove the side-quest badge (`<div class="s79-credit">` in the footer).
- Colours are CSS variables in the last `<style>` block (`--s79-*`), in light and dark.

See [the developer notes](docs/developer-notes.md) for how the code is put together.

## Screens

| Phone | Dark |
| --- | --- |
| ![Phone](docs/screenshots/phone-light.png) | ![Dark mode](docs/screenshots/desktop-dark.png) |

---

Code: MIT License, © 2026 spreck79. A side quest by [spreck79](https://spreck79.com).
