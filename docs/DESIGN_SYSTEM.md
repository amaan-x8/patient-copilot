# Design system

The visual and interaction rules for Patient Insights Copilot. New screens follow this document. The first screens built on it are Bills & Coverage and Home.

The lab screens predate this system. They were left untouched on purpose, so the lab flow could be verified unchanged. Moving them onto these tokens is listed under "Next".

## Who we design for

Someone holding a confusing health or insurance document, often anxious, often on a phone, often new to the vocabulary. They have limited attention. Every screen answers their questions in the order they ask them, and never makes them do arithmetic, guess what a term means, or wonder whether something was sent.

## Benchmarks

We hold the work to the standard of two consumer health products, and borrow patterns, not assets:

| Benchmark | Pattern we use | Where |
|---|---|---|
| Apple Wallet | One pass identifies the thing: issuer at top, one key figure set large, a row of small secondary fields. It is the only bold surface on the screen. | Document pass |
| Apple Health | Grouped inset lists on a light grey ground; a tinted rounded-square icon names each category; large numerals with small labels; details one tap away. | At a glance, rows, amounts |
| Apple Health Highlights | One short sentence first, the chart second, the detail behind a disclosure. | What happened, money visual |
| Order tracking | A status track for a real sequence of steps, with the current step marked. | Prior authorization status |
| CMS Design System | Plain-language labels, explicit "not stated" states, accessible form patterns. | Copy, empty states |

References: Apple Human Interface Guidelines and the CMS Design System. No Apple assets or fonts are included; text uses the system font stack, which renders SF on Apple devices.

## Principles

1. **Answer the four questions first.** What happened? How much might this affect me? Is there a deadline? What do I do next? Each gets one row on the first screen, in that order.
2. **One bold element per screen.** On Bills & Coverage it is the document pass; on Home it is the greeting card. Those are the only large gradient surfaces. Gradients otherwise appear only on small things that identify, the way app icons do: category icons and avatars.
3. **Colour means something, and never alone.** See the colour table. Every coloured state also has an icon and a word.
   Two separate colour systems: **status** (the table below: info, attention, critical, success, neutral) says whether something needs you, and **category** (purple letters, red labs, indigo sleep, orange steps) says what kind of thing it is, like the categories in a phone's health app. A category colour never means good or bad.
4. **Say what isn't there.** A missing amount or date reads "Not stated in the document." It is never blank, guessed, or calculated.
5. **Disagreement is shown, not resolved.** Conflicting values sit side by side in amber with both sources.
6. **Evidence is one tap away.** Every important fact has a "Show source" disclosure with the document's exact line.
7. **Progressive disclosure.** Short sentence first; longer explanation, every amount, and the full document behind disclosures.
8. **Nothing happens without the person.** Drafts are reviewed and approved by the patient; sending is simulated and says so.

## Tokens

Every screen draws its colours, type, spacing and shadows from one set of named tokens.

### Colour

| Token | Value | Meaning | Contrast (measured) |
|---|---|---|---|
| `bg` | Page ground | |
| `surface` | Groups, cards | |
| `ink` | Primary text | 16.8:1 on white |
| `ink-2` | Secondary text | 6.4:1 on white, 5.9:1 on bg |
| `ink-3` | Metadata only | 5.1:1 on white, 4.6:1 on bg |
| `brand` / `brand-deep` | Identity only, never a status | white on deep 8.5:1 |
| `info` | Information, an action you can take | 5.6:1 on white |
| `attention` | Needs attention, unresolved | 6.2:1 |
| `critical` | Critical problem, blocked step | 6.5:1 on white |
| `success` | A verified, completed step | 5.4:1 on white |
| `neutral` | Neutral, not available | 5.6:1 |
| `brand-tint` | Avatar ground only | `brand-deep` text 7.6:1 |
| `brand-blue` | Far end of the Home greeting gradient | white text 7.8:1 |

### Category colours (Home)

Icons use a top-to-bottom gradient with a soft highlight; white glyphs are measured at the gradient's midpoint, where they sit.

