# UX/UI Starter Kit v2 (Semester 2/2569)

**Use AI to design, without your design looking AI-made.**
15031003 User Interface and User Experience Design, School of Applied Digital Technology, Mae Fah Luang University

## This kit is a guideline

Start from it, then **optimize it for your own project**. Your team decides what helps.

- You may edit, rename, add, or remove any file, template, or skill, and change the rules in `CLAUDE.md`.
- You may use other AI tools or work without AI.
- When you make a big change, write one line about it in the decision log: what you changed and why.
- If you move work to another place, put the link in `README.md` so that your team and your instructor can find it.

Four things stay the same because they are course rules, not kit rules: use evidence from real people, never invent data,
protect participants' privacy, and log how you use AI.

## Where it comes from

This kit builds on the Intro2SE **AI-SDLC Starter Kit v1**: the Obsidian `docs/` vault, FR/NFR
IDs, backlog, MoSCoW feature list, Mermaid user journeys, Given-When-Then acceptance criteria, and
v1's key rule: **the team writes `DESIGN.md`; no AI creates it.** Technical design documents
(architecture, API, database, phase plan) are removed. User evidence, three directions,
evidence-based choice, a generic-pattern audit, and an extracted design system are added. Skills run
in the main chat, as in v2, to keep token use low.

## Why Intro2SE v2 screens looked alike

| Intro2SE v2 | What happened | This kit |
|---|---|---|
| Shipped a default look (blue, 12 px corners, shadows) | Many teams kept it | `DESIGN.md` is empty; every value needs a reason |
| AI invented sample content | The same headline formula everywhere | Team content only |
| One prototype at a time | The first AI output became the design | Three directions, chosen by evidence |
| No record of why | Nobody could explain the choices | A decision log for every decision |

## The flow (12 skills)

| Stage | Skill | Output |
|---|---|---|
| Empathize | `/capture-evidence` | Evidence card from real notes |
| | `/define-pov` | POV check, HMW options |
| Define | `/capture-requirement` | FR/NFR linked to evidence, and the backlog |
| | `/audit-backlog` | Consistency report |
| | `/sync-feature-journey` | Feature list (MoSCoW) and user journey (Mermaid, pain points) |
| Frame | The team writes `DESIGN.md` and `content/`, then `/check-design` | Contrast, CSS, readiness |
| | (hand sketches, Crazy 8s) | |
| Prototype | `/screen-spec` | What the screen must show, in order; the team approves |
| | `/build-prototype` | 3 directions, at least 2 states, measured |
| | `/converge` | Scores, decision log, comparison page in phone frames |
| | `/audit-prototype` | Report: first screen, coverage, generic patterns, accessibility |
| System | `/design-system` | Components extracted from real screens, and a specimen page |
| Test | `/sync-test-plan` | Acceptance criteria, test plan, test cases |

Run one step, look at the result, then decide the next step.

## Quick start

1. Create your team repository from this kit, keep it **private**, and fill in `README.md`.
2. Open it in your coding agent (Claude Code, Codex, Cursor, Gemini CLI). The agent reads `CLAUDE.md` or `AGENTS.md` by itself.
3. Read `GUIDE.md` once.
4. Start with interviews, not prompts.

## Folder map

```
README.md                     team, topic, links (your file)
CLAUDE.md                     rules (AGENTS.md points here)
GUIDE.md                      step-by-step guide
docs/                         Obsidian vault
  00-archived/
  01-research/                heuristic-evaluation, interview-log, notes/, evidence-card, pov
  02-requirements/            01-spec/ (user-stories.md, _template.md), backlog
  03-design/                  ia, feature-list, user-journey, screen-specs/ (_template.md), DESIGN.md,
                              content/, moodboard/, sketches/, 01-prototypes/, decision-log
  04-testing/                 a11y-report, acceptance-criteria, test-plan, test-cases/, 02-test-result/
  05-retrospectives/          ai-use-statement, contribution-template
  06-log/                     one entry per AI action
.claude/skills/               12 skills
```

## Golden rules

- **Evidence before screens.**
- **The team owns DESIGN.md.**
- **Three directions, not one.**
- **Every kept choice has a logged reason.**
- **Measure, do not estimate.**
- **Codes, not names (PDPA).**

Which file in which week: see the table in `GUIDE.md`.
