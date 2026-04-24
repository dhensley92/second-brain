# Setup Prompt for Claude Code

Copy everything between the `---` lines below and paste it into Claude Code on your Mac. It will create the Wyatt Austin Consulting structure in your Obsidian vault.

**Before you run it:** Know the path to your Obsidian vault. Common locations:
- `~/Documents/Obsidian/[Vault Name]/`
- `~/Library/Mobile Documents/iCloud~md~obsidian/Documents/[Vault Name]/`
- Wherever you configured it

If you don't remember, open Obsidian → Settings → Files & Links → "Default location for new attachments" will show you part of the path. Or right-click your vault in the vault switcher → "Open in Finder."

---

I want to set up a new firm structure in my Obsidian vault. Here are the details:

**My Obsidian vault path:** `[PASTE YOUR VAULT PATH HERE]`

**What I want you to create inside that vault:**

```
Wyatt Austin Consulting/
├── Org/
│   ├── 00 - Org Chart.md
│   ├── Agents/
│   │   ├── 01 - Wizard (CEO).md
│   │   ├── 02 - Morrible (PM).md
│   │   ├── 03 - Elphaba (Designer).md
│   │   ├── 04 - Fiyero (Developer).md
│   │   ├── 05 - Boq (QA).md
│   │   └── 06 - Glinda (Deployer).md
│   ├── Decisions/        (empty folder, for future use)
│   ├── Lib/              (empty folder, for future shared code)
│   └── Roadmap.md        (start with: "# Wyatt Austin Consulting Roadmap\n\n## Active\n- Glitterbomb Garden\n\n## Queued\n\n## Archived\n")
└── Projects/
    └── Glitterbomb Garden/
        ├── 00 - Charter.md      (start with placeholder text: "# Glitterbomb Garden Charter\n\n_To be written by Madame Morrible from the Wizard's directive._\n")
        ├── Briefs/              (empty)
        ├── Designs/             (empty)
        ├── Builds/              (empty)
        ├── QA/                  (empty)
        ├── Deploys/             (empty)
        ├── Decisions/           (empty)
        └── _Backlog.md          (start with: "# Glitterbomb Garden Backlog\n\n## Active\n\n## Done\n")

```

**The seven Markdown files for Org/ and Org/Agents/ have specific content I'll provide.** I have a zip file with all seven files at `~/Downloads/wyatt-austin-consulting.zip` (or wherever I put it — confirm with me). Please:

1. Verify the vault path I gave you exists
2. Check that `Wyatt Austin Consulting/` does NOT already exist there (if it does, ask me before proceeding — don't overwrite)
3. Unzip the file and copy the seven `.md` files into the correct folders inside the vault
4. Create the empty folders and placeholder files I described above
5. Confirm the structure with `tree` or `ls -R` and show me what you made

Don't overwrite any existing files. Don't touch anything outside `Wyatt Austin Consulting/` inside the vault. Confirm with me before anything destructive.

After you finish, give me a one-paragraph summary of what was created.

---

## After it's done

Once Claude Code finishes, open Obsidian. The new folder structure should appear in the file explorer on the left. Click into `Wyatt Austin Consulting/Org/00 - Org Chart.md` to verify it rendered correctly. Then check `Org/Agents/01 - Wizard (CEO).md` to confirm the system prompts are intact.

If anything looks off, the most likely fix is that Claude Code put the folder in the wrong place — easy to drag in Finder.
