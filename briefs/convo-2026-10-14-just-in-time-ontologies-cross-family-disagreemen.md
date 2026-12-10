---
type: brief
source: convo
title: "Just-in-time ontologies: cross-family disagreement turns agent misreadings into definitions"
date: 2026-10-14
cite: "[[golden-convo/2026-10/2026-10-14-just-in-time-ontologies-cross-family-disagreemen]]"
labels: [agents, few-shot, simulation, knowledge-mgmt]
---
# Disagreement between model families shows where a meaning was never defined

**Questions**
- What does it mean to build a schema at the moment a decision is made?
- How does a schema relate to an ontology?
- Is the schema inferred just in time from the facts, the sources and the decision?
- Does cross-model disagreement fish out an agent's wrong interpretations, and do the iterations eventually set a good ontology for our decisions?
- What does it look like in a simulation?

**Pitch:** Data agents misread meaning because of their priors; disagreement between model families points at each undefined meaning, each fix becomes a written definition, and the definitions add up to an ontology for one kind of decision, not a universal one.

**Context:** After watching Hrishi Olickel's AI Engineer talk on just-in-time ontologies, you wanted to understand what building a schema at decision time means, how schema relates to ontology and how it improves data agents. You got the transcript, asked for examples, stated your own summary ("schema is infered just in time from the facts, sources and decision"; cross-model signal "to fish out wrong interpretations"), had it corrected, then asked for a simulation. It landed on: "Disagreement between model families shows you where a meaning was never defined; each fix becomes a written definition, and those definitions add up to an ontology for one kind of decision, not a universal one."

## Exec summary
- **CEO:** Intelligence is cheap enough to build the schema when the decision is made; the budget goes to verification, not first answers ($545 checking vs $128 answers on the Ohio job).
- **PM:** A team running an invoice-to-ledger agent finds a $2.1M overstatement only when a second model family disagrees on credit notes; one written sentence fixes it.
- **Architect:** Decision-time schema derived from what the decision needs and what the sources hold, cached with its receipts, checked by a hand-checked slice, cross-family disagreement and a shared-errors list.

## Concepts
- **Just-in-time ontology:** merging a fact's recording context with the decision's context when the decision space is known, not ahead of time.
- **Schema vs ontology:** schema is data's shape (fields, types, keys); ontology is its meaning (concepts, identity, membership rules).
- **Fourth schema:** the model's prior, which mixes into every inference alongside source, storage and decision schemas.
- **Failure surface:** a hand-checked slice set before the first run, the baseline every check is measured against.
- **Shared-errors list:** mistakes every model family makes (a sign convention, "net 30" read as a discount), which disagreement can't catch.
- **Pareto surfing:** once results are verified, swapping in cheaper models against them to cut cost.
- **Designer / worker / optimizer:** the three roles the talk says to keep separate.

## Explain it to a senior engineer
Treat each decision class as its own view over messy sources: a model derives the needed fields from the
question and the available sources, and the result is cached with receipts and reused. Unlike schema-on-read,
a model interprets the sources, so its prior leaks in; validation is a second model from a different lab
run on the same inputs, and only disagreements go to review. Failure mode: correlated priors across families
(4 families shared a wrong sign convention), so a hand-checked slice and a shared-errors list stay mandatory.
Reconciling totals and schema validation pass even when meaning is broken.

## Aha
- Data agents run repeatedly and infer wrongly; cross-model disagreement "fish[es] out wrong interpretations", and iterations "eventually set a good ontology for our decisions". Refined in the convo: what gets fixed is the definitions, not the models.
- A model's prior is a fourth schema you didn't write; a model checking its own work agrees with its own mistake, so the checker must believe different things (another lab's model).
- Schemas belong to decisions, not data: no "customer" exists apart from the question being asked (payer for refunds, legal entity for credit).
- Cross-family disagreement points at an ambiguity in the ontology; making that ambiguity explicit is how the ontology gets built.
- Just-in-time ontologies end with one ontology per decision class, not one universal one; reuse for the same decision is near free.

## Learnings
- Data agents need three error signals: a hand-checked failure surface set before the first run, cross-family disagreement, and a shared-errors list.
- Cross-family checks agreed on 194 of 200 with every error in the 6 disagreements; but 4 families shared one wrong sign convention, so keep a list of errors all models share.
- Reconciling totals don't prove correctness: a dropped minus sign turned $784k net into $5.3M debt, validated by several models.
- Just-in-time data work spends most of the budget on verification: Ohio entity resolution cost $795, of which checking was $545 and first answers $128.
- The second opinion must come from a different model family; distilled model pairs disagree too rarely to be useful.
- Schema is data's shape, ontology its meaning; migrations "succeed" and still give wrong answers when meaning differs.
- A just-in-time schema isn't recomputed every time: it is cached with its receipts and reused; the Ohio household definition still took 12+ rounds.
- Once a data agent is correct, iterate on cost: swap cheaper models against verified results ("Pareto surfing"), which took $10k projected to $795.
