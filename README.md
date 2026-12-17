# slop-it

A Claude skill that turns any visual creation into a maximal **WOW effect** showpiece:
a background that moves, Apple-style illuminated liquid glass, motion everywhere, the
key message huge and understood in one second, and proactive ideas — while keeping
everything that already identifies the thing.

It is deliberately generic: it says what the result must *feel* like, never what to put
in it or which tools to use. It works for apps, websites, games, templates, slides,
posters, greeting cards, images and anything else visual.

## Install

Copy the skill folder into your Claude skills directory:

```bash
mkdir -p ~/.claude/skills/slop-it
cp SKILL.md ~/.claude/skills/slop-it/
```

Then ask for a "wow effect", "effetto wow", "make it pop", "liquid glass", or invoke it
directly with `/slop-it`.

## Contents

- `SKILL.md` — the skill.
- `evals/` — test cases (prompt, expected outcome, graders) in the `claude plugin eval`
  layout. Not needed to use the skill.
