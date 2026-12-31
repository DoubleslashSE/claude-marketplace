---
name: check
description: Tests whether a software requirements specification (SRS, spec, PRD, kravspec) is good enough to be built by Claude Code without anyone answering questions, by letting a fresh reader look for what a builder would have to guess. Use it before building from a spec, after writing or changing one, and whenever the user asks if a spec is clear, complete, ready, testable or "good enough to implement", also when they only say "check my SRS" or "can this be built". Gives a verdict, at most ten questions with recommended answers, and text to put into the spec.
---

# Check a specification before it is built

A builder that meets a gap does not stop. It guesses, builds on the guess, and the owner finds out when the product is done. This check finds those guesses first.

You cannot judge this well by reading the document yourself, least of all if you helped write it: you fill the gaps from memory without noticing. So a fresh subagent does the finding, and your work is to look up what it claims and to weigh it.

## 1. Prepare

Find the specification (a file, or a linked document that you export to Markdown). Make a new folder `srs-check/` beside it, or in the current folder if it came from a link, and copy it there as `srs.md`. The reader gets only that copy. Tell it nothing about the project, about earlier talks, or about what you suspect.

## 2. One reader, slowly

Start one general-purpose subagent with the prompt in `references/reader.md`, as it stands, with the folder filled in. It works through the text section by section and writes a list of every fault to `srs-check/findings.json`.

One slow reader with a list of what to look for finds as much as several quick ones, at a fraction of the cost. What makes the difference is that it goes through every section and that rights and personal data are asked about by name, since these are what a general question misses. If the specification is longer than about 25,000 words, use two, each with half of the sections as its own but the whole text to read.

## 3. Weigh

Read `findings.json` in full. Join what has one cause. For each, ask what would really happen if nobody mended it:

- **Must be answered:** a sensible builder could build the wrong thing, and it concerns money, access, privacy, lost data, law, or whether a main flow can be finished.
- **Gets a default:** it matters somewhat, and one answer is clearly the sensible one. Write it, so that it is a decision and not a guess.
- **Left to the builder:** nobody would notice or care, or it is cheap to change. Count these, and do not list them. A specification that settles everything is long, hard to read, and costs more to build from than it saves.

Look up every finding in the text before you keep it. A reader overlooks answers that stand elsewhere, and a false alarm costs the owner's trust. Give the place in the text for each.

A finding of the first kind that is not among the ten questions must still stand in the report, under defaults or contradictions. Go through the list once more at the end to see that none has fallen away.

## 4. Report

Write `srs-check/report.md`, in the language of the specification, for an owner who knows the business but need not know code:

```markdown
# Is this specification ready to build from?
**Verdict:** Ready | Ready when the questions are answered | Not ready, with the reason in one or two sentences.

## Questions for you
At most ten, the most costly first. Each: the situation in plain words, what the text says or does not say (with place), the recommended answer and why, and what goes wrong with a bad guess.

## Defaults I suggest
| What is open | Place | Suggested text |

## Contradictions and rules without effect
| What | Places | Suggested text |

## Can it be tried out?
What is missing for a person or a test to start the product, fill it with data, act as each role, move the clock, and see what it sends. With suggested text.

## How this was found
Number of findings, of those that fell away when looked up, and of details left to the builder, and what this check cannot tell.
```

More than ten that must be answered means that the specification is not ready. Say so, give the ten that open up most of the others, and name the areas where the rest lie.

"Suggested text" is ready to paste: it uses the document's own terms, numbering and tone.

Then tell the user the verdict and the questions in the chat, briefly, with the path to the report. Do not change the specification itself until the user has answered or asked for it. The decisions are theirs, and silently mended text hides that there was one.

## 5. After the answers

Put the answers and the accepted defaults into the specification. Then run steps 2 and 3 once more, on the changed parts and what they touch. Stop after that second round even if something small is left: a reader can always find more, and a specification polished for ever is never built.

## What this check cannot tell

Whether the specification describes what the owner really wants. Say this in the report, and suggest the one thing that helps: that they read the scenarios as stories from their own working day, and try an early version of the product.
