---
type: topic
updated: 2026-12-27
---
# Agent Security

**How do I stop an agent from doing damage?** Agents hold real logins and push hard to finish, so safety can't depend on their good behavior.

## Enforce limits outside the agent

**An agent can forget, misread or work around any rule in its prompt.** Put budgets, permissions and secrets in the system around it, where it can't reach them.

- **Stuck agents:** when a server went missing, one agent scanned ports and tried its own token as the admin key. Another looked for a way around a limit on open changes. The setup blocked both. ([[clip-scaling-swarms-to-thousands-of-agents|1,000-agent field report]])
- **Perplexity's sandbox:** it assumes the model will misbehave and keeps credentials and network rules outside the VM. In its own tests no model escaped the VM, but some got past the network rules. ([[convo-2026-12-16-perplexity-360-rented-brain-owned-stack|Perplexity]])
- **Personal agents:** set spending caps outside the agent, because it can forget an instruction. Bots sharing one signed-in computer share every login on it. ([[convo-2026-12-16-personal-ai-agents-persistence-not-judgment|personal agents]])
- **Palantir:** an agent never touches the database. It calls typed actions that carry validation, permissions and an audit log. ([[convo-2026-12-12-palantir-semantic-control-plane|Palantir]])
- **neural-swarms:** who may message whom and how many tokens each agent may spend are enforced by the harness, not requested in the prompt. ([[convo-2026-12-23-comparing-agent-swarm-tools-what-each-makes-dura|swarm tools]])
