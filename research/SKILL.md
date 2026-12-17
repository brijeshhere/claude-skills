---
name: research
description: Investigate a question in depth against high-trust primary sources and reply with a small summary in chat. Writes a document only when the user asks for one. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated to a background agent.
---

Spin up a **background agent** to do the research, so you keep working while it reads.

Its job:

1. Investigate the question in depth against **primary sources** (official docs, source code, specs, first-party APIs), not a secondary write-up of them. Follow every claim back to the source that owns it.
2. Report the findings back in its final message, with a source for each claim, and what it could not verify. It writes no report file.

When it returns, reply to the user with a **small summary in chat, and nothing else**:

- Lead with the answer. Keep the whole reply readable on one screen.
- Use one small table when comparing things; otherwise a few short bullets.
- Link the key sources inline. Say plainly what is unverified or not found.

The research is deep; only the reply is small. **Never create a document** (Markdown, HTML, PDF or any other file) unless the user explicitly asks for one. If they do, save it in the current working directory as `research-<short-kebab-topic>.md`, unless they name another place or format, and tell them the path.
