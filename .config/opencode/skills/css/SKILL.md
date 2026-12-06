---
name: css
description: Load when authoring or editing plain CSS files (`.css`) or shaping the look of a UI with CSS. Scope-first component styling with `@scope`, cascade layers, shallow nesting, minimal markup and classes, spacing, typography, visual direction, interface copy, container queries, and design tokens. Detailed material lives in `references/`.
---

# CSS

Principles and guidelines for writing modern plain CSS. The detailed rules
and worked examples live in reference files; this top-level document is a
launchpad and a quick decision aid.

Structure is half of the job. The other half is the visual direction —
palette, typography, layout, motion, and the words that ship with them —
and it belongs to this skill because those decisions land in the same CSS.
See Design Workflow below and `references/visual-direction.md`.

This skill targets current browsers. `@scope`, native nesting, cascade
layers, container queries, and custom properties are Baseline features —
prefer them over the naming conventions and preprocessor tricks older
methodologies (BEM and its relatives) used to solve specificity and
containment. `@scope` replaces class-naming discipline: draw the
component boundary with `@scope`, style its parts with element selectors
inside the block, and invent a class only where it earns its name (see
`references/architecture.md` and `references/cascade.md`).

## Scope

This skill applies to **plain CSS files (`.css`)** and to the markup and
interface copy written alongside them.

- **Sass / Less**: out of scope. Sass parent-selector concatenation
  (`&-suffix`) is valid in those preprocessors. The concatenation
  prohibition in `references/architecture.md` exists because pure CSS
  has no string concatenation — it still applies to the CSS output, not
  to `.scss` authoring. Mixed projects: apply the CSS rules to the
  plain CSS portion and the copy guidance to the markup.
- **CSS Modules / CSS-in-JS**: scoping is handled by the toolchain
  there (CSS Modules, styled-components, Emotion, vanilla-extract,
  etc.), so class-identity concerns do not apply. Cascade, spacing,
  markup, typography, visual direction, responsive, and token principles
  still apply because they are about what the CSS does, not how classes
  are named. Interface copy lives in the markup rather than the CSS, so
  the copywriting reference applies whenever you write that markup,
  regardless of the CSS toolchain.

## Design Workflow

Do not start with declarations. Establish a direction first, then let the
CSS implement it.

1. **Ground it.** Name the subject, the audience, and the page's primary
   job. If the brief does not say, propose one and confirm it.
2. **Draft a direction.** Write 4–6 named palette values with roles, one
   or two typefaces and their roles, a layout concept with alignment and
   an ASCII wireframe, and the principles that make this page
   recognizable.
3. **Review against the brief.** If a choice would appear for any similar
   page, it is a default; revise it and say what changed. Check
   `references/visual-direction.md` for the defaults to avoid.
4. **Build.** Follow the structural principles below and the relevant
   references.
5. **Critique.** Look at the result — take a screenshot when the
   environment supports it — remove one accessory, and verify the quality
   floor: mobile width, keyboard focus, contrast, and reduced motion.

## Reference Files

Load the relevant reference when working on a specific concern:

| Concern                                                                     | File                                                                 |
| --------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Scope roots, minimal classes, composition, nesting with depth limits        | [`references/architecture.md`](references/architecture.md)           |
| `@scope`, cascade layers, `:is()` / `:where()`                              | [`references/cascade.md`](references/cascade.md)                     |
| Container queries, design tokens, `:has()`, logical properties              | [`references/responsive-tokens.md`](references/responsive-tokens.md) |
| Avoiding layout-only wrappers and unnecessary classes                       | [`references/markup.md`](references/markup.md)                       |
| padding / margin / gap responsibilities; cross-axis stretch pitfalls        | [`references/spacing.md`](references/spacing.md)                     |
| Visual direction, defaults to avoid, palette, layout, motion, quality floor | [`references/visual-direction.md`](references/visual-direction.md)   |
| Typeface choice, type scale, reading measure, line length, wrapping         | [`references/typography.md`](references/typography.md)               |
| Interface copy: labels, actions, errors, empty states                       | [`references/copywriting.md`](references/copywriting.md)             |

## Quick Principles

If you only remember seven structural things:

1. **Draw the component boundary with `@scope`.** Style parts with
   element selectors inside the block — `@scope (.card) { h3 { … }
   img { … } }`. Bare selectors inside `@scope` contribute zero root
   specificity, so they stay easy to override. Don't name a part class
   where an element selector will do. See `references/cascade.md`.
