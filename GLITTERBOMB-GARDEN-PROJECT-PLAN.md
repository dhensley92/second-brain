# Glitterbomb Garden — Project Briefing

> **For Claude Code:** This is the master briefing for a project I'm working on. Read it end to end before doing anything. It explains the project, the team structure, the file layout, and what we're trying to accomplish. After reading, ask me what step I want to start with.

---

## The big picture

I'm building a private games site for my two daughters (Audrey, 4th grade; Loretta, 5th grade) called **Glitterbomb Garden**. They love Roblox tycoons and I want them to have a small library of magical, kid-safe games that I (with the help of an AI agent team) build for them over time.

This is the first project under a broader sandbox entity I've named **Wyatt Austin Consulting** — a notional consulting firm I'm using to learn how to architect, ship, and operate AI-agent-driven workflows. Glitterbomb Garden is Project #1. There will be more projects later.

The agents I'm setting up will work across all projects, not just this one.

---

## What's already built

- A working 3D Wicked-themed tycoon game (`wicked_tycoon_3d.html`) — Three.js, walkable third-person, joystick + WASD controls, four worlds, six characters, mailbox-collected idle income. This will be the first game in the library.
- A complete set of agent specs (six agents, Wicked-themed names) sitting in a zip file.

## What's NOT built yet

- The Obsidian vault structure for the firm
- The Glitterbomb Garden home page (the landing site that lists all the games)
- Cloudflare Pages hosting + Cloudflare Access (login wall)
- Paperclip configuration for the agents
- Any actual deployed/live version of anything

---

## The team (six agents, Wicked-themed)

| Agent | Role | Reports to |
|-------|------|------------|
| 🎩 **The Wizard** | CEO — my direct point of contact | Me (founder) |
| 👑 **Madame Morrible** | PM/COO — runs ops across all projects | The Wizard |
| 🧙‍♀️ **Elphaba** | Designer | Morrible |
| 🤴 **Fiyero** | Developer | Morrible |
| 🧑‍🎓 **Boq** | QA Tester | Morrible |
| 🫧 **Glinda** | Deployer | Morrible |

**Workflow for a new game:**
```
Me → Wizard → Morrible → Elphaba (design) → Fiyero (build) →
Boq (QA) → Glinda (ship) → Morrible → Wizard → Me ("✨ It's live ✨")
```

