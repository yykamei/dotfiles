# Interface Copy

> Loaded by the `css` skill. See `../SKILL.md` for the overview and the
> decision checklist.

## Contents

- Words Are Design Content
- Labels and Actions
- Japanese and CJK
- Errors and Empty States
- Tone
- Decision Checklist

## Words Are Design Content

Copy is part of the interface, not filler around it. Before writing,
decide what the page must say and how those words help someone use it.
Apply the same restraint to words that you apply to spacing and color.

This reference covers interface copy only; long-form content strategy is
out of scope.

## Labels and Actions

- Name things by what the user understands, not by how the system is
  built: "Notifications", not "Webhook configuration".
- Describe what something is or does in plain terms instead of selling
  it.
- Use the active voice. A call to action says what happens: "Save
  changes", not "Submit".
- Keep an action's name through the flow: a button that says "Publish"
  produces a toast that says "Published".
- Use sentence case for Latin-script UI. Do not set labels in all caps.

## Japanese and CJK

The case rules above apply to Latin scripts. For Japanese and other CJK
interfaces:

- Case does not exist, so sentence case has no direct equivalent. Do not
  force a style to imitate it.
- Prefer 体言止め (noun-phrase endings) for labels and short actions, and
  です・ます調 (polite form) for sentences that explain or guide.
- Keep labels short and drop unnecessary punctuation. Do not insert
  spaces between Japanese words.
- Follow the product's existing conventions for full-width versus
  half-width characters and punctuation.

## Errors and Empty States

- Say what went wrong and how to fix it, in the interface's voice.
- Do not apologize, and do not stay vague about what happened.
- Treat an empty screen as an invitation to act: say what the person can
  do next.

## Tone

- Keep it conversational and plain: short verbs, no filler.
- Match the tone to the brand and the audience, not to the author's
  personality.
- Let each element do one job. A heading introduces, a label names, and a
  hint explains.

## Decision Checklist

1. Would a new user understand this label without knowing the system? →
   Rename it in user terms.
2. Does the action name say what happens? → Use the result, in the active
   voice.
3. Is the same action named the same way everywhere? → Align the
   vocabulary.
4. Does an error explain what happened and what to do? → Add both.
5. Does the element have exactly one job? → Split it or remove the extra.
