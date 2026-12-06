# Typography and Measure

> Loaded by the `css` skill. See `../SKILL.md` for the overview and the
> decision checklist.

## Contents

- Choose the Typefaces
- The Type Scale
- Line Length and Line Height
- Headings as Visual Elements
- Default Treatments to Avoid
- Reading Measure
- Relative Units in Measure Tokens
- Heading Wrapping
- Decision Checklist

## Choose the Typefaces

Pick one family, or two that are clearly distinct. Choose for the subject
rather than reaching for the same default stack on every project; when the
brief names a typeface, use it.

- One family can carry display and body when it has enough weights and
  widths.
- Two families need a clear division of labor — display versus body — not a
  subtle variation.
- Load only the weights and styles actually used. A variable font serves
  many weights from one file.
- Provide a fallback stack in the same voice (serif or sans) so the page
  keeps its character while the web font loads.

## The Type Scale

Keep the scale small and use it consistently. A handful of steps with a
steady ratio, plus intentional weight, width, and letter-spacing, reads
more deliberate than many ad-hoc sizes.

```css
:root {
  --step--1: 0.875rem;
  --step-0: 1rem;
  --step-1: 1.25rem;
  --step-2: 1.5rem;
  --step-3: 2rem;
}
```

Prefer `rem` so the browser's font-size setting still applies. Use
`clamp()` for a fluid step when the layout calls for it — see
[`responsive-tokens.md`](responsive-tokens.md).

## Line Length and Line Height

- Keep Latin body lines under about 80 characters. Serif text can run
  slightly longer than sans-serif.
- Keep CJK body lines to about 40 characters or fewer. WCAG 2.1 success
  criterion 1.4.8 (AAA) uses 80 characters for Latin scripts and 40 for
  CJK; when both scripts share a column, the CJK limit wins.
- `ch` measures the width of "0", so it underestimates CJK width. Set a
  CJK measure with `em` or an explicit `rem` value instead. `40em` tracks
  the font size; use `rem` when the token is shared across type sizes.
- Give serif body text a little more line-height than sans-serif.
- Set the measure on the column that owns the text, not on each heading and
  paragraph (see Reading Measure).

## Headings as Visual Elements

When a heading is the design, treat the type itself as the element: size,
weight, width, case, and spacing. Do not repeat the same information in a
second treatment, such as a badge that restates the heading.

## Default Treatments to Avoid

These are common tells of a generated page. They are not forbidden, but
choose them only when the brief calls for them:

- Accenting a single word in a headline with italic, bold, or another color.
- Setting labels in all caps.
- Adding an eyebrow label above every heading.
- Reusing the same geometric sans and the same scale on every project.

## Reading Measure

The reading measure is the inline size that the text column occupies. Set
it on the column or decorated wrapper that owns the text, not on each
heading and paragraph independently. When the wrapper draws a border or
background, a capped child and the wrapper's box disagree at the inline
end.

```css
/* Good: the column owns the measure; its border matches the text. */
.article {
  max-inline-size: 40rem;
  border-block-end: 1px solid var(--color-border);
}
```

```css
/* Avoid: the border spans the article, but the text stops earlier. */
.article {
  border-block-end: 1px solid var(--color-border);
}

.article h1,
.article p {
  max-inline-size: 40rem;
}
```

If the border is intentionally wider than the text (a full-width
divider), keep the larger width and make that choice explicit.

## Relative Units in Measure Tokens

Relative units in a custom property resolve against the element that uses
the property, not the element where it is declared. When the same measure
should apply to a heading and body text, use `rem` or `px`; `em` resolves
against each element's own font-size and gives the token a different
physical width per consumer.

```css
:root {
  --measure: 40rem;
}
```

## Heading Wrapping

`text-wrap: balance` equalizes line lengths. On narrow headings it can
leave a noticeable gap at the inline end and change the line count
compared with default wrapping. Choose it deliberately and compare it
with `wrap` at the narrowest supported width. Default wrapping fills each
line but may leave a short last line; `text-wrap: pretty` targets orphans
and is not a substitute for balancing.

## Decision Checklist

1. Is the typeface chosen for this subject, or is it the stack I use on
   every project? → Choose for the subject.
2. Is the scale small and consistent? → Use a few `rem` steps, not ad-hoc
   sizes.
3. Is body text under the script's limit — about 80 characters for Latin,
   about 40 for CJK? → Set the measure on the column.
4. Does a decorated container frame the text? → Set the measure on the
   container, not on each text child.
5. Is the measure shared across type sizes? → Use `rem` or `px`, not `em`.
6. Is `text-wrap: balance` on a heading? → Check the inline-end gap and
   the line count at narrow widths before keeping it.
7. Am I accenting one word, setting labels in all caps, or adding an
   eyebrow? → Remove it unless the brief asks for it.
