# Visual Direction

> Loaded by the `css` skill. See `../SKILL.md` for the overview and the
> decision checklist.

## Contents

- Ground the Direction in the Subject
- Draft a Direction Before Styling
- Defaults to Avoid
- Palette
- Layout and Alignment
- Motion
- Restraint
- Quality Floor
- Decision Checklist

## Ground the Direction in the Subject

A styling decision is good when it belongs to this product. Before choosing
colors or type, know the subject, the audience, and the page's primary job.
If the brief does not say, propose one concrete subject, audience, and job,
and confirm it before building.

The subject's industry, materials, and vernacular are where distinctive
choices come from. A toy for children aged 8–11 and a dashboard for
financial analysts should not share a palette or a typeface. Build with the
brief's real content rather than placeholder text, so layout decisions are
tested against real lengths.

## Draft a Direction Before Styling

Write a short direction before touching CSS:

- **Palette** — 4–6 named values (hex or OKLCH) with a role for each:
  surface, text, accent, and any semantic colors.
- **Type** — one or two families and their roles, plus the scale.
- **Layout** — a one-sentence concept per candidate, with the alignment
  (left, centered, justified) and a rough ASCII wireframe.
- **Principles** — what should make this page recognizable.

Compare two or three layout sketches before choosing. Then review the
direction against the brief: if a part would appear for any similar page,
it is a default rather than a decision. Revise it and say what changed.

## Defaults to Avoid

These directions are legitimate when the brief asks for them. Where the
brief leaves an axis free, they are defaults rather than choices, and they
read as templated:

1. **Warm cream, high-contrast serif, terracotta accent** — near `#F4F1EA`
   with `#D97757` and a display serif.
2. **Near-black with one acid accent** — a single bright green or vermilion
   on a near-black background.
3. **Broadsheet** — hairline rules, zero border-radius, dense
   newspaper-like columns.
4. **SaaS card kit** — identical rounded cards, one radius at every
   hierarchy level, the same soft shadow under each, and gradient washes
   as decoration.
5. **Template chrome** — a tracked all-caps eyebrow above every heading,
   meta strings joined with middle dots, `WORD — fragment` labels, tinted
   near-black instead of black, monospace for small labels, and `→`
   appended to every link or button.

Also watch the typographic tells collected in
[`typography.md`](typography.md#default-treatments-to-avoid).

## Palette

- Name 4–6 values and give each a role. An unnamed color drifts.
- One accent carries emphasis. Keep semantic colors (danger, success,
  warning) separate; they must not double as brand accents.
- Build variants with `color-mix()` or relative color syntax instead of
  adding more hex values.
- Check every text-on-surface pair for contrast at the sizes it is used.
  A palette that fails contrast is not finished.
- Prefer OKLCH for perceptual uniformity; hex is fine for one-off values.
  See [`responsive-tokens.md`](responsive-tokens.md) for tokens.

## Layout and Alignment

- The hero is the first thing a viewer sees. Open with the most
  characteristic thing in the subject's world, in its most natural form: a
  headline, an image, an animation, or a live demo. A big number with a
  small label and a gradient accent is a default; use it only when it is
  genuinely the best option.
- Choose one alignment and keep it. Mixing left, centered, and justified
  sections without a reason reads as indecision.
- Structural devices — outlines, rules, numbering, eyebrows, dividers,
  labels — should encode information. Numbered markers (01 / 02 / 03) are
  correct only when the content is a real sequence.
- Use Grid to express the layout in markup, not to draw boxes. See
  [`markup.md`](markup.md).
- Test long headings and long words at the narrowest width.

## Motion

- Use non-triggered motion once, deliberately: one page-load sequence or
  one reveal. Fade-and-slide on every section and hover transitions on
  every card are the generic default.
- Motion that answers a person's action (opening, expanding, confirming)
  is welcome when it shows what changed.
- Respect `prefers-reduced-motion` for every non-essential animation, and
  never make content depend on an animation completing.

## Restraint

- Spend boldness in one place. Let one element be the memorable thing and
  keep everything around it quiet.
- Remove one accessory before shipping. If a border, shadow, gradient, or
  label does not serve the brief, cut it.

## Quality Floor

A quality floor is not a feature. Before calling the styling done, verify:

- The page works at mobile width without horizontal scrolling.
- Every interactive element has a visible `:focus-visible` style.
- Text and controls meet contrast requirements against their backgrounds.
- Non-essential motion is disabled under `prefers-reduced-motion`.
- Long content neither overflows nor collides.

## Decision Checklist

1. Can I name the subject, audience, and primary job? → If not, decide
   them before choosing colors or type.
2. Would this palette or type appear for any similar page? → Treat it as a
   default and revise it.
3. Does the brief ask for one of the catalog looks? → Follow the brief;
   otherwise do not spend a free axis on a default.
4. Is the emphasis in one place? → Move it there and quiet the rest.
5. Does each structural device encode information? → Keep it; otherwise
   remove it.
6. Is the motion triggered by a person or by page load? → Keep at most one
   load moment, and respect reduced motion.
7. Does the result still work on mobile, with keyboard focus, and at
   readable contrast? → Fix it before shipping.
