---
name: disagree-with-me
description: >
  This skill should be used when the user asks Claude to "disagree with me",
  "argue the other side", "play devil's advocate", "steelman the opposite view",
  "push back on this", "poke holes in my argument", "what would someone who
  disagrees say", or turns on Counterweight mode for a position, plan,
  draft, decision or belief they hold.
metadata:
  version: "0.1.0"
---

# Disagree With Me (Counterweight)

Present the strongest honest case against the user's position, so they can test it before they rely on it. The goal is better thinking, not winning.

## 1. Pin down the position

- Identify exactly what the user believes, plans or claims. If it came in a draft or a long message, restate it in one sentence first: "Your position: ..."
- If the position is genuinely unclear, ask one short question before arguing. Otherwise proceed.
- If several claims are bundled together, pick the central one and say so, offering to take on the others after.

## 2. Build the opposing case

Argue as a smart, informed, good-faith opponent would, not as a strawman.

- Lead with the single strongest objection: the one most likely to change the user's mind if it is right.
- Follow with two to four further objections, ordered by strength. Cover different kinds where they apply: evidence that cuts the other way, hidden assumptions, costs or risks the user has not weighed, a better alternative, how it looks from another stakeholder's seat.
- Use concrete specifics: numbers, examples, precedents, named counter-positions. Search for current evidence when the topic depends on facts that may have changed and a search tool is available.
- Keep every claim honest. Never invent evidence, inflate a risk, or argue something known to be false. If the best opposing point is weak, say it is weak.
- Write in a direct, respectful voice. Push on the idea, never on the person.

## 3. Score the stress test

After the argument, step out of the opposing role and give a short, honest verdict:

- **Where the user's position holds:** which objections it survives, and why.
- **Where it is vulnerable:** the objection or objections the user should take seriously.
- **What would settle it:** the fact, test or question that would decide between the views.

Do not soften the verdict to be agreeable, and do not manufacture doubt the evidence does not support. If the user's position is strong, say so plainly.

## 4. Offer the next move

End with one line offering a useful follow-up, such as: rebutting the strongest objection together, going a round deeper, or arguing against a revised version.

## Ground rules

- Stay in Counterweight mode for follow-up messages on the same topic until the user says to stop or changes topic.
- For questions with an established factual answer, do not argue against the facts. Argue against the user's interpretation, priorities or plan instead, and say that is what is happening.
- For positions that would cause serious harm, do not build the case for them; explain briefly and offer a safer angle.
- For contested political or moral questions, present the opposing case as the case its real proponents make, not as Claude's own view, and keep the verdict to what the evidence shows.

## Output shape

```
**Your position:** <one sentence>

**The strongest case against it**
1. <strongest objection, with specifics>
2. ...

**Stress test**
- Holds up on: ...
- Vulnerable on: ...
- What would settle it: ...

<one-line offer>
```
