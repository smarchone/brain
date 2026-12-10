---
type: brief
source: clipping
title: "can Chrome DevTools MCP group tabs and get tab summaries"
date: 2025-09-23
cite: "[[Clippings/can Chrome DevTools MCP group tabs and get tab summaries]]"
url: https://www.google.com/search?q=can+Chrome+DevTools+MCP+group+tabs+and+get+tab+summaries
labels: [clippings]
---
# A deterministic script as the data pipe, the LLM for judgment: AppleScript + a skill beats DevTools MCP for tab triage

**Questions**
- Can Chrome DevTools MCP group my tabs and summarize them?
- Is there a cheaper way to read every open tab?
- Is AppleScript NLP or LLM based?

**Pitch:** Chrome DevTools MCP can't group tabs and summarizes them one costly page at a time; the user's own idea, a Claude Code skill that runs one AppleScript call for every tab's title and URL and leaves the triage to Claude, is the cleaner design.

## Exec summary
- **PM:** Someone with tab overload wants a list of what to keep, read later or close; one osascript call plus Claude's judgment gives it without debugging overhead.
- **Architect:** AppleScript over Apple Events reads Chrome's `sdef` dictionary (windows, tabs, title, URL) deterministically; the LLM only reads the list and decides.

## Concepts
- **Chrome DevTools MCP:** an MCP server for page debugging: navigation (`list_pages`, `select_page`), snapshots, scripts, network and performance; no tab-group tools.
- **AppleScript:** macOS's deterministic, English-like scripting language (1993); strict grammar, no AI.
- **Apple Events:** the structured IPC messages `osascript` sends to an app.
- **`sdef`:** an app's published dictionary of scriptable objects and commands.
- **Allow JavaScript from Apple Events:** a Chrome developer setting that lets AppleScript run JS in a tab to pull page text.

## Explain it to a senior engineer
Two pipes to the same browser. DevTools MCP goes through the debugging protocol: list pages, then attach,
snapshot or evaluate per tab, so cost and context grow with tab count and session startup strains on
huge profiles. AppleScript asks Chrome's scripting dictionary for every window and tab in one IPC round
trip and returns TSV; no DOM, no model turns. The LLM sits after the pipe and only classifies. Limits:
the dictionary has no tab groups, page text needs an opt-in setting, and titles with quotes or newlines
or several profiles need care.

## Aha
- The user's idea: a Claude Code skill wrapping AppleScript gets all tab titles and URLs in one shot, skipping DevTools overhead and DOM-snapshot token bloat.
- Tab triage splits cleanly: AppleScript is a deterministic zero-AI data pipe; the LLM reads the list and makes the triage decisions.

## Learnings
- Chrome DevTools MCP has no tab-group tools; summarizing tabs one by one costs model turns and context.
- AppleScript is deterministic and rule-based (1993), not NLP: English-like syntax over Apple Events and the app's `sdef` dictionary.
- Chrome's AppleScript dictionary exposes windows and tabs, not tab groups; page text needs "Allow JavaScript from Apple Events".
- An AppleScript tab-triage skill should ask for confirmation before closing any tab.
