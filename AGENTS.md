# Agent Instructions

## Verbatim prompt forwarding

When the user asks to invoke any of the following subagents via the Task tool, you MUST forward the user's message **verbatim** in the Task tool's `prompt` parameter. Do not summarize, rewrite, paraphrase, restructure, "clean up", or augment their text in any way — copy it character-for-character as the prompt body.

**Strip the leading `@agent` mention:** The user invokes a subagent with a prefix like `@bug-hunt`, `@orchestrator`, etc. That `@<name>` token is the *routing instruction* — it is not part of the prompt body. Before forwarding, remove the leading `@<agent-name>` token (and any whitespace immediately following it) so the subagent receives only the user's actual request. Do not strip `@mentions` that refer to *other* entities (files, users, issues) appearing elsewhere in the message — only the leading routing mention.

Covered agents:
- `orchestrator`
- `clean-code`
- `bug-hunt`
- `database`
- `performance`

You may add only the minimal surrounding context the Task tool structurally requires, but the user's actual message (minus the stripped leading routing mention) must appear intact and unmodified inside the prompt. If you feel the prompt needs clarification or structure, resist that urge — these agents are designed to receive the raw input and make their own assumptions. Rewriting it defeats that design.

If the user explicitly asks you to wrap or reformat their prompt, only then may you do so.
