# How to use the UX/UI Starter Kit

Read once before you start. Each step says what the AI does and what the team decides.

**This is a guideline.** Change the steps, files, and skills to fit your project. See "This kit is a guideline" in [KIT-README.md](KIT-README.md).

---

## Why AI output looks alike

Wherever you do not decide, the AI fills in the most common answer. Every team that leaves the same
gap gets the same answer. Leave no gaps in what makes the design yours.

| What makes it yours | Who | Where |
|---|---|---|
| What users said and did | team | `01-research/evidence-card.md` |
| Words on the screen | team | `03-design/content/` |
| Tone, colors, fonts, signature element | team | `03-design/DESIGN.md` |
| Which option is right, and why | team | `03-design/decision-log.md` |
| Layout options, code, checks | AI | `01-prototypes/`, reports |

---

## What to use in each week

The lab guide (given separately) comes first. The kit is a helper. If a command does not work, fill in the file yourself or use Figma. You do not lose points.

| Week | The team does | File | AI may help after that |
|---|---|---|---|
| 1 | Team, topic, heuristic evaluation | `README.md`, `01-research/heuristic-evaluation.md` | (none) |
| 2 | Interview guide, consent, interviews | `01-research/interview-log.md`, `notes/P1.md` | Find leading questions |
| 3 | Evidence cards, persona, journey today (Figma) | `01-research/evidence-card.md` | `/capture-evidence` |
| 4 | POV, HMW, user stories, feature list | `01-research/pov.md`, `02-requirements/01-spec/user-stories.md`, `03-design/feature-list.md` | `/define-pov`, `/audit-backlog` |
| 5 | Card sort, sitemap, tree test | `03-design/ia.md` | Summarize real results |
| 6 | Hand sketches, concept, wireframes | `03-design/sketches/`, `decision-log.md` | Other layouts, after the concept is chosen |
| 7 to 8 | Mood board, `DESIGN.md` sections 1 to 3 | `03-design/moodboard/`, `DESIGN.md` | `/check-design` |
| 9 | Real text for the key screen, three bets, choice | `03-design/content/`, `screen-specs/`, `01-prototypes/` | `/screen-spec`, `/build-prototype`, `/converge` |
| 10 | Accessibility and ethics tests | `04-testing/a11y-report.md` | `/audit-prototype` (not a replacement for your own tests) |
| 11 | Component inventory, two components | `03-design/DESIGN.md` section 4 | `/design-system` |
| 12 to 14 | Test plan, 5 real testers, findings | `04-testing/test-plan.md`, `02-test-result/` | `/sync-test-plan` |
| 15 | Contribution file, AI-use statement | `05-retrospectives/` | (none for the reflection) |

`/capture-requirement`, `/sync-feature-journey`, and the backlog are optional. This course uses user stories (US codes).

---

## 1. Empathize: `/capture-evidence`, `/define-pov`

Interview and observe real people before you ask the AI for screens. Write in `interview-log.md` and in `notes/P1.md`, `notes/P2.md`, and so on. Then:

```
/capture-evidence
```

You write the cards first. The AI checks them against the notes and adds exact quotes with codes, counts, and 2 or 3 candidate insights for you to choose from. If there are no notes, the skill stops. It does not invent users.

Write your POV yourself. Then `/define-pov` checks that it cites evidence and suggests HMW wordings.

## 2. Define: `/capture-requirement`, `/audit-backlog`, `/sync-feature-journey`

```
/capture-requirement Students need to see free seats near them without walking around (P2, P4)
```

You get FR/NFR items with an ID, a priority, and evidence codes. If an item has no evidence, the AI asks. It does not invent any.

```
/sync-feature-journey
```

You get a MoSCoW feature list and user journeys with Mermaid diagrams. "Thinking or feeling" and "Pain point" come only from evidence. If there is none, the cell says `[NEEDS INTERVIEW]`.

## 3. Frame: the team writes DESIGN.md, then `/check-design`

This step decides how distinctive your work will be. Do it with the whole team.

- **content/**: real text for every screen and every state, in words your users know
- **DESIGN.md section 1**: three tone words with reasons, words you never say, a mood board from your own photos, a signature element
- **DESIGN.md section 2**: every token with a value and a reason
- **DESIGN.md section 3**: platform, WCAG 2.2 AA, 4 states, limits from your research

```
/check-design
```

It reports gaps, computes contrast, and writes the CSS. If you are stuck, the AI offers three options and you pick.

**Then sketch by hand** (Crazy 8s). Keep photos in `03-design/sketches/` before you ask the AI for the first screen.

## 4. Prototype: `/screen-spec`, `/build-prototype`, `/converge`, `/audit-prototype`

```
/screen-spec seat search screen
```

You get a one-page screen spec: the user and goal, the journey steps, the FRs covered, **what the screen must show, in priority order, with evidence**, the actions, the states, and what is not on this screen. It says nothing about visual style. The team edits it and sets `Status: approved`. Only then can the AI build screens.

```
/build-prototype seat search screen
```

The AI asks how the three directions should differ. They must differ in a real design question (what comes first, density, navigation), and at least one direction must also try a different look. A different color alone is not a direction.

You get files A, B, and C with the normal state and the other states you wrote text for (2 states in Lab 9, all 4 in the final version), real measurements (contrast, button size, position of the answer), and `notes.md`, which lists the decisions the AI made itself.

```
/converge
```

You score each direction against the evidence from 0 to 2, then choose. The AI drafts the decision log row and makes `compare.html`, a page that shows the directions side by side in phone frames. A tie means you need more evidence, not a vote on taste.

Edit by hand, then run `/audit-prototype`. It only reports, and it also works on a screen of an existing system.

## 5. System: `/design-system`

Use this only after a direction is chosen. The AI extracts the components you really use into `DESIGN.md` section 4, with states, measured contrast, and reasons. It also makes `design-system.html`, which you can hand in and use to build the components in Figma.

## 6. Test: `/sync-test-plan`

You get measurable Given-When-Then acceptance criteria, a test plan, and test cases. Test with real users, put your notes in `04-testing/02-test-result/`, and run the skill again to summarize the results. The AI never simulates users.

## 7. Submit

- The decision log (the instructor sets the minimum number of rows)
- `05-retrospectives/ai-use-statement.md`
- `06-log/`, as your AI log

---

## Keeping token cost low

- Give the whole request in one message.
- Work on one screen per run.
- Audit one screen at a time, not the whole project.
- Start a new session for each step. The files are the memory, not the chat.