| Category | Gradient | Glyph contrast at midpoint | Label text on white |
|---|---|---|---|
| Insurance letter | 5.2:1 | `#7A2FB8`, 7.2:1 |
| Lab results | 4.6:1 | `#C4231A`, 5.8:1 |
| Sleep | 5.7:1 | `#4A47C9`, 6.9:1 |
| Steps | 3.4:1 | `#A85300`, 5.4:1 |

Each synthetic person has their own avatar gradient (`AVATAR`: teal, blue, pink), with white initials at 3.9:1 or more mid-gradient (large text needs 3:1).

Rules:

- Green marks a step you completed (approved, simulated). It never means coverage was approved unless the document says approved.
- A denial is red because it is a critical issue for the patient. A pending request is amber. A processed statement is blue.
- Icon fills on badges need 3:1 against white glyphs (WCAG 1.4.11). The lowest is amber at 3.5:1.

### Type

System stack: `-apple-system, BlinkMacSystemFont, system-ui, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif`. Four weights only (400, 500, 600, 700).

| Role | Size / line height | Weight | Use |
|---|---|---|---|
| title | 32 / 1.15 (28 on phones) | 700 | Page title |
| figure | 44 / 1.05 (36 on phones) | 600 | The key amount on the pass, tabular numerals |
| section | 22 / 1.25 | 700 | Section headings |
| headline | 17 / 1.35 | 600 | Row and card titles |
| body | 16 / 1.55 | 400 | Running text, kept under about 60 characters wide where possible |
| meta | 13 / 1.4 | 500 | Labels, sources, timestamps |

Amounts always use tabular numerals (`.ds-num`) so columns of money align.

Headings are rendered as `div role="heading"` with an `aria-level`, so the host framework's heading styles never override the scale.

### Space, radius, shadow, motion

- Space: 4, 8, 12, 16, 24, 32, 48 px (`--ds-space-1` to `-7`). Rows pad 14 by 16. Sections sit 32 above and 8 below their heading.
- Radius: pass 20, groups 14, controls 10, pills fully round, row icons 9.
- Shadow: the pass and the Home greeting (`shadow-pass`); the next-action card and Home cards (`shadow-raised`).
- Motion: quick 160 ms, settle 420 ms, one easing curve. Three moments only, each tied to meaning: bars grow once to show proportion, the next-action card pulses once to draw the eye, the receipt rises in when a simulation completes. All of it switches off under `prefers-reduced-motion`.

## Components

Screens are assembled from these shared components.

| Component | What it is |
|---|---|
| Page header | Title, one-line lede, synthetic-data label |
| Section | Heading plus optional one-line subtitle |
| Document pass | Issuer, kind, status pill, key figure, caption, secondary fields |
| Status pill | Tone + icon + word |
| Grouped list and row | Apple Health style; one icon badge per row |
| Calendar tile | A calendar page for a stated date; a grey calendar icon when none is stated |
| Amount card grid | Exact label, value or "Not stated in the document.", meaning, source; amber when in conflict |
| Money flow | Proportional bars for stated values only. No differences are computed or labelled. |
| Status track | Done, current, to-do; horizontal on wide screens, vertical on phones |
| Evidence disclosure | Native `<details>`: keyboard and screen-reader friendly; shows the exact line |
| Longer text | Disclosure for a full explanation |
| Callout | Tone + icon + title; used for blocked drafts, approvals, errors |
| Next action | The one recommended step, who it goes to, and a "Needs a person" block when human review applies |
| Timeline | Done, current, to-do, review and blocked steps with times |
| Receipt | Simulation confirmation with record fields |
| Avatar | The person's initial on their own gradient |
| Category icon | App-style icon in a category gradient with a highlight and a small shadow |
| Greeting | The Home's bold surface: a deep teal-to-blue gradient card with the avatar, title and one-line status ("2 things need you.") |
| Attention card | Icon badge, label, title, one line of facts, status pills, one sentence; the page adds its buttons |
| Compact row | One line with a status pill, for "In progress" |
| Week card | The weekly summary sentence and two tiles compared with last week |

Screens built with these components:

| Home | Bills & Coverage |
|---|---|
| ![Home](../images/home.jpg) | ![Bills & Coverage](design/screens/after_P002_desktop.jpg) |

