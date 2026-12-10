# Pushback

Enhance your thinking and use AI as a tool. AI pushes back.

![Pushback icon](.claude-plugin/icon.png)

AI is built to be helpful, and helpful can slide into agreeable. Pushback keeps your own thinking switched on. It gives Claude two modes you can call any time: one that argues the strongest honest case against your position, and one that checks whether Claude has just been telling you what you want to hear.

Pushback is part of Third Thought, a family of tools for using AI with judgment rather than on autopilot.

## Disagree With Me

Ask Claude to "disagree with me", "push back on this", "argue the other side" or "play devil's advocate" about any position, plan, draft or decision. Claude will:

1. Restate your position in one sentence
2. Argue the strongest good-faith case against it, strongest point first, with specifics
3. Step out of role to score the stress test: where your position holds, where it is vulnerable, and what fact or test would settle it

It argues against ideas, never against you, and it will not invent evidence or manufacture doubt the facts do not support. If your position is strong, it says so.

## Sycophancy Check

After any answer, ask for a "sycophancy check", or ask "were you just agreeing with me?" Claude audits its last answer for:

- The mirror test: would it have reached the same conclusion if you had argued the opposite?
- Praise the content did not earn
- Backing down under pushback without a new argument
- Criticism it knew about but left out or buried
- Caveats so soft that a "no" read as a "yes"

It gives a verdict of Clean, Mild or Significant and, if needed, rewrites the answer as it would have written it without knowing what you hoped to hear. If the original answer was fair, it defends it rather than inventing problems.

## What this plugin runs and sends

Pushback contains instructions for Claude only. It runs no code, connects to no outside services, and sends or stores no data. When a point depends on current facts, Claude may use the web search tool you already have enabled.

## Contents

| Component | Purpose |
|-----------|---------|
| `disagree-with-me` skill | Argues the opposite view and scores the stress test |
| `sycophancy-check` skill | Audits Claude's last answer for agreement bias and corrects it |

## License

MIT. See [LICENSE](LICENSE).
