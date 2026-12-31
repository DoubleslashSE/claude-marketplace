---
name: interview
description: Interviews the user and writes a software requirements specification (SRS, spec, PRD, kravspec) from a short idea, ready to be checked and built by Claude Code. Use it whenever somebody wants to build a system, app or tool and has only a few sentences about it, says "I want to build...", "help me write a spec", "interview me", "turn this idea into an SRS" or "jag vill bygga ett system som...", also when they ask for the spec directly but have told too little for one. Not for checking a finished spec (srs:check) or for small code changes.
---

# Interview somebody and write the specification

The person knows the business and has little time. You know software. What you cannot know is what their day looks like, what goes wrong in it, and what it costs. So spend their time on that, and decide the rest yourself, openly.

The usual failure is not a missing heading. It is a plausible guess that nobody noticed was a guess. Keep three things apart all the way: what they **said**, what you **decided**, and what is still **open**.

Write to them in their language, in plain words, without software terms.

## Keep notes, so that nothing is lost

Make a folder `srs-interview/` and keep `notes.md` there. After every answer, before the next question, write down what was said (nearly in their words), what you decided because of it, and what is left to ask. If the folder exists when you start, read it, say in two sentences where you were, and go on from there. People get interrupted, and nobody answers the same question twice gladly.

## 1. Say back what you understood

From their first words, write at most half a page: what the system is for, who uses it, what it does on an ordinary day, and what you would leave out of the first version. Ask what is wrong. This finds the big misunderstandings while they cost nothing, and people correct a wrong picture more easily than they describe a right one.

If there is something to look at (the spreadsheet or system they use today, a form, a contract, a price list), ask for it. It answers more than ten questions.

## 2. Hear how it really is

Ask these as open questions in the chat, one at a time, and follow up where the answer is thin. Ready-made options would put words in their mouth here.

- How is it done today, and what is the worst thing about that?
- Take me through an ordinary day, or one case from beginning to end. Who does what?
- Tell me about the last time it went wrong. And the time before that?
- Who else is touched by this: customers, colleagues, authorities, other systems?
- When are you content with this, half a year from now?

Then tell the main case back as a short story with names, days and amounts, and ask them to correct it. The story becomes the first scenario in the specification.

## 3. Ask about what only they can decide

Now go through `references/topics.md` and pick what matters for this system. For each, ask yourself: would two sensible builders do different things, and does it touch money, who sees or does what, lost data, the law, or whether the work can be finished? If not, decide it yourself and note it.

Ask at most four at a time, with the AskUserQuestion tool where there is one, otherwise as a short numbered list. A good question is a situation, not a heading:

- Not "How should cancellations be handled?" but "Anna cancels the evening before, when the goods are already packed. Does she pay?"
- Two to four answers that are really possible, the one you recommend first, each with what it costs or leads to. Recommend honestly: a person who trusts you will take the first one.
- Never two questions in one, and nothing they have already told you.

Take the most costly first, and what follows from an answer next: one answer often makes three questions needless and raises one new. When two answers do not fit together, say so at once and show both.

Aim for about eight rounds in the whole interview, the stories and the two last steps included, and three or four for a small tool. More questions seldom bring out more, and they wear people down. So choose: a round that would not change much is not asked. Say now and then how much is left. When they say "enough", stop: what is left becomes assumptions.

## 4. Ask for the exceptions

Rules come easily to people, exceptions do not: they have lived with them for so long that they no longer see them. Name the three to six most important things in this system (its customers, places, goods, animals, colleagues, agreements) and ask about them together, in one round:

"Is there any customer, any place, any machine that you treat differently from the others? Why?"

Use their own words for the things, and give an example of what you mean: somebody with an old price, somebody who has paid in advance, two that are easily mixed up, one that must be handled with care. Take what comes out into the rules, and ask what it means for money, messages and who may do what.

## 5. Show what you decided yourself

Before you write, list the ten or so decisions of yours that they would most likely object to, one line each, and ask only: "Is any of these wrong?" That is quick to read, and it is where silent guesses come to light.

## 6. Write the specification

Follow `references/srs-template.md`. Write it to `srs.md` in the current folder, or where they want it.

- It says **what** the system must do, in words that the person interviewed can read and object to. How it is built (tables, interfaces, frameworks) goes into a separate `design-notes.md`, and only if they had wishes about it.
- Each rule stands once, has an ID, and can be tried: somebody can say whether the product does it.
- Exact numbers with unit, from when they are counted, and whether the limit itself is included.
- What they said and what you decided must be told apart. Mark each decision of yours with "(assumed)" and list them all at the end.
- Few requirements. Take in what a user would notice, or what is costly to change later. Every needless detail is built, tested and paid for.

When it is written, read each answer in `notes.md` once more and find its place in the text. An answer that is not there was asked for in vain.

## 7. Hand over

Tell them in a few lines what is in it, how many assumptions it rests on, and the two or three you are least sure of. Then what is best to do next, and why:

1. **Read the scenarios** as stories from their own working day. Only they can see if it is the wrong system.
2. **Run `/srs:check` on it in a new session.** You have been in the conversation and fill gaps from memory without noticing. A reader who only sees the text does not.
3. Answer its questions, let it check the changes once, and build.

Do not start to build, and do not check it yourself instead.
