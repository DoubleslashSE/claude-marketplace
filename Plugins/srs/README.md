# srs

From a short idea to a specification that Claude Code can build from without asking.

| Skill | What it does |
|-------|--------------|
| `/srs:interview <a few sentences about the idea>` | Interviews you and writes `srs.md`. Asks about real situations, a few at a time, with a recommended answer to each. Decides small things itself and marks them as assumed. |
| `/srs:check <file>` | Has a fresh reader look for what a builder would have to guess. Gives a verdict, at most ten questions with recommended answers, and text to paste in. |

## Install

```
/plugin install srs --marketplace DoubleslashSE/claude-marketplace
```

## How to use them

1. `/srs:interview` in an empty folder. It keeps notes, so an interrupted interview can go on.
2. Read the scenarios as stories from your own working day.
3. `/srs:check srs.md` in a **new** session. The one that held the interview fills gaps from memory.
4. Answer its questions, and let it check the changes once more. New answers often collide with old rules.
5. Build. Afterwards, let a fresh session compare the running product with the specification.

Stop when nothing is left that concerns money, access, lost data or a main flow. A specification can always be longer.

## What is behind it

`check` was compared with a plain question to Claude ("is this specification good enough?") on a specification of 12,500 words, graded blind: it found 28 of 33 important gaps against 17, with no false alarms, at a bit more than twice the tokens. That is one specification, graded by the same model.
