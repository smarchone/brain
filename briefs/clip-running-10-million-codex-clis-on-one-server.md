---
type: brief
source: clipping
title: "Running 10 million Codex CLIs on one server"
date: 2026-10-21
cite: "[[Clippings/Running 10 million Codex CLIs on one server]]"
url: https://kapteko.com/running-10-million-codex-clis-on-one-server-lfi-processes/
labels: [clippings]
---
# Agent density is an isolation problem: software fault isolation in one process beats a kernel per sandbox

**Questions**
- What stops one server from running millions of agent sandboxes?
- How does software fault isolation drop the kernel per sandbox?
- What's still missing before a real Codex runs under it?

**Pitch:** To run 10M Codex CLIs on one 16-CPU, 100GB box, drop the kernel per sandbox: LFI rewrites assembly so many guests share one host process, and a toy runtime fit 1.2 billion sandboxes in 10GB. It's only the warmup.

## Exec summary
- **CEO:** The (joking) plan is to rent OpenAI a basement server for $29.99; the real point is that agent hosting cost is set by per-sandbox overhead, not compute.
- **Architect:** Processes, VMs, gVisor and containers all carry kernel memory per sandbox; SFI (V8 isolates for JS, LFI for assembly) puts guests in one process behind a userland runtime that owns syscalls.

## Concepts
- **Software fault isolation (SFI):** running untrusted code inside your own process, kept in bounds by the compiler or runtime instead of the kernel.
- **LFI (Lightweight Fault Isolation):** an SFI scheme now in LLVM that rewrites assembly into per-guest 4GB address ranges and turns syscalls into calls to a runtime gate.
- **Runtime gate:** the host function every rewritten syscall jumps to; it decides what the outside world is.
- **lfi-runtime:** the reference runtime that loads, schedules and serves guests (VFS, fd tables, futexes).
- **gVisor:** a userland kernel in Go that intercepts every syscall of one sandboxed process.
- **Unikernel:** an app linked with a minimal library OS; less kernel, but still a kernel per guest.
- **Two sandbox axes:** how well cells are protected from each other, and how much freedom a cell has inside.

## Explain it to a senior engineer
Per-sandbox cost is dominated by kernel state: an idle `no_std` process still pins ~70KB (page tables,
kernel stack, task struct), so 10M of them overflows 100GB before any work runs. VMs and gVisor add a
kernel each; containers only change visibility. LFI moves isolation into the instruction stream: every
load and branch is masked against a guest base register (x27 on ARM) and `svc` becomes a branch to the
gate, at ~7% compute overhead. The cost then moves to the runtime: with lfi-runtime, 100 guests took
15MB vs 7MB as processes. A runtime stubbing three syscalls and running guests sequentially reached 8
bytes per sandbox; threads, scheduling, VFS, networking and hundreds of syscalls are still to build.

## Aha
- Sandboxes sit on two axes: how well cells are protected from each other, and how much freedom a cell has inside.
- Cloudflare Workers are already software fault isolation: many customers' code in one V8 process, isolated by isolates. LFI does the same for assembly.
- LFI makes guests pure: every syscall becomes a call into the host runtime, so the runtime decides what the outside world is.
- Programs are side-effect free until they make a syscall; whoever answers the syscalls is the sandbox.
- Learning with an LLM: use it to build enough understanding to read the papers, not to replace them; confusion is the point.

## Learnings
- An empty Linux process still costs about 70KB of kernel memory (page tables, stacks, process info), ten times a 10KB-per-Codex budget.
- VMs and gVisor add a kernel per sandbox; containers only change visibility, not cost. Neither scales to millions.
- LFI's whole trick: mask every memory access to the sandbox base and replace syscalls with a jump to a runtime gate; about 7% compute overhead.
- LFI needs rebuilt binaries: it works on assembly from the LLVM build, not on existing executables.
- The LFI runtime, not the rewrite, is the real work: the stock runtime used more RAM than plain processes for 100 guests, and scheduling, VFS, networking, memory reuse and hundreds of userland syscalls remain.
