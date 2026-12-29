# Design system (DESIGN.md)

**The team writes this file; no skill creates it** (the v1 rule). It starts empty on purpose. The Intro2SE v2 kit shipped default values (blue, system fonts, 12 px corners, shadows), many teams kept them, and their work looked the same.

- `/check-design` checks that the file is complete, computes contrast, and writes the CSS from the table
- `/design-system` adds components to section 4, only after a direction is chosen
- Every value needs a reason that cites the user, the context, or evidence. "Looks nice" is not a reason

## 1. Identity

- Product name:
- Three tone words: 1. ____ 2. ____ 3. ____
- Why this tone fits our users (cite evidence):
- We never say:
  -
- Mood board (`moodboard/`, about 6 images):

| File | Shows | Why it fits |
|---|---|---|
| | | |

- Signature element: what it is, where we use it, why it is ours:
- Deliberately avoided:
  -

## 2. Tokens

| Token | Value | Reason | Contrast (`/check-design`) |
|---|---|---|---|
| `--color-primary` | | | |
| `--color-on-primary` | | | on primary: |
| `--color-secondary` | | | |
| `--color-bg` | | | |
| `--color-surface` | | | |
| `--color-border` | | | non-text only |
| `--color-text` | | | on bg: |
| `--color-muted` | | | on bg: |
| `--color-success` | | | |
| `--color-warning` | | | |
| `--color-danger` | | | |
| `--font-heading` | | must support Thai if any screen text is Thai | |
| `--font-body` | | must support Thai if any screen text is Thai | |
| type scale | | | |
| spacing scale | | | |
| `--radius` | | | |
| `--shadow` | | or "none" with a reason | |

Thai fonts to consider: Noto Sans Thai, IBM Plex Sans Thai, Sarabun, Prompt, Kanit, Anuphan, Bai Jamjuree, Chakra Petch.

```css
:root {
  /* /check-design writes this block from the table above */
}
```

## 3. Constraints and accessibility

- Platform and screen size (e.g. mobile 390 x 844), because:
- Interface language:
- WCAG 2.2 AA: contrast 4.5:1, focus, labels, tap 44 x 44 px, text 16 px, colour not the only signal
- Every key screen: empty, loading, error, success
- Limits from research:
  -

## 4. Components (added by `/design-system`)

Empty until a direction is chosen. Each component: purpose, tokens, states, measured contrast, snippet, do and don't, reason (decision log row or evidence code).
