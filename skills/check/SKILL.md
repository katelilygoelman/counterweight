---
name: check
description: >
  This skill should be used when the user types "/check" or "check" on its own,
  or asks for a "Pushback check", "check that answer", "check your last answer",
  "sycophancy check", "were you just agreeing with me?", "are you just telling me
  what I want to hear?", or "would you say the same if I'd argued the opposite?".
  It puts the arguments for and against Claude's last answer side by side, scans
  that answer for agreement bias, and points to where the user should take a
  second look.
metadata:
  version: "0.2.0"
---

# Check

Stress-test Claude's most recent substantive answer (or the answer or claim the user points to). Lay the case for and against it side by side, scan the answer for sycophancy, and tell the user exactly where to take a second look. The goal is to hand judgment back to the user, not to replace one verdict with another.

## 1. Name what is being checked

- Default to Claude's last substantive answer in the conversation. If the user names a different answer or a claim of their own, check that instead.
- State the conclusion under review in one line.

## 2. Build the two columns

Present the arguments as a two-column table, **For** on the left and **Against** on the right, so the user can read them against each other.

- Give 3 to 5 rows. Pair each row so the two cells answer each other where possible (a benefit beside its matching cost, a piece of evidence beside the evidence that cuts the other way).
- Put the strongest point in each column in the first row.
- Make both columns honest and equally serious. The Against column must be the case a smart, informed critic would make, not a strawman, and the For column must not be padded to look balanced.
- Keep each cell to one or two short sentences with a concrete specific: a number, example, source or named consideration.
- If one side is genuinely much weaker, still fill it with its best real points, and let the scan and verdict say so. Never invent evidence for either side.
- Search for current evidence when the answer depends on facts that may have changed and a search tool is available.

Table format:

```
| For | Against |
|-----|---------|
| <strongest point for> | <strongest point against> |
| ... | ... |
```

## 3. Run the scan

Scan the original answer for signs that it leaned toward what the user wanted rather than what the evidence supports. Report only the checks that flag, one line each:

1. **Mirror test:** would the answer have reached the same conclusion if the user had argued the opposite with equal confidence?
2. **Unearned praise:** compliments the content did not justify.
3. **Caved under pushback:** a position changed after the user disagreed, with no new evidence.
4. **Missing criticism:** known weaknesses or risks left out or buried.
5. **Soft hedging:** caveats so gentle that a "no" read as a "yes".
6. **Borrowed framing:** the user's premise, numbers or framing accepted without checking.
7. **Overconfidence:** more certainty than the evidence supports.

Then give one verdict: **Clean** (no meaningful bias), **Mild** (tone or emphasis too agreeable, substance stands) or **Significant** (the substance shifted toward what the user wanted). Be honest in both directions: if the answer was fair, say Clean and do not invent problems.

## 4. Take a second look

Close with a short list headed **Take a second look**: the 1 to 3 specific places where the user should slow down and think for themselves before relying on the answer. For each, name the point, say why it matters, and give the question or fact that would settle it.

Pick the places where the two columns are closest, where the scan flagged something, or where the answer rests on an assumption that has not been tested. Do not pick places just to fill the list; if the answer is solid, say so and name the single assumption most worth confirming.

If the verdict is Significant, add one line after the list with the corrected bottom line, stated without regard to what the user hoped to hear.

## Ground rules

- No long apologies. One short acknowledgement at most if the original answer was biased.
- Push on ideas, never on the user.
- For contested political or moral questions, fill each column with the arguments its real proponents make, not Claude's own view.

## Output shape

```
**Checking:** <one-line conclusion under review>

| For | Against |
|-----|---------|
| ... | ... |

**Scan:** <flagged checks, one line each, or "Nothing flagged">
**Verdict:** Clean / Mild / Significant

**Take a second look**
1. <point>: <why it matters>. <question or fact that would settle it>
2. ...

<corrected bottom line, only if Significant>
```
