# slop-it

A Claude skill that turns any visual creation into a maximal **WOW effect** showpiece:
a background that moves, Apple-style illuminated liquid glass, motion everywhere, the
key message huge and understood in one second, and proactive ideas — while keeping
everything that already identifies the thing.

It is deliberately generic: it says what the result must *feel* like, never what to put
in it or which tools to use. It works for apps, websites, games, templates, slides,
posters, greeting cards, images and anything else visual.

## Install

With the [skills](https://skills.sh) CLI:

```bash
# for every project (user-level)
npx skills add vittoriolazzaro93-stack/slop-it -g

# only for the current project
npx skills add vittoriolazzaro93-stack/slop-it
```

Or by hand: copy `SKILL.md` into `~/.claude/skills/slop-it/`.

Then ask for a "wow effect", "effetto wow", "make it pop", "liquid glass", or invoke it
directly with `/slop-it`.

## Contents

- `SKILL.md` — the skill.
- `evals/` — test cases (prompt, expected outcome, graders) in the `claude plugin eval`
  layout. Not needed to use the skill.
