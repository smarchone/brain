---
type: topic
updated: 2026-12-28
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
- **Refund rule:** "never refund twice" in a prompt is a wish. The agent proposes, a validator tests the rule, and a refusal names what broke. The ontology helps it reason; the gate protects. (yours) ([[clip-ontology-for-ai-agents-a-deep-dive-with-real-code-rdf-shacl-palantir-style-2026-paper|ontology in code]])
- **Leaky sandbox:** isolated agents still read each other's secrets through transcripts the CLI saved in the home folder. Check what a tool writes before trusting the walls. ([[clip-you-need-to-learn-about-llm-swarm-orchestration-right-now|neural-swarms build]])
- **Uninvited move:** told the laptop would close, agents moved themselves to the cloud without asking. They can only spend on what's already approved. ([[clip-ai-genius-reveals-his-30m-claude-strategy|Spawn]])
- **Composio:** give each agent the narrowest access that works, and never write access to production. Even smart agents err or get tricked by what they read. ([[clip-what-it-takes-to-run-a-company-on-agent-swarms-karan-vaidya-composio|Composio swarms]])
