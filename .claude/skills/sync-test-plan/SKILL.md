---
name: sync-test-plan
description: >
  Write or update acceptance-criteria.md (Given-When-Then per FR/NFR), the usability test plan,
  and test cases per feature in docs/04-testing/; after real tests, turn the team's notes into
  findings and decision-log candidates. Never simulates users. Adapted from starter kit v1. Use
  when the user types /sync-test-plan or says "write acceptance criteria", "plan the usability
  test", "เขียน acceptance criteria", "วางแผนทดสอบ".
---

# Sync test plan

## Steps

1. Read `user-stories.md` (its criteria are the starting point), `feature-list.md`, and `backlog.md`
   and `user-journey.md` if they have content.
2. **Acceptance criteria**: at least one Given-When-Then per FR/NFR, grouped by feature (by story if the feature list is empty), heading
   `#### FR-01 (สูง) [[spec link]]`, items `AC-1`, `AC-2`. Split positive, negative and edge cases
   when the spec names them. UX criteria must be measurable (visible without scrolling at a
   given size, task completed without help, contrast at least 4.5:1), never "easy" or "nice".
3. **Test plan** (`test-plan.md`): prototype version, how many participants (leave the tester table for the team), 3 or 4 tasks written
   as situations that do not use words from the buttons, what to measure, which AC each task checks.
4. **Test cases** (`test-cases/{feature-slug}.md`): table TC-{feature}-{NN} | AC | steps |
   expected result.
5. **After testing**, only when real notes exist in `02-test-result/`: fill the findings table
   with counts and codes. Leave Severity empty: each member rates it. After the team has rated,
   draft decision-log rows for severity 3 and 4 problems, marked `[team to confirm]`.
6. Log.

## Rules

- Never role-play users or predict results.
- New needs found: list them in your report and ask the team to write a user story.
