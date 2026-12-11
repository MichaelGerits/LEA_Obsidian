# LEA Obsidian Vault — Complete Setup Guide for Windows 10/11

> **Audience:** People who have **never used [PERSON_NAME], GitHub, or Obsidian** before.
> **Goal:** Get the LEA Obsidian vault running on your machine with automatic sync so the whole team stays in sync — then never think about Git again.
> **Repository:** https://github.com/MichaelGerits/LEA_Obsidian

> 📸 **About the screenshots in this guide:** the two screenshots the maintainer supplied (Obsidian's vault launcher, and the opened vault) are embedded below as `assets/obsidian-open-vault.png` and `assets/obsidian-vault-overview.png`. If those files are missing from your copy, ask [PERSON_NAME] for them — he needs to save the chat attachments into the `assets/` folder in the repo (see the note at the very end of this guide).

---

## 📋 Table of Contents

1. [Prerequisites & Overview](#prerequisites--overview)
2. [Create a GitHub Account](#1-create-a-github-account)
3. [Install Git for Windows](#2-install-git-for-windows)
4. [Configure Git (One-Time Setup)](#3-configure-git-one-time-setup)
5. [Set Up Authentication with GitHub](#4-set-up-authentication-with-github)
6. [Get Added as a Collaborator](#5-get-added-as-a-collaborator)
7. [Clone the Repository](#6-clone-the-repository)
8. [Install Obsidian](#7-install-obsidian)
9. [Open the Vault in Obsidian](#8-open-the-vault-in-obsidian)
10. [Check the Plugins and Theme Are Enabled](#9-check-the-plugins-and-theme-are-enabled)
11. [Verify Auto-Sync — Do Not Change the Push Setting](#10-verify-auto-sync--do-not-change-the-push-setting)
12. [Verify Everything Works](#11-verify-everything-works)
12. [How You Will Actually Use the Vault](#12-how-you-will-actually-use-the-vault--read-this-last)
13. [Troubleshooting](#13-troubleshooting)

---

## Prerequisites & Overview

| Item | What You'll Do |
|------|----------------|
| **GitHub account** | Free at [github.com](https://github.com) — you give [PERSON_NAME] your username |
| **Git for Windows** | Installer from [git-scm.com](https://git-scm.com/download/win) |
| **Obsidian** | Free installer from [obsidian.md](https://obsidian.md/download) |
| **Repository** | `https://github.com/MichaelGerits/LEA_Obsidian` |
| **Vault folder** | Wherever you clone it (e.g. `Documents\LEA_Obsidian`) — your choice |

**Words you'll see, in plain English:**

- **Git** — a program that keeps copies of a folder and remembers how it changed.
- **GitHub** — a website that stores the team's copy of the folder online.
- **Repository / repo** — that folder. Here it is called `LEA_Obsidian`.
- **Clone** — download your own copy of the repo to your PC.
- **Vault** — what Obsidian calls an opened folder of notes. **The vault is the cloned `LEA_Obsidian` folder itself** (see Step 8 — there is a folder *inside* it also called `LEA-Obsidian`, and that is **not** the vault root).
- **Commit** — save a snapshot of your changes with a message.
- **Push / Pull** — upload your commits to GitHub / download everyone else's.

**How sync works:** the vault ships with the **Obsidian Git** plugin already configured (`.obsidian/plugins/obsidian-git/` in the repo). Once you open the vault:

- **Pulls** other people's changes every **5 minutes**, and once on startup.
- **Commits *and* pushes** your own changes every **5 minutes** ("auto commit and sync", see Step 10 — this is why the separate "Auto push interval" is 0, and that is correct).

You normally do nothing. Just open Obsidian, work in the views on the left (Step 12), and close it.

> ⚠️ **Important:** You must be added as a **Collaborator** on the GitHub repo before you can push. Ask the repo owner ([PERSON_NAME]) to add you (Step 5).

---

## 1. Create a GitHub Account

1. Open your browser and go to **https://github.com**
2. Click **"Sign up"** (top-right).
3. Enter your email, create a password, choose a **username** (this is public — pick something sensible, e.g. your name).
4. Verify your email (check your inbox for a code from GitHub).
5. Choose the **Free** plan → **Continue**, skip or fill in the personalization questions → **Submit**.

> ✅ **Done:** you now have a GitHub account and a username. **Send your username to [PERSON_NAME]** so he can add you as a collaborator. Nothing else is needed yet.

---

## 2. Install Git for Windows

1. Go to **https://git-scm.com/download/win** and download the 64-bit installer.
2. Run it (`Git-*-64-bit.exe`) and click through with these choices:

| Screen | Choose | Why |
|--------|--------|-----|
| Select Components | All defaults, make sure **Git Credential Manager** is ticked | Stores your GitHub login securely |
| Default editor | **Visual Studio Code** if you have it, otherwise **Notepad** | Easier commit messages |
| Initial branch name | **Override the default branch name → `main`** | The repo uses `main` |
| PATH environment | **"Git from the command line and also from 3rd-party software"** | Lets Obsidian find and use Git |
| SSH executable | **Use bundled OpenSSH** | Standard |
| HTTPS transport backend | **Use the native Windows Secure Channel library** | Uses the Windows certificate store |
| Line endings | **Checkout Windows-style, commit Unix-style line endings** | Prevents line-ending noise |
| Terminal emulator | **Use Windows' default console window** | Standard |
| `git pull` behaviour | **Default (fast-forward or merge)** | Standard |
| Credential helper | **Git Credential Manager** | **Critical** — remembers your login |
| Extra options | Enable file system caching ✔, Enable symbolic links ✔ | Performance + compatibility |

3. **Install** → wait → **Finish**.

> ✅ **Verify:** press `Win`, type `powershell`, press `Enter`, then run:
> ```powershell
> git --version
> ```
> You should see something like `git version 2.47.1.windows.1`.

---

## 3. Configure Git (One-Time Setup)

In **PowerShell**, run these **one by one**, replacing the name/email with your own:

```powershell
git config --global user.name "Your Full Name"
git config --global user.email "your.email@example.com"   # MUST match your GitHub account email
git config --global init.defaultBranch main
git config --global credential.helper manager
```

Verify:

```powershell
git config --global --list
```

You should see `user.name`, `user.email`, `init.defaultBranch=main` and `credential.helper=manager`.

> These details are stamped on every commit you make, which is how the team sees who changed what. There is no step to repeat later.

---

## 4. Set Up Authentication with GitHub

### Option A: HTTPS + Git Credential Manager (recommended)

No setup. When you first clone or push, a **browser window opens** asking you to sign in to GitHub. Sign in, authorize Git Credential Manager, done — it remembers you on this PC.

### Option B: SSH keys (only if you prefer, or Option A fails)

```powershell
ssh-keygen -t ed25519 -C "your.email@example.com"          # press Enter three times
Get-Content ~/.ssh/id_ed25519.pub | Set-Clipboard          # copies the PUBLIC key
```

Then on GitHub: profile icon → **Settings → SSH and GPG keys → New SSH key** → title it (e.g. "My Windows laptop"), paste, **Add SSH key**. Test:

```powershell
ssh -T git@github.com
# Hi <your-username>! You've successfully authenticated...
```

---

## 5. Get Added as a Collaborator

**You cannot push until the owner adds you.**

1. Give **[PERSON_NAME] username** (from Step 1).
2. [PERSON_NAME] goes to `https://github.com/MichaelGerits/LEA_Obsidian/settings/access`, clicks **Add people**, enters your username, and confirms.
3. You get an **email invitation** from GitHub. **Accept it** (you may need to be logged in).

> ✅ Once accepted you have **Write** access: you can pull *and* push. You can clone/read before this, but your automatic pushes will fail until you are added — so do this step early.

---

## 6. Clone the Repository

Pick any parent folder you like, for example `Documents`.

1. Open **File Explorer** → `Documents` → right-click empty space → **Open in Terminal** (Windows 11) or **Open PowerShell window here** (Windows 10).
2. Run:

```powershell
git clone https://github.com/MichaelGerits/LEA_Obsidian.git
```

   *(SSH users from Option B: `git clone [PERSON_NAME]:MichaelGerits/LEA_Obsidian.git`)*
3. A browser window **may open** for GitHub sign-in (Option A). Sign in and authorize.

> ✅ **Verify in File Explorer** — inside your cloned `LEA_Obsidian` folder you should see:
> - `.git\` and `.obsidian\` (hidden folders — they contain the history, plugins, theme and settings)
> - `LEA-Obsidian\` ← the folder that holds the actual notes
> - `README.md`, `.gitignore`, `SETUP_GUIDE.md`
>
> **Understanding the two similarly named folders:** the *repo/vault* is the outer `LEA_Obsidian`. All team notes live in the inner `LEA-Obsidian\` folder. You never open the inner folder as a vault — see Step 8.

---

## 7. Install Obsidian

1. Go to **https://obsidian.md/download** → **Download for Windows**.
2. Run the installer (`Obsidian-*-setup.exe`), accept the defaults, launch Obsidian from the Start Menu.
3. The free desktop version is all you need. **Do not buy Obsidian Sync** — GitHub does the syncing here.

---

## 8. Open the Vault in Obsidian

![Obsidian's vault launcher — click "Open" next to "Open folder as vault"](assets/obsidian-open-vault.png)
*Screenshot 1: Obsidian's start screen. Use **"Open folder as vault" → Open** (middle option), **not** "Create new vault" and **not** "Open vault from Obsidian Sync".*

1. On the start screen, click **Open** next to **"Open folder as vault"**.
2. Navigate to the **outer** cloned folder and select it:
   `Documents\LEA_Obsidian`
3. Click **Select Folder**.
4. If Obsidian asks about trusting the author / enabling plugins, choose **Trust author and enable plugins**.

> ⚠️ **The one mistake everyone makes:** selecting `Documents\LEA_Obsidian\LEA-Obsidian` (the inner folder). That folder has no `.obsidian` settings, so plugins, theme, bookmarks and Git config would all be missing. **Always open the outer `LEA_Obsidian` folder** — the one containing `.obsidian\` and `.git\`.

> If you already have Obsidian open with another vault: click the vault name/button at the very bottom-left → **Open folder as vault** → same as above.

> ✅ **Verify:** the bottom-left corner shows the vault name `LEA_Obsidian`, and you can see the **Notion Style** theme (light beige accent colour) rather than plain default Obsidian. If it looks plain/default, you opened the wrong folder — close this vault and reopen the outer one.

---

## 9. Check the Plugins and Theme Are Enabled

The repo ships everything; there is **nothing to install or download**:

- **Theme:** Notion Style (`cssTheme` in `.obsidian/appearance.json`)
- **Community plugins** (listed in `.obsidian/community-plugins.json`, files in `.obsidian/plugins\`):
  `notion-bases`, `dragger`, `editing-toolbar`, `obsidian-git`, `slash-commander`
- **Core plugins / bookmarks / Git settings** are likewise committed in `.obsidian\`.

Just verify, once:

1. **Settings** (gear icon, bottom-left) → **Community plugins**.
2. **"Turn on community plugins" / Safe mode must be OFF.** Older Obsidian versions phrase this as the *Safe mode* toggle at the top — turn it **off** and confirm if asked.
3. Check all five are **enabled** (toggle on):
   - ✅ **Notion Bases** — the table/calendar views (Calendar, Tasks, …)
   - ✅ **Dragger** — drag-and-drop reordering in lists
   - ✅ **Editing Toolbar** — formatting toolbar in the editor
   - ✅ **Obsidian Git** — automatic commit/push/pull (**critical**)
   - ✅ **Slash Commander** — `/` commands inside notes
4. If a plugin only shows **Install**, click Install, then enable it. If Obsidian Git complains it cannot find Git, quit Obsidian, reinstall Git (Step 2, PATH option), reopen.

> 💡 *"Restricted mode"* prompt on first open? Click **Trust author and enable plugins** — it is the same switch as Safe mode off. This is our own team's vault, not a stranger's download.

---

## 10. Verify Auto-Sync — Do Not Change the Push Setting

The Git settings are committed in `.obsidian/plugins/obsidian-git/data.json`, so on a correct clone **this step is normally just a check, not a change**:

**Settings → Community plugins → Obsidian Git → ⚙️** and confirm:

| Setting | Should be | Notes |
|---------|-----------|-------|
| **Different interval for commit and push** | ❌ **OFF** | Leave this off — see the box below |
| **Auto commit interval** ("Commit and sync changes every X minutes") | `5` | This is the timer that does **everything** |
| **Auto push interval** | `0` ✅ | **Correct as-is. Do not set it to 5.** |
| **Auto pull interval** | `5` | Pulls everyone else's changes every 5 min |
| **Auto pull on startup** | ON | Syncs the moment you open Obsidian |
| **Pull before push** | ON | Pulls first, so pushes don't clash |
| **Auto backup after file change** | ON | Also triggers commit-and-sync shortly after you stop editing |
| **Sync method** | `merge` | Merge instead of rebase on conflicts |
| **Commit message** | `vault backup: {{date}}, by {{hostname}}` | Leave as-is |
| **Show status bar / Show branch in status bar** | ON / ON | The `✓ 0 main` indicator, bottom-right |

> 🧭 **Why is "Auto push interval" 0? Isn't that broken?**
> No — and please **don't "fix" it**. With *"Different interval for commit and push"* **off**, the 5-minute **"Auto commit" timer actually runs "commit and sync"**: pull → commit your changes → push, all in one operation, every 5 minutes. The separate Auto push timer is *disabled by design* in this mode (the plugin greys it out) and only becomes relevant if you deliberately turn the "different interval" toggle on — which we don't, because one timer doing pull+commit+push is simpler and avoids half-synced states. **Setting Auto push to 5 while leaving the toggle off does nothing; turning the toggle on to enable it gives you two timers racing each other. Leave both exactly as shipped.**

> If any value above is different on your machine (e.g. someone changed a local setting), set it back to the table above, then close and reopen Obsidian.

---

## 11. Verify Everything Works

1. **Pull test:** in Obsidian press `Ctrl+P`, type `Git: Pull` (or "Obsidian Git: Pull"), Enter. You should get "Already up to date", or it downloads any new changes.
2. **Commit-and-sync test:** right sidebar (Source Control, see Step 12) or `Ctrl+P` → **`Git: Commit-and-sync`** / "Backup (commit and push)". It should commit and push without errors.
3. **Check GitHub:** open https://github.com/MichaelGerits/LEA_Obsidian/commits/main — your commit (message starting `vault backup: <date>, by <your-PC-name>`) should appear within a few minutes.
4. **Status bar:** bottom-right should show a ✔ with `main` next to it. Hovering/clicking it shows Git status. A number next to it = unpushed/uncommitted changes pending.

Wait about 5 minutes with Obsidian open after making any edit and the commit-and-sync should fire on its own. If it doesn't, check Step 10 again.

> ✅ All green? **Setup is finished.** From here on, your job is in Step 12.

---

## 12. How You Will Actually Use the Vault — Read This Last

![The opened LEA vault: bookmarks on the left, the Calendar (Notion Bases) view in the centre, and the Git Source Control panel on the right](assets/obsidian-vault-overview.png)
*Screenshot 2: the vault as you'll normally see it. **Left** = your bookmarks (the pages you work in). **Centre** = the page you opened. **Right** = Git (only needed for manual sync).*

### The golden rule: work from the bookmarks on the left, never from the folders

Ignore the folder tree. In fact the file explorer is switched off in this vault on purpose, so you *can't* easily wander into the folders — that's intentional.

On the **left sidebar (Bookmarks)** you have five/six shortcuts — these are the only places you normally need to go:

| Bookmark (left) | Opens | For |
|-----------------|-------|-----|
| **Calender** *(sic — that's the vault's spelling)* | Calendar database | Meetings, worksessions, deadlines |
| **Order Tracker** | Order database | Materials/parts: not ordered → ordered → on its way → arrived |
| **Ask the Board** | Questions-requests database | Questions & requests to the board |
| **Source Library** | Source Library index | References, lectures, docs |
| **Tasks** | Tasks database | Work packages: Not started → In progress → Done |
| **Documents** | Document Hub / SharePoint links | Where files live on SharePoint |

*(If the left panel shows something else or is empty: click the bookmark icon at the top-left of the Obsidian window, or press `Ctrl+P` and look for the bookmarks view. Your window layout is saved locally per-PC — `workspace.json` is deliberately not synced — so your first-open layout may differ slightly from the screenshot. The bookmark list itself is synced.)*

### How to work in a view

1. Click a bookmark on the left. You get a Notion-style table/calendar (`_database.md` views powered by the Notion Bases plugin).
2. **Add something** with the `+` button in that view (e.g. `+` top-left of the table, or "New" for a calendar day) — **not** by creating a note in a folder.
3. Click any row/card to open its note and fill in its properties (title, dates, people, status…).
4. **Move work forward by changing its status field in the view** (e.g. a Task from *Not started* to *In progress*), **not** by dragging files between folders. The folders (`Tasks/Not started/`, `Tasks/Done/`, …) are just where the views *file* notes automatically — the views are the interface, the folders are the filing cabinet behind it.
5. Just edit and close. Obsidian Git commits and pushes for you every 5 minutes (Step 10).

**Don'ts:**

- ❌ Don't create, rename, move or delete notes via a folder/file-explorer view.
- ❌ Don't rename or delete the `_database.md` files or anything in a `Templates\` folder — the views and new-entry buttons depend on them.
- ❌ Don't edit files in File Explorer by hand. If you need a one-off note that isn't a task/order/meeting, put it in **Source Library** via its view and ask [PERSON_NAME] if unsure.
- ❌ Don't touch the hidden `.obsidian\` or `.git\` folders.

If something looks missing in a view, it's almost certainly a filter/status thing — ask a teammate rather than going folder-diving.

### The right sidebar: Git, only when you need it

The **right sidebar is the Obsidian Git "Source Control" panel** (bookmark icon's neighbour at the top-right; or `Ctrl+P` → *Open source control view*). You'll normally ignore it — auto-sync handles everything. You only need it to:

- **Sync right now** instead of waiting ≤5 minutes: use the sync/commit-and-sync button (hover for tooltips), or `Ctrl+P` → *Git: Commit-and-sync*.
- **See what's unsynced:** it lists *Staged Changes* / *Changes* with counts (top-right of Screenshot 2 shows `− 0` / `+ 0` when clean).
- **Check an error:** if the status bar (bottom-right, `✓ 0 main`) shows a warning, this panel and the notice that popped up tell you what went wrong.

The commit-message box at the top of that panel (`vault backup: {{date}}, by {{hostname}}`) is a template — the plugin fills in the real date and your PC name automatically. Leave it alone.

### Your normal day, start to finish

1. Open Obsidian → the vault **auto-pulls** on startup.
2. Click a bookmark on the left → work in that view, opening notes as needed.
3. Close the note / Obsidian whenever. Within ~5 minutes your changes are committed and on GitHub; everyone else's changes pull in the same way.
4. **Nothing else to do.** No buttons, no terminal, no Git commands. If the bottom-right ever shows a warning instead of ✔, then — and only then — look at the right sidebar / Step 13.

---

## 13. Troubleshooting

| Problem | Fix |
|---------|-----|
| **Vault looks empty / no plugins / plain theme** | You opened the inner `LEA-Obsidian` folder. Close the vault, reopen the **outer** `LEA_Obsidian` folder (Step 8). |
| **"Authentication failed" / "Permission denied"** | Were you added as collaborator and did you accept the email? (Step 5.) Otherwise: Windows **Credential Manager → Windows Credentials** → delete the `git:https://github.com` entry → redo a pull; the browser sign-in will reappear. |
| **Push fails / "not up to date"** | Almost always a stale local copy. `Ctrl+P` → *Git: Pull*, wait for it to finish, then commit-and-sync again. "Pull before push" should already do this automatically (Step 10). |
| **Auto-sync stopped working** | Re-check Step 10: *different interval* **OFF**, auto commit = `5`, auto pull = `5`, auto push = `0`. If auto push shows 5 *and* the toggle is on, turn the toggle back off. Restart Obsidian. |
| **Merge conflict notice** | Two people edited the same file at nearly the same time. Open the file, look for `<<<<<<<` / `=======` / `>>>>>>>` markers, keep the correct text, delete the markers, save — it will commit-and-sync on the next cycle. Ask [PERSON_NAME] if unsure; don't force-push anything. |
| **"Git not found"** | Reinstall Git (Step 2) with *"Git from the command line and also from 3rd-party software"* ticked, then restart Obsidian. |
| **Plugins missing / Safe-mode warnings** | Settings → Community plugins → turn Safe mode **off** / *Trust author and enable plugins*, then enable the five listed in Step 9. |
| **Left bookmarks panel missing** | Click the bookmark icon, top-left of the Obsidian window. Layout is per-PC (Step 12). |
| **Right Git panel missing** | `Ctrl+P` → type `source control` → *Open source control view*. |

**Manual sync via `Ctrl+P` (command palette):** `Git: Pull` · `Git: Commit-and-sync` (commit + push in one) · `Git: Push` · *Open source control view*.

**Updating:** Obsidian → Settings → About → *Check for updates*. Plugins → Settings → Community plugins → check for updates. Don't update plugins mid-deadline without telling the team.

**Getting help:** ask a teammate first; repo owner [PERSON_NAME] for access problems; plugin docs at https://github.com/Vinzent03/obsidian-git; repo issues at https://github.com/MichaelGerits/LEA_Obsidian/issues.

---

## ✅ Quick Checklist for New Users

- [ ] GitHub account created; username given to [PERSON_NAME]
- [ ] Accepted the collaborator email invite
- [ ] Git for Windows installed (Credential Manager + "Git from command line…")
- [ ] `git config` name/email set and verified
- [ ] Repo cloned to a folder of your choice
- [ ] Obsidian installed (no Obsidian Sync needed)
- [ ] Vault opened from the **outer `LEA_Obsidian`** folder (not inner `LEA-Obsidian`)
- [ ] Trusted author / Safe mode OFF; all 5 community plugins enabled; Notion Style theme visible
- [ ] Obsidian Git checked: different-interval **OFF**, auto commit **5**, auto pull **5**, **auto push 0** (correct!), pull on startup ON
- [ ] Manual pull + commit-and-sync tested; commit visible on GitHub; status bar shows ✔
- [ ] Read Step 12: **bookmarks on the left, views in the middle, Git on the right only if needed — never touch the folders**

---

## 📸 Screenshots

| File | Shows | Used in |
|------|-------|---------|
| `assets/obsidian-open-vault.png` | Obsidian vault launcher — "Open folder as vault" → Open | Step 8 |
| `assets/obsidian-vault-overview.png` | Opened vault: left bookmarks, centre Calendar view, right Source Control, `✓ 0 main` bottom-right | Step 12 |

> **Maintainer note (delete before sharing externally, if you like):** these two images were supplied in chat and are not generated by this repo. Save the attachments as the exact filenames above into `assets/` next to this guide and commit them. Until then the two embedded images above will show as broken links in some renderers, and the captions describe what each screenshot shows.

*Guide for the LEA team — last updated: 2026-12-11*
*Repository: https://github.com/MichaelGerits/LEA_Obsidian*
