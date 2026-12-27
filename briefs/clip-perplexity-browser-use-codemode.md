---
type: brief
source: clipping
title: "Perplexity - browser use + code mode"
date: 2026-12-16
cite: "[[Clippings/AI Chats/perplexity - browser use + codemode]]"
covers: ["[[Clippings/AI Chats/Perplexity’s Browser Tool + Code Mode]]", "[[Clippings/AI Chats/recently i saw web scraping by mapping the page as a yaml of components and ontology in yaml and do code mode like batched operations. what is it ?]]"]
url: https://www.google.com/search?q=recently+i+saw+web+scraping+by+mapping+the+page+as+a+yaml+of+components+and+ontology+in+yaml+and+do+code+mode+like+batched+operations.+what+is+it+%3F
labels: [clippings]
---
# Browser agents got cheap by reading a page outline and acting in one script

**Questions**
- What is the pattern that maps a page to YAML and runs batched operations?
- How does Perplexity's browser tool with Code Mode work?
- How did Perplexity's browser infrastructure evolve?

**Pitch:** Turn the page into a short tree of labelled elements, then let the model write one script that clicks, loops and extracts. Only the final data returns to the model.

## Exec summary
- **PM:** One script can open a site, filter and page through 20 pages in about 30–40 seconds, by the source's account, instead of one model call per click.
- **Architect:** Perception is the accessibility tree with element IDs; action is generated code inside a sandbox that holds the browser. Later reads return only what changed.

## Concepts
- **Accessibility tree:** the browser's structured outline of a page (headings, buttons, links), without styling.
- **Element reference:** a short ID such as `e12` the model can click, instead of a brittle selector.
- **Code Mode:** the model writes a program that makes many tool calls in one turn.
- **Extraction schema:** a small spec of which fields to pull, reused across sites.

## Explain it to a senior engineer
A page of ~5,000 tokens becomes ~200–400 as a tree. The model emits one script against element IDs; the
sandbox runs the loop, filters, and returns a payload. That removes a model round trip per click. The
limit is any step that needs a look before deciding, and pages drawn on a canvas, which have no tree.

## Aha
- Two separate savings stack: a smaller view of the page, and fewer trips to the model.
- Perplexity moved browsing from its servers, to your machine, to a throwaway cloud browser. Each move fixed the last one's limit.

## Learnings
- Read the page as a tree by default; take screenshots only when needed.
- Batch steps that don't need a visual check, such as filling a form and submitting it.
- Running an agent in a logged-in local browser exposes real sessions to prompt injection, which pushed execution into isolated containers.
- Playwright CLI, Vercel's agent-browser and Firecrawl use the same pattern.
