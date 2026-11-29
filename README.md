# Math Tutor

**Version 1.0** (November 28, 2026). See [CHANGELOG.md](CHANGELOG.md).

A math tutor that teaches instead of handing out answers. Type a problem or snap a photo of homework, and Math Tutor walks you through it with hints, checks your answers, and keeps the full solution locked until you get it right.

One HTML file. Runs as a Claude artifact on phone, tablet and computer, in light and dark.

![Math Tutor on a computer](docs/desktop-light.png)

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

## Get it running

Math Tutor needs Claude to read photos, write lessons and give hints, so it runs as a **Claude artifact**.

**One click:** [**Make my copy in Claude**](https://claude.ai/new?q=Make%20me%20my%20own%20copy%20of%20Math%20Tutor%20from%20https%3A%2F%2Fgithub.com%2Fspreck79%2Fmath-tutor%20.%20Clone%20it%20%28git%20clone%20--depth%201%20https%3A%2F%2Fgithub.com%2Fspreck79%2Fmath-tutor%29%2C%20then%20publish%20its%20index.html%20from%20disk%2C%20unchanged%2C%20as%20a%20new%20artifact%20titled%20%22Math%20Tutor%22%2C%20and%20declare%20the%20capabilities%20exactly%20as%20listed%20in%20its%20capabilities.json.%20Do%20not%20rewrite%2C%20retype%20or%20%22improve%22%20the%20file.%20When%20it%20is%20done%2C%20give%20me%20the%20link.)

Opens Claude with the setup message filled in. Press send. Claude copies the files from this repo and publishes your own Math Tutor. Needs a Claude account with **Code execution and file creation** on.

**By hand** (if the link doesn't work):

1. Download `index.html` and `capabilities.json` from this repo.
2. In a Claude chat, attach both files and say:
   > Publish index.html as an artifact titled "Math Tutor" and declare the capabilities in capabilities.json.
3. Open the artifact. That's it.

**Step-by-step guide:** see [INSTALL.md](INSTALL.md) for making your copy, sharing it, installing it as a Mac or Windows app, and adding it to an iPhone or Android home screen.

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

See `HANDOFF.md` for how the code is put together.

## Screens

| Phone | Dark |
| --- | --- |
| ![Phone](docs/phone-light.png) | ![Dark mode](docs/desktop-dark.png) |

---

Code: MIT License, © 2026 spreck79. A side quest by [spreck79](https://spreck79.com).
