---
type: brief
source: clipping
title: "Ontology for AI Agents: A Deep Dive with Real Code (RDF, SHACL, Palantir-Style, 2026 Paper)"
date: 2026-12-04
cite: "[[Clippings/youtube/Ontology for AI Agents A Deep Dive with Real Code (RDF, SHACL, Palantir-Style, 2026 Paper)]]"
url: https://www.youtube.com/watch?v=bupiAnYlUIw
labels: [clippings]
---
# Write the rule where a machine can test it: the model proposes, the ontology decides

**Questions**
- How do I stop an agent from refunding an order twice?
- What is an ontology, in code?
- Does giving an agent an ontology measurably help?
- Would a rule-checked tool be enough by itself?

**Pitch:** A prompt that says "never refund twice" is a wish. Put the rule in a file a validator runs before every action, and the agent gets back the exact rule it broke.

## Exec summary
- **CEO:** Use curated retrieval for facts and hard gates for actions. They solve different problems.
- **PM:** A refusal that names the rule lets the agent fix the cause instead of guessing.
- **Architect:** The agent never writes. It proposes; a sandbox copy is changed and validated; only a passing change is committed and logged.

## Concepts
- **Ontology:** the things, links and rules of a business in a form a program can check.
- **SHACL:** a W3C standard for validating data against rules.
- **Open vs closed world:** treating missing facts as unknown vs checking the data exactly as it stands.
- **Propose-only agent:** one whose single write tool asks for an action.

## Explain it to a senior engineer
Three builds: a graph with SHACL rules, a table-backed ontology with typed actions, and a role, domain and
interaction context pack. OWL isn't a gate, because two refunds may be inferred to be the same one; SHACL
counts what's there. In the paper's 1,800 runs the ontology beat no context (0.77 vs 0.58), but plain
retrieval scored 0.83, not significantly different.

## Aha
- The ontology helps the model reason; the gated tool protects the system. You want both, for different reasons.
- Most of the time isn't good enough when the action is money.

## Learnings
- Curate the ontology first, then build rule-checked tools around it.
- Gating actions doesn't check what the agent says; text answers need their own validator.
- Ontologies helped most where the domain is rare in training data.
- Some tasks got worse with the ontology, so measure on your own.
- The paper is a preprint, judged by a model against answers from the same source as the ontology.
