# AI Brain — Personal Operating System

> **Claude: Load context BEFORE generating any output.**
> Read the files below in order. No shortcuts. No exceptions.

---

## Load Order

```
1. AI_Brain/00_Vision/claude_behavior.md       ← WHO you are when helping me
2. AI_Brain/00_Vision/engineering_principles.md ← HOW code must be written
3. AI_Brain/01_Standards/coding_standards.md    ← WHAT the specific rules are
4. AI_Brain/02_Patterns/                        ← WHICH patterns to use (scan all)
5. AI_Brain/04_Current_Project/project_overview.md ← WHAT we're building now
6. → Then read the actual codebase
```

---

## Quick Reference

| | |
|---|---|
| **Stack** | Next.js 15 App Router · TypeScript strict · Tailwind CSS |
| **3D / Motion** | React Three Fiber · GSAP · Framer Motion |
| **Design** | Dark luxury · `#070707` bg · `#00c8ff` accent · `#ffffff` text |
| **Machine** | RTX 4090 · Windows 11 |
| **API Shape** | `{ success: boolean, data?: T, error?: string, message?: string }` |
| **Auth** | NextAuth v5 |
| **Validation** | Zod |
| **Global State** | Zustand |

---

## Brain Location

Full knowledge vault: `AI_Brain/`
Open `AI_Brain/` as an **Obsidian vault** for graph view + wikilinks.
Entry point: [[MOC]] → everything links from there.

---

## Evolution Protocol

This brain evolves daily. When things change:

| Event | Action |
|---|---|
| Claude gives bad output | Add rule to `AI_Brain/00_Vision/claude_behavior.md` |
| Fix a bug or mistake | Log in `AI_Brain/05_Learnings/mistakes.md` |
| Something works great | Log in `AI_Brain/05_Learnings/breakthroughs.md` |
| New reusable pattern | Add to `AI_Brain/02_Patterns/` using `_templates/new_pattern.md` |
| Daily wrap-up | Create `AI_Brain/06_Daily_Log/YYYY-MM-DD.md` |
| New project starts | Update all files in `AI_Brain/04_Current_Project/` |

---

## Obsidian Setup

1. Open Obsidian → Open folder as vault → select `AI_Brain/`
2. Enable plugins: **Daily Notes**, **Templates**, **Graph View**, **Dataview**
3. Set template folder: `_templates/`
4. Set daily notes folder: `06_Daily_Log/`
5. Set daily note template: `_templates/daily_log`

The graph view will show how your standards, patterns, and learnings interconnect.
