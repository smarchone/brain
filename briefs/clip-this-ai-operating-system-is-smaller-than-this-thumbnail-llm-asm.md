---
type: brief
source: clipping
title: "This AI Operating System Is Smaller Than This Thumbnail (llm.asm)"
date: 2026-12-06
cite: "[[Clippings/This AI Operating System Is Smaller Than This Thumbnail (llm.asm)]]"
url: https://www.youtube.com/watch?v=OPjbqDwxKBU
labels: [clippings]
---
# Strip the OS away and CPU inference is just streaming weights through memory

**Questions**
- How small can an operating system for LLM inference be?
- Why does it run faster than the same engine on Linux?
- What do you give up without an OS?

**Pitch:** llm.asm is a ~50 KB x86-64 assembly OS that boots Qwen3-0.6B on bare metal with no Linux, and runs ~5-10% faster than the same engine on Ubuntu, because huge pages cut address translation.

## Exec summary
- **CEO:** A single-purpose inference OS might be a new way to host LLMs on bare metal; today it has no network stack.
- **Architect:** Multiboot loads the kernel and the 614 MB model as a module; the kernel maps memory with 2 MB huge pages, brings up cores from ACPI, reads weights in place and splits matmul across cores.

## Concepts
- **llm.asm:** Alexey Fatev's repo, in phases: phase 1 a 33 KB static Linux binary running Qwen3-0.6B in pure assembly; phase 2 the same engine booting on its own.
- **Multiboot:** the boot standard GRUB and QEMU load; it can place extra modules (here the model) next to the kernel.
- **Huge pages:** 2 MB page mappings instead of 4 KB, so fewer address translations.
- **ACPI tables:** firmware data structures in memory that list hardware, including every CPU core.

## Explain it to a senior engineer
Inference on CPU is a memory-bandwidth problem: every token streams the full weight set. llm.asm removes
everything between the matmul and RAM. The bootloader places the weights; the kernel never copies them,
maps them with 2 MB pages so TLB misses drop, wakes every core itself and partitions the matmul. Only
serial, screen, keyboard and timer drivers exist. The gain is modest (~5-10%) and it costs you an OS:
no network, no filesystem, console only, until later phases add a driver and an OpenAI-compatible API.

## Aha
- Once you strip away the operating system, CPU inference mostly comes down to moving weights through memory as fast as possible: little needs to sit between a model and the hardware.
- A single-purpose OS beats Linux here because huge pages cut address translation while streaming a 614 MB model.

## Learnings
- llm.asm boots via multiboot; the bootloader loads the model as a module and the kernel reads weights in place, never copying.
- llm.asm brings up every CPU core itself from ACPI tables and splits matmul across them.
- llm.asm boots in under 100 ms (235 ms in nested QEMU); ~135 tok/s on 16-core EPYC.
- On a 2-core dedicated server, llm.asm ran ~42 tok/s vs ~40 on Ubuntu, even nested inside two VMs.
- llm.asm phase 1 (a 33 KB Linux binary) reportedly decodes faster than llama.cpp on the same CPU.
- Phase 2 has no network stack; later phases add a driver and an OpenAI-compatible API.
