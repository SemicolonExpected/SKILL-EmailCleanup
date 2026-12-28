# EmailCleanup

Agents clean inboxes by reading every email. On a 50k-message inbox that is hours of quota spent on the same forty senders. EmailCleanup counts by sender instead, then trashes, labels or archives in bulk under hard guardrails.

The guardrails hold on every bulk action: never starred mail, never labeled mail, never whitelisted senders, never receipts, order or account mail, never gift-card mail, trash only.

## The skill

One skill, instructions only. Every script the method needs is described closely enough to rebuild, or to carry out by hand with Gmail search, label and trash calls. Any Gmail access that can search, read headers, label and trash will do: the API, a connector, an MCP server. `parallelism.md` covers agents that can run workers at the same time.

Keep your whitelist file outside the plugin folder. An update replaces the folder.

The build with Python scripts for the Gmail API lives in the LLMegeton repo: [docs/skills/custom-skills/EmailCleanup](https://github.com/SemicolonExpected/llmegeton/tree/main/docs/skills/custom-skills/EmailCleanup).

## Gmail, specifically

The method is tuned to Gmail: its search operators, its bulk label call and its quota of 6,000 units per minute per user. With another provider or connector, read "Why it's shaped this way" in SKILL.md and check it against what yours can do before assuming it saves time.

## License

CC BY-NC-SA 4.0. See LICENSE.md.
