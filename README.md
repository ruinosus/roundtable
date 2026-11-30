# roundtable

One skill, `roundtable-member`: the protocol for whoever answers in a roundtable between AIs (Claude.ai, ChatGPT, Codex). The moderator asks, the owner decides at the end, the members propose.

What the skill teaches: answer in fixed blocks (proposal, I disagree with, detail, vote, first three actions), label everything generated as `ANEXO-N`, close with a small manifest that lists the attachments so nothing is lost, use only the question's context pack (never personal memory), and never invent facts. Answers are written in Brazilian Portuguese.

## Install

Claude Code: `/plugin marketplace add ruinosus/roundtable` and `/plugin install roundtable --marketplace ruinosus/roundtable`.

Claude.ai: Customize, Plugins, Add marketplace, `ruinosus/roundtable`, with "Sync automatically".

Codex: `codex plugin marketplace add ruinosus/roundtable` and `codex plugin add roundtable@roundtable`.

MIT license.
