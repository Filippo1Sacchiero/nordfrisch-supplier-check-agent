# Nordfrisch vault: supplier onboarding check with an agent

The working folder of the agent. Built from the course example folder (DBM6106, session 5) for Artefact 3; the notes are replaced with the invented document base of Artefact 2 and five supplier dossiers. Everything is invented.

## Start sentence

Open this folder (`vault`) in Claude Code and type (replace the dossier folder to check another case):

```
Read AGENTS.md and CLAUDE.md, then read 1_projects/supplier-check/context.md and check the dossier in inbox/2026-05-12-kaeserei-sonnhang. Show me your plan first.
```

## What is inside

| Path | Content |
|---|---|
| `AGENTS.md` | Rules: what the agent may read and write, what it must never do |
| `CLAUDE.md` | Who uses the vault and what the use case is |
| `1_projects/supplier-check/context.md` | The design artifact of Artefact 3: goal, sources, steps, tools and approval, memory, test |
| `3_resources/` | Onboarding policy v2.0 and v3.0, handbook v1.4 (same text as Artefact 2) |
| `inbox/` | Five supplier dossiers (TC1, TC3–TC6), one subfolder per application |
| `1_projects/supplier-check/output/` | Where the agent writes its three files (empty here; earlier outputs are in `../evaluation/agent-outputs/`) |

The optional PDF step in `context.md` needs the course design system (`style/`), which is course material and not included here.
