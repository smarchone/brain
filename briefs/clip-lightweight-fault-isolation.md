---
type: brief
source: clipping
title: "lightweight fault isolation"
date: 2026-12-07
cite: "[[Clippings/lightweight fault isolation]]"
url: https://www.google.com/search?q=lightweight+fault+isolation&udm=50
labels: [clippings]
---
# LFI makes tenants cheaper, but JavaScript's reach is worth more than the savings

**Questions**
- What is lightweight fault isolation?
- Do V8 isolates use it?
- Why doesn't Cloudflare serve Workers with LFI?
- Would a Rust-only serverless runtime save money?

**Pitch:** LFI sandboxes native code inside one process for ~7–8% overhead. A public serverless platform still does better on V8, because filling servers with customers matters more than the last 10% of CPU.

## Exec summary
- **CEO:** Utilization is the real cost driver. A cheaper runtime that shrinks the developer market leaves servers empty.
- **PM:** LFI fits an internal platform or a plugin engine where you control the code.
- **Architect:** LFI needs machine code fixed ahead of time so a verifier can audit it; V8 writes machine code while running, so the two don't mix.

## Concepts
- **LFI:** compiler-rewritten native code confined to a memory region, checked by a small verifier before it runs.
- **V8 isolate:** a JavaScript or Wasm sandbox inside a shared engine.
- **JIT vs AOT:** generating machine code while running vs before running.
- **Fuel metering:** Wasm's built-in way to stop a runaway loop.

## Explain it to a senior engineer
LFI masks every load, store and jump into a 4 GiB region and verifies the binary statically. That rules
out a JIT, so JavaScript would fall back to a slow interpreter. V8 pays for its engine once per process
and hosts thousands of isolates; LFI tenants with a language runtime each carry their own copy. Rust on
LFI avoids that and runs at ~92–98.5% of native, but needs a binary per CPU type, OS-level interrupts for
infinite loops, and Spectre mitigations.

## Aha
- The cheapest runtime isn't the cheapest business: narrowing the language raises the cost of idle servers.
- LFI doesn't care about types. It needs code that is fixed before it runs.

## Learnings
- Interpreters can run inside LFI (QuickJS, Lua, CPython) as long as there's no JIT.
- LFI could still help inside a V8 platform, isolating C++ parsers and codecs.
- Rust-first edge platforms (Fastly, Fermyon) chose Wasm for portability and metering.
- Sandboxing only writes drops LFI's overhead to about 1.5% on Arm64.
