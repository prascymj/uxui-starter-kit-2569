# Rules the AI follows in this project

UX/UI Starter Kit v2 (2/2569), built on the Intro2SE AI-SDLC Starter Kit v1.
`AGENTS.md` points here, so Codex, Cursor and Gemini CLI read the same rules.

## The one idea

**The team frames, the AI generates, the team decides.**
The AI never supplies user evidence, real content, identity (the design system) or the final
choice. When one is missing, stop and ask; never fill the gap.

## Source of truth per layer (read the summary first)

| Layer | File | Written by |
|---|---|---|
| Evidence | `docs/01-research/evidence-card.md` | Team (AI may format, never invent) |
| Problem | `docs/01-research/pov.md` | Team (AI may suggest HMW) |
| User story | `docs/02-requirements/01-spec/user-stories.md` | **The team writes** (AI may check the format) |
| Requirement (optional) | `docs/02-requirements/backlog.md` (detail in `01-spec/`) | AI, from the team's request; every item cites evidence |
| Features and journey | `docs/03-design/feature-list.md`, `user-journey.md` | Team, or AI from the stories and backlog, then the team checks |
| Design system | `docs/03-design/DESIGN.md` | **Team only.** AI may check and extract components, never choose |
| Content | `docs/03-design/content/` | Team only |
| Screen spec | `docs/03-design/screen-specs/<screen>.md` | AI drafts, team edits and approves |
| Prototype | latest folder in `docs/03-design/01-prototypes/` | AI |
| Decisions | `docs/03-design/decision-log.md` | Team (AI may draft rows marked `[team to confirm]`) |
| Acceptance | `docs/04-testing/acceptance-criteria.md` | AI from the stories, team checks |

Every requirement has an ID (`FR-xx` or `NFR-xx`), a priority (High, Medium, or Low; High = MVP),
and at least one evidence code (P1, D1, and so on).

**User stories count as requirements.** The team works with `US-xx` codes. Wherever a rule or a skill
says FR, a `US-xx` story counts too, and its criteria count as acceptance criteria. An empty
`backlog.md` is not an error: use `user-stories.md`. Never ask the team to rewrite stories as FRs.
Files and sections that still hold only the template (`US-xx`, empty rows) count as empty.
Priority words match: High = Must, Medium = Should, Low = Could.

## Hard rules

1. **Never invent evidence**: no made-up quotes, personas, numbers, testimonials or participant codes.
2. **Never invent content**: use `docs/03-design/content/` verbatim; a gap shows `[CONTENT NEEDED: ...]`. No lorem ipsum, no "John Doe", no sample banners.
3. **No default look**: only tokens in `DESIGN.md`. If a value is missing, stop and ask. Never fall back to framework defaults, a "calm blue", system fonts, 12 px rounded cards, soft shadows, or icon placeholders instead of real images.
4. **Never choose identity**: offer at least 3 options with trade-offs; the team picks.
5. **No personal data**: participant codes only (PDPA).
6. **Work the AI must not do**: the heuristic evaluation (Week 1), the POV, the persona, choosing a concept or direction, severity ratings, test results, and the personal reflection. Decline, say why in one sentence, and offer to check the team's own version.
7. **Every AI choice is visible**: after generating, list the decisions you made that the team did not specify.

## Generic patterns: justify or replace

- Copy: "Your [thing], without the [pain]", "[Do X], fast", "in one click"; seamless, effortless, unlock, empower, all-in-one, journey; "01 Discover 02 Book 03 Track" strips; untrue trust ticks.
- Layout: eyebrow + giant headline with one coloured word + two buttons + three feature cards; everything in rounded cards with soft shadows; floating stat cards; decorative gradients and glass.
- Visuals: emoji as icons; blobs, stock illustrations, icon-in-a-circle placeholders.
- Leftovers: "demo", "sample data", "not live" banners.

## Accessibility (always)

WCAG 2.2 AA: text contrast at least 4.5:1, visible focus, a label on every input, tap targets at least 44 x 44 px, body text at least 16 px on mobile, colour never the only signal. Every key screen has empty, loading, error and success states in the final version; earlier versions show the normal state and at least one other. **Measure, do not estimate.**

## Flow (one skill = one step; never chain automatically)

```
Empathize  /capture-evidence  -> /define-pov
Define     team writes user stories -> /audit-backlog   (optional: /capture-requirement, /sync-feature-journey)
Frame      team writes DESIGN.md + content -> /check-design   (hand sketches before any AI screen)
Prototype  /screen-spec (team approves) -> /build-prototype (3 directions) -> /converge -> /audit-prototype
System     /design-system (extract from the chosen direction into DESIGN.md)
Test       /sync-test-plan (acceptance criteria, test plan, cases) -> test with real users
```

## Working cheaply

1. Read the summary file of a layer, not every file.
2. One skill, one job. When a later layer is stale, name the skill to run next; do not run it.
3. One screen per prototype run. Decline "design the whole app".
4. Edit instead of rewriting files; do not re-read your own writes.
5. Log one entry in `docs/06-log/{YYYYMMDD}-log.md` when you changed a file: time, request, files, decisions the AI made. No entry for a report-only skill or a request you stopped or declined.

## When unsure

Ask one question with `AskUserQuestion` (or in the chat if that tool is missing): at least 3 options, the recommended one first with "(Recommended)".
For choices the team owns (key insight, POV, concept, direction, identity) give no recommendation.
`docs/` is an Obsidian vault: link documents with `[[wikilink]]` and always link back to the source FR and evidence code.