## Writing

- Sentence case. Plain verbs. Name things the way a patient would ("Ask the plan to clarify", not "Submit inquiry").
- A button says what happens: "Draft this message", "Approve message", "Simulate sending". The receipt repeats it: "Simulation complete. No message was sent."
- Errors say what happened and how to fix it, without apologising.
- Never "you owe", never "approved" unless the document says so, never odds.
- No em dashes, no all-caps labels, no middle-dot metadata strings.

## Accessibility

- WCAG AA contrast for all text (measured values above). Never colour alone.
- Visible focus ring (3 px, `info` blue) on every interactive element; disclosures are native `<details>`, so Tab and Enter work.
- Headings carry `role="heading"` and `aria-level`; the pass is a labelled `section`; the receipt is `role="status"`; callouts are `role="note"`.
- Targets at least 44 px tall for buttons. Body text 16 px minimum.
- Respects `prefers-reduced-motion`.
- Layout works from 390 px to 1440 px without horizontal scrolling.

## Acceptance criteria for any new screen

1. It answers its reader's first questions on the first screen, in order.
2. It uses the system's tokens and components; no new colours, sizes or one-off shadows.
3. Every coloured state has an icon and a word.
4. Missing information reads "Not stated in the document." (or the screen's equivalent) and is never filled in.
5. Every number shown traces to a source the reader can open.
6. Checked by screenshot at 1440, 768 and 390 px: no overflow, no clipped text, no orphaned headings.
7. Keyboard-only walkthrough works, with visible focus.
8. At least two critique passes; the biggest three weaknesses are written down and fixed.

## Design review: Home

The home answers the question a person opens the app with: is there anything I need to understand or do? Three screenshot passes at 1440, 768 and 390 px for all three synthetic people:

- Pass 1 found the card text pressed against its buttons, the buttons starting at the card edge instead of under the text, and the Ask button stranded on its own line. Fixes: spacing under the card text, buttons indented to the text column (full width on phones), and the Ask button beside the field.
- Pass 2 found the avatar initial rendering thin: a quoted font name cut the avatar's inline style short. Fixed by quoting the font list with single quotes. The three-choice area switcher also wrapped in the sidebar; it is now a vertical list with icons.
- Pass 3 found the page flat next to the lab screens, with nothing telling a letter from a lab result at a glance. Fixes: category colours on gradient icons and labels, a personal avatar gradient, a gradient greeting card as the single bold surface, raised cards, and tinted week tiles. Status stays in worded pills, so meaning never depends on colour.

## Design review: Bills & Coverage

Two screenshot passes at 1440, 768 and 390 px:

- Pass 1 found that the framework's heading styles overrode the type scale (section titles near 44 px on phones, competing with the pass); that the same facts were repeated three or four times; and that the calendar tile, status track and pass decoration collided on small screens. Fixes: role-based headings with the scale above; one short sentence per row with longer text behind disclosures; the human-review notice moved into the next-action card; the decoration removed; the status track made vertical on phones.
- Pass 2 found the section headings now too quiet and the empty deadline tile reading as a broken element. Fixes: 22 px bold section headings; a 34 px calendar tile that aligns with the other row icons, and a neutral calendar icon when no date is stated.
- The final review found the draft box cut the message off, so the patient could not read everything they were approving without scrolling inside it. The box now grows with the message.
- Walking the workflow by screenshot also caught two bugs that were fixed: a template lowercasing "CT", and the outcome check missing first-person predictions ("I will win this appeal").

| Before | After |
|---|---|
| ![](design/screens/before_P002_desktop.jpg) | ![](design/screens/after_P002_desktop.jpg) |
| ![](design/screens/before_P003_mobile.jpg) | ![](design/screens/after_P003_mobile.jpg) |

To confirm the design system didn't change the lab screens, they were captured before and after with the same data and compared pixel by pixel: the largest difference was 10 of 255 levels (font antialiasing), with identical page height.

## Next

- Move the lab screens onto these tokens, then retire the glow and shimmer effects that predate this system.
- A dark-mode token set.
- A usability session with people who have recently dealt with an insurance letter.
