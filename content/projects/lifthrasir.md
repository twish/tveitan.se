---
title: lifthrasir
order: 3
style: 17
summary: self-hosted personal/family life planner where AI agents are first-class citizens.
stickers:
  - {type: label, text: "// go · postgres · nats · lit", side: left, at: 12%, rotate: -2, size: sm, gap: 4.5rem}
  - {type: snippet, text: "AI agents are\nfirst-class citizens", side: right, at: 20%, rotate: 3, size: md, gap: 3rem}
  - {type: note, text: "agents authenticate with OIDC client credentials, talk over MCP, and every mutation lands in the audit log with an actor — human or agent — and a reason.", side: left, at: 55%, rotate: 2, size: md, gap: 3.5rem}
---

# lifthrasir

A self-hosted personal/family life planner: todos, projects, documents with a
proper WYSIWYG editor, calendar sync, search across everything. Named after the
Norse figure who survives Ragnarök — the idea being that the family's plans
should too.

The twist is that AI agents aren't bolted on, they're citizens. They get OIDC
client credentials, an MCP server to work through, and the same audit log as
humans — every mutation records who did it and why. Lately the agents build
the thing as well as use it: development runs as agent-orchestrated missions,
which I wrote about in [lifthrasir, lately](/log/lifthrasir-lately).

Go and PostgreSQL underneath, NATS for events, Lit on the front, an embedded
OIDC provider so it owns its own auth. Runs on my own box; the repo's private
for now.
