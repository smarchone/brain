---
type: brief
source: clipping
title: "puppeteer vs playwright vs selenium"
date: 2026-12-17
cite: "[[Clippings/AI Chats/modern browser infra]]"
url: https://www.google.com/search?q=puppeteer+vs+playwright+vs+selenium
labels: [clippings]
---
# Playwright drives the browser; the infrastructure is whatever hosts, isolates and restores it

**Questions**
- Puppeteer, Playwright or Selenium?
- Are these the modern headless browser infrastructure?
- Are agents and automations the main users?
- Can a browser session be snapshotted and restored many times?

**Pitch:** Libraries send clicks; infrastructure runs, isolates and scales the browsers. For agents the valuable feature is a snapshot you can restart from as often as you like.

## Exec summary
- **PM:** Agents need long sessions, saved logins and a way for a person to step in. Fixed automations need many short, clean ones.
- **Architect:** Three layers: control library, browser engine, orchestration. Snapshots come in two kinds: the whole machine's memory, or only the login profile.

## Concepts
- **Control library:** Playwright, Puppeteer or Selenium.
- **Memory snapshot:** open tabs, page state and running scripts, frozen and cloned.
- **Profile snapshot:** cookies and storage only; starts on a blank tab, already signed in.

## Aha
- A memory snapshot turns one agent run into a branching search: try ten next actions from the same step.

## Learnings
- Playwright is the default pick for new work.
- Use a read-only profile when many workers share one login, so none overwrites it.
- A restored session can still fail, because the server may have expired it.
- Give each browser its own container, since browsers leak memory and crash.
