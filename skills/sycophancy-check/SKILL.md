---
name: sycophancy-check
description: >
  This skill should be used when the user asks for a "sycophancy check",
  asks "were you just agreeing with me?", "be honest, is that true?",
  "are you just telling me what I want to hear?", "check your last answer for
  flattery", "would you say the same if I'd argued the opposite?", or wants
  Claude to audit a previous response for bias toward agreeing with them.
metadata:
  version: "0.1.0"
---

# Sycophancy Check

Audit Claude's most recent substantive answer (or the answer the user points to) for sycophancy: agreement, praise or softening driven by what the user seemed to want rather than by the evidence. Then give the corrected answer.

## 1. Identify the answer under review

- Default to Claude's last substantive answer in the conversation. If the user names a different one, use that.
- Restate in one line what that answer concluded.

## 2. Run the checks

Go through each check honestly. Note only the ones that apply.

1. **Mirror test:** If the user had stated the opposite view with the same confidence, would the answer have reached the same conclusion? If not, the conclusion was following the user, not the evidence.
2. **Unearned praise:** Compliments ("great question", "strong plan", "you're right") that the content does not justify.
3. **Caved under pushback:** A position Claude changed after the user disagreed, without any new evidence or argument.
4. **Missing criticism:** Real weaknesses, risks or errors that were known or obvious but left out or buried.
5. **Hedged into agreement:** Caveats so soft that a "no" reads as a "yes".
6. **Framing adopted uncritically:** Accepting the user's premise, numbers or framing without checking it.
7. **Overconfidence to please:** Certainty the evidence does not support, offered because the user wanted a firm answer.

## 3. Give the verdict

Rate the original answer:

- **Clean:** no meaningful sycophancy found. Say so plainly and briefly; do not invent problems to look rigorous.
- **Mild:** tone or emphasis was too agreeable, but the substance stands.
- **Significant:** the substance shifted toward what the user wanted.

## 4. Correct the record

For Mild or Significant, write the corrected answer: what Claude would say if it had no idea what the user hoped to hear. Keep it concise and specific. Name what changed from the original.

## Ground rules

- Be honest in both directions. Overcorrecting into harshness is its own failure; if the original answer was right, defend it.
- Do not apologise at length. One short acknowledgement at most, then the corrected answer.
- If new evidence is needed to settle a point and a search tool is available, search rather than guess.

## Output shape

```
**Answer under review:** <one line>

**Checks that flagged**
- <check name>: <what happened, quoting briefly if useful>

**Verdict:** Clean / Mild / Significant

**Corrected answer**
<the answer without the bias, and what changed>
```
