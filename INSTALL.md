# Install Math Tutor

Math Tutor runs as a **Claude artifact**: a web page that lives in your Claude account and can use Claude to read photos, give hints and grade. This guide covers:

1. [Make your own copy](#1-make-your-own-copy)
2. [Share it](#2-share-it-optional)
3. [Install it as a desktop app (Mac or Windows)](#3-install-it-as-a-desktop-app-mac-or-windows)
4. [Add it to an iPhone or iPad home screen](#4-add-it-to-an-iphone-or-ipad-home-screen)
5. [Add it to an Android home screen](#5-add-it-to-an-android-home-screen)
6. [Updating your copy](#6-updating-your-copy)

---

## 1. Make your own copy

**You need:** a Claude account (any plan) and **Code execution and file creation** turned on.
Turn it on in **Settings > Capabilities** (Free, Pro, Max), or ask your admin to turn it on in **Organization settings > Capabilities** (Team, Enterprise).

### Fastest: one click

1. Click [**Make my copy in Claude**](https://claude.ai/new?q=Make%20me%20my%20own%20copy%20of%20Math%20Tutor%20from%20https%3A%2F%2Fgithub.com%2Fspreck79%2Fmath-tutor%20.%20Clone%20it%20%28git%20clone%20--depth%201%20https%3A%2F%2Fgithub.com%2Fspreck79%2Fmath-tutor%29%2C%20then%20publish%20its%20index.html%20from%20disk%2C%20unchanged%2C%20as%20a%20new%20artifact%20titled%20%22Math%20Tutor%22%2C%20and%20declare%20the%20capabilities%20exactly%20as%20listed%20in%20its%20capabilities.json.%20Do%20not%20rewrite%2C%20retype%20or%20%22improve%22%20the%20file.%20When%20it%20is%20done%2C%20give%20me%20the%20link.). Claude opens with this message filled in:

   > Make me my own copy of Math Tutor from https://github.com/spreck79/math-tutor . Clone it (git clone --depth 1 https://github.com/spreck79/math-tutor), then publish its index.html from disk, unchanged, as a new artifact titled "Math Tutor", and declare the capabilities exactly as listed in its capabilities.json. Do not rewrite, retype or "improve" the file. When it is done, give me the link.

2. Press **send**. Claude copies the files from GitHub and publishes your artifact.
3. Open the link Claude gives you. You'll find it later in the **Artifacts** tab.

On a phone the link opens the Claude app or claude.ai. Long links sometimes lose the message; if the box is empty, use the by-hand steps.

### By hand

1. Download two files from this repo: `index.html` and `capabilities.json`.
   - On GitHub: open each file, then click the **Download raw file** button. Or use **Code > Download ZIP** and unzip it.
2. Open [claude.ai](https://claude.ai) (or the Claude desktop app) and start a new chat.
3. Attach both files and send this message:

   > Publish index.html as an artifact titled "Math Tutor" and declare the capabilities in capabilities.json.

4. Claude publishes it and shows a card with the link. Open it.

**Your copy starts empty:** no homework, no topics, no progress, no PIN. The first person to open **Teacher** picks a 4-digit PIN.

**Tip:** if Claude asks about permissions or capabilities, say yes to the ones in `capabilities.json` (photos/files for Claude to read, saving, downloads, desktop). Without them, photo reading, sync and folder grading won't work.

---

## 2. Share it (optional)

Do this on **claude.ai in a browser or the desktop app**. The iPhone and Android Claude apps can't change sharing settings.

1. Open the artifact and click **Share**.
2. Under **Who has access**, pick who can open it (anyone with the link, your organization, or specific people by email, depending on your plan).
3. Copy the link and send it.

For students, see "Sharing with students" in the [README](README.md): give each student their own Claude account so their homework and progress save to their account.

---

## 3. Install it as a desktop app (Mac or Windows)

An installed artifact gets its own window and icon and opens like any other app. It updates by itself whenever the artifact changes.

**You need:**
- **Claude for Mac or Claude for Windows**, version **6.28899.0 or later**. Get it at [claude.com/download](https://claude.com/download). Update it if you already have it.
- This feature is in **beta**. It is **not available on Linux, the web, or phones**.
- On **Team or Enterprise** plans, an admin may need to allow it (**Organization settings > Artifacts > Install as app**).

**Steps:**
1. Open the Claude desktop app and sign in.
2. Open the Math Tutor artifact **in the main Claude window** (Artifacts tab, or the link).
3. Open the artifact's **title menu**, or **right-click** the artifact. (It's also in the **Share** menu.)
4. Choose **Install as app**.
5. Choose **Install** to confirm.

Math Tutor now shows in your **Applications** folder / Dock (Mac) or **Start menu** (Windows). Pin it to the Dock or taskbar like any app.

**Good to know:**
- You must be **online and signed in to Claude Desktop** to open it.
- **Folder grading** (Teacher > paste a folder path) only works in the installed app. The first time, it asks permission to read and write files on your computer. Allow it to let it save graded papers into a `Graded`, `Checked` or `Solved` subfolder next to the originals. You choose how much to allow, and you can change it later.
- To remove it, uninstall it like any app, or use the same menu in Claude.

---

## 4. Add it to an iPhone or iPad home screen

There's no installed app on iPhone yet, but you have two easy options.

### Option A: Claude app (easiest)
1. Install the **Claude** app from the App Store and sign in.
2. Tap the **Artifacts** tab and open **Math Tutor**.
3. Your homework, topics and progress sync with your account, so it's the same as on the computer.

### Option B: Home screen shortcut (Safari)
1. Open **Safari** (not Chrome) and go to [claude.ai](https://claude.ai). **Sign in.**
2. Open your Math Tutor link (copy it from **Share** on a computer, or from the Artifacts tab).
3. Tap the **Share** button (square with an up arrow). On newer iOS it may be under the **⋯** menu.
4. Scroll down and tap **Add to Home Screen**.
5. Name it **Math Tutor** and tap **Add**.

**Good to know:**
- It's a shortcut to the web page, so it needs internet, and you must stay signed in to claude.ai in Safari.
- The icon may show Claude's icon or a screenshot instead of the Math Tutor icon. That's normal.
- If it opens a sign-in page, sign in once in Safari, then open the shortcut again.
- The math keys strip appears under the answer box when you tap into it. Tap **123** for the full math pad, and **ABC** to get the keyboard back.

---

## 5. Add it to an Android home screen

### Option A: Claude app (easiest)
1. Install the **Claude** app from Google Play and sign in.
2. Tap the **Artifacts** tab and open **Math Tutor**.

### Option B: Home screen shortcut (Chrome)
1. Open **Chrome** and go to [claude.ai](https://claude.ai). **Sign in.**
2. Open your Math Tutor link.
3. Tap the **⋮** menu (top right).
4. Tap **Add to Home screen** (on some phones: **Install app**, or **Add to home screen > Create shortcut**).
5. Name it **Math Tutor** and tap **Add**. Drag it where you want, or tap **Add automatically**.

**Other browsers:** Samsung Internet: **☰ menu > Add page to > Home screen**. Firefox: **⋮ > Add to Home screen**.

**Good to know:** same as iPhone. It needs internet and a signed-in browser, and the icon may be Claude's.

---

## 6. Updating your copy

When this repo gets a new `index.html`:

1. Open the chat where you made your artifact (or a new chat).
2. Attach the new `index.html` and say:

   > Publish this index.html as a new version of my "Math Tutor" artifact. Keep the capabilities.

3. Desktop apps and home screen shortcuts pick up the new version on their own.

Saved homework, topics and progress are kept in your account and **survive updates**. Work saved by a Viewer (on one device only) may not.

---

### Help

| Problem | Fix |
| --- | --- |
| Claude says it can't publish | Turn on **Code execution and file creation** (step 1). |
| Photos won't read, no hints | Capabilities weren't declared. Ask Claude: "Declare the capabilities in capabilities.json for my Math Tutor artifact." |
| No **Install as app** option | Update Claude Desktop to 6.28899.0+, open the artifact in the main window, check your plan's admin setting. Not on Linux. |
| Home screen shortcut asks to sign in | Sign in to claude.ai in that same browser (Safari on iPhone, Chrome on Android). |
| Folder grading does nothing | It only works in the installed desktop app, after you allow file access. |

Steps follow Claude's help pages as of November 2026: [Install an artifact as an app](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app), [Share artifacts](https://support.claude.com/en/articles/9547008-share-artifacts), [What are artifacts](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them). Menus can move. If a step doesn't match, check those pages.
