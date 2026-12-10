# Counterweight

Enhance your thinking and use AI as a tool. AI pushes back.

![Counterweight icon](.claude-plugin/icon.png)

AI is built to be helpful, and helpful can slide into agreeable. Counterweight keeps your own thinking switched on. It gives Claude two modes you can call any time: one that argues the strongest honest case against your position, and one that checks Claude's answer from both sides and shows you where to take a second look.

Counterweight is part of Third Thought, a family of tools for using AI with judgment rather than on autopilot.

## Disagree With Me

Ask Claude to "disagree with me", "push back on this", "argue the other side" or "play devil's advocate" about any position, plan, draft or decision. Claude will:

1. Restate your position in one sentence
2. Argue the strongest good-faith case against it, strongest point first, with specifics
3. Step out of role to score the stress test: where your position holds, where it is vulnerable, and what fact or test would settle it

It argues against ideas, never against you, and it will not invent evidence or manufacture doubt the facts do not support. If your position is strong, it says so.

## Check

After any answer, type `/counterweight:check` (or ask for a "Counterweight check"). Claude:

1. Puts the arguments **for** and **against** its answer in two columns, side by side, strongest points first
2. Scans the answer for sycophancy: the mirror test (would it say the same if you had argued the opposite?), unearned praise, caving under pushback, missing criticism, soft hedging, borrowed framing and overconfidence
3. Gives a verdict of Clean, Mild or Significant
4. Ends with **Take a second look**: the one to three places where you should slow down and think for yourself, and the question that would settle each one

If the original answer was fair, it says so rather than inventing problems.

## What this plugin runs and sends

Counterweight contains instructions for Claude only. It runs no code, connects to no outside services, and sends or stores no data. When a point depends on current facts, Claude may use the web search tool you already have enabled.

## Contents

| Component | Purpose |
|-----------|---------|
| `disagree-with-me` skill | Argues the opposite view and scores the stress test |
| `check` skill | Lays out for and against side by side, scans for agreement bias, and flags where to take a second look |

## License

MIT. See [LICENSE](LICENSE).
