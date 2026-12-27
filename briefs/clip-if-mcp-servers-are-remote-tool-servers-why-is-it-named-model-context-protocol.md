---
type: brief
source: clipping
title: "if mcp servers are remote tool servers, why is it named model context protocol ?"
date: 2026-12-15
cite: "[[Clippings/if mcp servers are remote tool servers, why is it named model context protocol ?]]"
covers: ["[[Clippings/AI Chats/Model Context Protocol Explanation]]"]
url: https://www.google.com/search?q=if+mcp+servers+are+remote+tool+servers%2C+why+is+it+named+model+context+protocol+%3F&oq=if+mcp+servers+are+remote+tool+servers%2C+why+is+it+named+model+context+protocol+%3F
labels: [clippings]
---
# If you own the agent's sandbox, skip MCP and give it a CLI

**Questions**
- Why is it called Model Context Protocol if servers expose tools?
- Are resources just files?
- Is MCP 2.0 better, or a CLI?
- Does plugging in random servers justify the token cost?

**Pitch:** MCP earns its cost when a boundary is crossed: other people's accounts, no shell, or customers' own systems. Inside a sandbox you control, a CLI plus a short skill file is cheaper.

## Exec summary
- **PM:** Non-technical users connecting Slack or a CRM need sign-in and approval prompts, which MCP has and a shell doesn't.
- **Architect:** A CLI costs nothing until it's called and can filter output before the model sees it. MCP loads tool schemas up front, but keeps user secrets out of the sandbox.

## Concepts
- **Resource:** read-only data addressed by a URI; anything readable, not only files.
- **Tool vs resource:** the model decides to run a tool; the app or user usually attaches a resource.
- **Elicitation:** a tool pausing to ask the user before a risky action.
- **MCP 2.0:** the July 2026 spec: no mandatory session, cacheable, with background tasks.

## Aha
- The name is about context because tools are only one of three things a server gives; the others are data to read and prompts to follow.
- MCP isn't a better tool interface; it's a boundary crossing for auth, tenants and shell-less apps.

## Learnings
- Large MCP servers can load 10k–50k tokens of schemas before any work starts.
- A CLI lets the agent pipe and filter big outputs before they reach the context.
- MCP keeps per-user sign-in on the server, so the sandbox never holds raw secrets.
- Many agents use both: a shell for local work, a few MCP servers for outside services.
- MCP 2.0's stateless core lets servers run behind ordinary load balancers.