The agents are designed to be configured in **Paperclip** (a multi-agent platform I'm running locally on my Mac). Each agent spec has a copy-paste-ready system prompt at the bottom.

---

## Folder structure (target state)

This is what I want the Obsidian vault to look like once everything is in place:

```
[my obsidian vault]/
└── Wyatt Austin Consulting/
    ├── Org/
    │   ├── 00 - Org Chart.md
    │   ├── Roadmap.md
    │   ├── Decisions/         (firm-level decisions, dated notes)
    │   ├── Lib/               (cross-project shared code)
    │   └── Agents/
    │       ├── 01 - Wizard (CEO).md
    │       ├── 02 - Morrible (PM).md
    │       ├── 03 - Elphaba (Designer).md
    │       ├── 04 - Fiyero (Developer).md
    │       ├── 05 - Boq (QA).md
    │       └── 06 - Glinda (Deployer).md
    └── Projects/
        └── Glitterbomb Garden/
            ├── 00 - Charter.md
            ├── _Backlog.md
            ├── Briefs/        (Morrible writes here for the team)
            ├── Designs/       (Elphaba writes here)
            ├── Builds/        (Fiyero writes here)
            ├── QA/            (Boq writes here)
            ├── Deploys/       (Glinda writes here)
            └── Decisions/     (project-level decisions)
```

---

## Hosting plan

- **Static site host:** Cloudflare Pages (free)
- **Login wall:** Cloudflare Access (free, up to 50 users)
- **Authorized users:** Me + my daughters' email addresses (or one-time PIN codes to email)
- **Repo:** GitHub (private repo is fine since Cloudflare Pages can deploy from it)

The actual game files live in a separate repo from the Obsidian vault. Tentative structure:

```
glitterbomb-garden/             (GitHub repo, deployed by Cloudflare)
├── index.html                  (the landing page listing all games)
├── games/
│   ├── _templates/             (Fiyero's reusable templates)
│   ├── _lib/                   (shared JS/CSS)
│   └── wicked-tycoon/
│       └── index.html          (the existing 3D game)
└── README.md
```

---

## Open setup tasks (in priority order)

These are the things that need to happen before the agents can do real work:

### Phase 1 — Vault setup (DOING NOW with Claude Code)
1. ✅ Agent specs written (in zip file)
2. ⬜ Unzip agent specs into Obsidian vault under `Wyatt Austin Consulting/Org/Agents/`
3. ⬜ Create the rest of the folder structure (empty folders the agents will write into)
4. ⬜ Seed `Roadmap.md`, `Charter.md`, `_Backlog.md` with starter content

### Phase 2 — Code repo setup
5. ⬜ Create `glitterbomb-garden/` repo on GitHub (private)
6. ⬜ Add the existing `wicked_tycoon_3d.html` as `games/wicked-tycoon/index.html`
7. ⬜ Push initial commit

### Phase 3 — Hosting setup
8. ⬜ Create Cloudflare account (if I don't have one)
9. ⬜ Connect GitHub repo to Cloudflare Pages
10. ⬜ Set up Cloudflare Access with email-based login
11. ⬜ Add my daughters' emails (or my email if they don't have their own) as authorized users
12. ⬜ Verify the live URL works through the login wall

### Phase 4 — Agent activation
13. ⬜ Configure each agent in Paperclip with its system prompt
14. ⬜ Give Paperclip access to the Obsidian vault path
15. ⬜ Run a small end-to-end test (something tiny, to verify the workflow)

### Phase 5 — First real game build
16. ⬜ Build the Glitterbomb Garden home page (the index that lists games)
17. ⬜ Register the existing Wicked Tycoon as the first game
18. ⬜ Ship to live URL
19. ⬜ Get the daughters logged in and playing

---

## What I want from you (Claude Code)

Right now, I want to do **Phase 1** — get the vault structure set up. Specifically:

1. Confirm my Obsidian vault path with me (I'll tell you, or you can ask me)
2. Confirm `~/Downloads/wyatt-austin-consulting.zip` exists (or I'll point you to wherever I saved it)
3. Verify `Wyatt Austin Consulting/` does NOT already exist in my vault (don't overwrite)
4. Unzip the zip file into the vault — it already contains the correct folder structure for `Org/` and `Org/Agents/` and an empty `Projects/Glitterbomb-Garden/` folder
5. Create the remaining empty folders and starter files described in the "Folder structure" section above:
   - `Org/Decisions/` (empty folder)
   - `Org/Lib/` (empty folder)
   - `Org/Roadmap.md` (starter content below)
   - `Projects/Glitterbomb Garden/00 - Charter.md` (starter content below)
   - `Projects/Glitterbomb Garden/_Backlog.md` (starter content below)
   - `Projects/Glitterbomb Garden/Briefs/` (empty)
   - `Projects/Glitterbomb Garden/Designs/` (empty)
   - `Projects/Glitterbomb Garden/Builds/` (empty)
   - `Projects/Glitterbomb Garden/QA/` (empty)
   - `Projects/Glitterbomb Garden/Deploys/` (empty)
   - `Projects/Glitterbomb Garden/Decisions/` (empty)
6. Show me the resulting tree (`ls -R` or `tree`) so I can verify
7. Confirm with me before touching anything destructive

---

## Starter content for the seeded files

### `Org/Roadmap.md`
```markdown
# Wyatt Austin Consulting — Roadmap

## Active
- **Glitterbomb Garden** — private games site for Audrey & Loretta

## Queued
_(nothing yet)_

## Archived
_(nothing yet)_
```

### `Projects/Glitterbomb Garden/00 - Charter.md`
```markdown
---
project: Glitterbomb Garden
status: active
created: [today's date]
owner: Madame Morrible
---

# Glitterbomb Garden — Charter

## What this is
A private games site for Audrey (4th grade) and Loretta (5th grade). They name it; I (with the agent team) build it.

## Audience
- Two children, ages 9 and 10
- Primary device: iPads (Safari)
- Secondary device: laptops with keyboards

## Aesthetic
Per the girls' own input:
- **Vibe:** fairy garden 🌸
- **Colors:** pink and sparkly 💖
- **Name origin:** "Glitterbomb" makes them giggle

Each individual game can have its own theme (Wicked, fairy, candy shop, whatever) but the home page and brand stays fairy-garden-pink.

## Hosting
- **Host:** Cloudflare Pages (free)
- **Auth:** Cloudflare Access with email-based login (free, up to 50 users)
- **Repo:** GitHub private repo `glitterbomb-garden`

## Constraints
- Free hosting (no monthly cost)
- Login required (truly private)
- Easy to add new games over time
- Must work flawlessly on iPad Safari with touch input

## Success criteria
- Audrey and Loretta can open the site on their iPads, log in once per device, and play any game in the library
- Adding a new game means: drop a folder, add one line to the home page registry, push, deployed
- The agent team handles 80%+ of the per-game work; I do strategic direction and creative input

## Current status
- Phase 1 (vault setup) — in progress
- One game built (Wicked Tycoon 3D), not yet deployed
- No live site yet
```

### `Projects/Glitterbomb Garden/_Backlog.md`
```markdown
# Glitterbomb Garden — Backlog

## Active
_(nothing assigned to the team yet)_

## Done
_(nothing shipped yet)_

## Ideas (un-prioritized)
- Wicked Tycoon 3D — already built, needs to be deployed as the first game
- Future game ideas the girls have suggested (TBD)
```

---

## After Phase 1 is done

I'll tell you to move to Phase 2. We'll do this in order, one phase at a time. Don't skip ahead.

Got it? When you're ready, ask me for the vault path and the zip location, and let's go.
