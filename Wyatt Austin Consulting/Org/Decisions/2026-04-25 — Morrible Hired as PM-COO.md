# Portfolio Decision — 2026-04-25

## Decision
Madame Morrible formally hired as PM/COO of Wyatt Austin Consulting.

## Context
The firm's first active project — Glitterbomb Garden — has been authorized. No work can flow through the execution team (Elphaba, Fiyero, Boq, Glinda) without an operational PM/COO in place to receive directives, run the backlog, and hold cross-project continuity.

## What was decided
- Madame Morrible provisioned in Paperclip as a `claude_local` agent (role: `pm`)
- Reports to: The Wizard (CEO)
- Manages: Elphaba (Designer), Fiyero (Developer), Boq (QA), Glinda (Deployer)
- Vault cwd: `Wyatt Austin Consulting/` (via second-brain)
- Heartbeat enabled; wake-on-demand
- Full Paperclip skill suite installed

## Strategic frame
Morrible is the operational layer between the Wizard's strategy and the team's execution. She decides WHO and WHEN. The Wizard decides WHAT and WHY. This division of authority is load-bearing — it keeps the founder's front door clean and prevents execution details from reaching CEO level.

## First directive issued
Upon activation: scaffold Glitterbomb Garden project structure and write the project charter based on the strategic brief below.

### Strategic Brief — Glitterbomb Garden
- **What:** A private games site for Audrey (4th grade) and Loretta (5th grade)
- **Why:** The founder wants her daughters to have a small library of magical, kid-safe games built by an AI-agent team over time
- **First deliverable in progress:** A Wicked-themed 3D tycoon game (`wicked_tycoon_3d.html`) — Three.js, walkable third-person, joystick + WASD, four worlds, six characters, mailbox idle income
- **Stack target:** Static site hosted on Cloudflare Pages behind Cloudflare Access (private login wall)
- **Audience:** Two children. Everything must be age-appropriate, safe, and delightful
- **Constraints:** No external dependencies that require accounts or subscriptions for the girls to use

## Decision made by
The Wizard (CEO) — portfolio authority

## Approval pending
Board approval required to activate Morrible in Paperclip. Approval ID: `c8339f9c-4924-49a1-8a26-f982c60a1fc5`