2. **Reserve `class` for what earns a name.** Scope roots, variants
   (`.alert.danger`), states (`.is-*`, or preferably the platform's own
   attributes: `[aria-expanded="true"]`, `[aria-current="page"]`,
   `[disabled]`), script hooks, and reusable layout traits
   (`.no-stretch`). Never prefix a part name with its component name —
   the scope already provides the context. See
   `references/architecture.md`.
3. **Components stay independent.** A component nested inside another
   component keeps its own boundary; fix the parent layout or use a
   reusable trait instead of renaming the child. When a parent hosts
   other components, bound its selectors with a donut limit
   (`@scope (.parent) to (...)`). See `references/architecture.md` and
   `references/spacing.md`.
4. **Don't add `<div>`s for layout alone.** Prefer Grid over nested
   Flex containers when wrappers exist only to group rows or columns.
   See `references/markup.md`.
5. **Padding belongs to the component; spacing between siblings belongs
   to the parent (`gap`).** Margin on a reusable component is
   discouraged. See `references/spacing.md`.
6. **Declare layer order once.** Put `@layer reset, base, components,
   utilities;` at the entry point and keep all styles layered. Unlayered
   styles beat layered ones — use that only intentionally. See
   `references/cascade.md`.
7. **Responsive components respond to their container.** Prefer
   `@container` over `@media` for reusable components; keep values in
   design tokens (custom properties). See
   `references/responsive-tokens.md`.

### Visual Direction

If you only remember six visual things:

1. **Choose for this subject.** Palette, typefaces, and layout come from
   the subject, audience, and job — not from the stack you use on every
   project. See `references/visual-direction.md`.
2. **Avoid the default catalog.** Cream-and-terracotta, near-black with
   an acid accent, the SaaS card kit, and template chrome are defaults
   unless the brief asks for them. See
   `references/visual-direction.md`.
3. **Spend boldness once.** One memorable element; keep the rest quiet,
   and remove one accessory before shipping. See
   `references/visual-direction.md`.
4. **Type carries the personality.** Pick one or two families for the
   subject, keep the scale small, and hold body lines under about 80
   characters (about 40 for CJK). See `references/typography.md`.
5. **Words are design content.** Labels, actions, errors, and empty
   states use the user's vocabulary, the active voice, and one job per
   element. See `references/copywriting.md`.
6. **Motion answers action.** One page-load moment at most; motion that
   confirms a person's action is welcome; respect
   `prefers-reduced-motion`. See `references/visual-direction.md`.

## Decision Aid

Before writing or modifying CSS, ask:

- Is this a `.css` file, or a Sass/CSS-in-JS/CSS-Modules file? If the
  latter, see Scope above before applying this skill.
- Am I about to define a component? → One `@scope (root)` block; style
  parts with element selectors; add classes only for the root,
  variants, states, and hooks. See `references/architecture.md` and
  `references/cascade.md`.
- Am I about to name a part class (`.card-title`, `.nav-link`)? → Try
  an element selector inside the scope first; a part class is justified
  only when selectors would be ambiguous, the part is styled from
  outside, or JavaScript needs a hook. See `references/architecture.md`.
- Will this component host other components? → Add a `to (...)` donut
  limit so its selectors never restyle the children's internals. See
  `references/cascade.md`.
- Am I fighting specificity? Reach for `@layer` ordering, scoped bare
  selectors, or `:where()` before adding specificity or `!important`.
  See `references/cascade.md`.
- Am I about to add a `<div>` only for layout, or a `class` only for
  styling? Read `references/markup.md`.
- Am I about to add `margin` to a reusable component? Read
  `references/spacing.md`.
- Is this breakpoint about the viewport or the component's container?
  For reusable components, prefer `@container`. See
  `references/responsive-tokens.md`.
- Is this value (color, spacing, type) reused? Put it in a token
  (custom property). See `references/responsive-tokens.md`.
- Am I choosing colors, type, or layout? → Ground the choice in the
  subject and check the defaults to avoid. See
  `references/visual-direction.md`.
- Is the typeface the stack I use on every project, or is body text
  wider than the script's limit (about 80 characters for Latin, about 40
  for CJK)? → See `references/typography.md`.
- Is this a Japanese or other CJK interface? → Apply the CJK note in
  `references/copywriting.md` and the CJK line-length limit in
  `references/typography.md`.
- Is this about reading measure, measure units, or heading wrapping?
  Read `references/typography.md`.
- Am I writing a label, button, error, or empty state? → Treat it as
  interface copy. See `references/copywriting.md`.
- Am I adding motion? → One orchestrated moment at most, and respect
  `prefers-reduced-motion`. See `references/visual-direction.md`.
