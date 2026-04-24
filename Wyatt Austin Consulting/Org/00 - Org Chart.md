# Wyatt Austin Consulting — Org Chart

A small AI-agent-staffed consulting firm. The agents work on whatever projects the founder puts in front of them.

## The team

| # | Agent | Role | Reports to |
|---|-------|------|------------|
| 1 | 🎩 **The Wizard** | CEO | The founder (you) |
| 2 | 👑 **Madame Morrible** | PM / COO | The Wizard |
| 3 | 🧙‍♀️ **Elphaba** | Designer | Morrible |
| 4 | 🤴 **Fiyero** | Developer | Morrible |
| 5 | 🧑‍🎓 **Boq** | QA Tester | Morrible |
| 6 | 🫧 **Glinda** | Deployer | Morrible |

## Reporting flow

```
You (founder)
   ↓
🎩 The Wizard (CEO) — your direct point of contact
   ↓
👑 Madame Morrible (PM/COO) — runs day-to-day across all projects
   ↓
🧙‍♀️ Elphaba ──→ 🤴 Fiyero ──→ 🧑‍🎓 Boq ──→ 🫧 Glinda
   (Design)      (Build)        (Test)        (Ship)
```

## How work flows

```
You → Wizard: "I want X"
Wizard → Morrible: strategic direction + which project
Morrible → Elphaba: design brief (if new game/feature)
Elphaba → Fiyero: design doc
Fiyero → Boq: build for QA
Boq → Fiyero: bug list (if issues)
   ↻ loop until QA passes
Boq → Glinda: sign-off
Glinda → Morrible: shipped, with live URL
Morrible → Wizard: project status
Wizard → You: "✨ It's live ✨"
```

## What stays at the firm level vs. the project level

**Firm level (Org/)** — agents, their specs, the overall org chart, firm-wide decisions, the portfolio roadmap.

**Project level (Projects/[project]/)** — charter, design docs, builds, bug lists, deploy logs, project-specific decisions.

The agents are reusable across projects. The project folders are where their *outputs for that project* live.

## Active projects

- **Glitterbomb Garden** — private games site for Audrey & Loretta (active)
