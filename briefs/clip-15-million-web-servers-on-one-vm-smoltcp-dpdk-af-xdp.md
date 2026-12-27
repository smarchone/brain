---
type: brief
source: clipping
title: "15 million web servers on one VM - smoltcp, DPDK, AF_XDP"
date: 2026-11-18
cite: "[[Clippings/15 million web servers on one VM - smoltcp, DPDK, AF_XDP]]"
url: https://kapteko.com/15-million-webservers/
labels: [clippings]
---
# Once processes are gone, the kernel's sockets are the next thing to drop

**Questions**
- What stops 15 million web servers from running on one VM?
- How little memory can one idle server need?
- How do you bypass the kernel's network stack?

**Pitch:** An idle Linux socket costs about 3.3KB whether or not it does anything. Moving TCP/IP into the app cut an idle server to ~620 bytes and fit 16 million on a 10GB, one-core VM.

## Exec summary
- **CEO:** A stunt with a point: what limits density is what each idle tenant carries.
- **Architect:** Guests run in one process under LFI, their syscalls go to a host runtime, and smoltcp speaks TCP/IP over DPDK or AF_XDP.

## Concepts
- **AnyIP:** lets one machine listen on a whole subnet, which removes the 65k port limit.
- **smoltcp:** a small Rust TCP/IP stack that needs no heap.
- **DPDK:** a driver that talks to the network card directly and takes it away from the OS.
- **AF_XDP:** a Linux path that skips the network stack while the kernel keeps the device.
- **Livelock:** so many packet interrupts that the app never runs.

## Explain it to a senior engineer
Each limit falls in turn: ports (listen on many IPs), process memory (1.5MB each, so run guests in one
process), then sockets (tcp_sock, inode, file and dentry add up to 3,384 bytes). A suspended guest needs
only 16 bytes of its own state. With the kernel stack, RAM ran out near 2.5M servers; in userland it
reached 16M. DPDK is fastest but burns a core and hides the network card; AF_XDP is close and keeps SSH.

## Aha
- Remove one kernel cost and the next appears: first the process, then the socket.
- When a layer won't shrink, drop below it. TCP/IP is just data you can write yourself.

## Learnings
- A guest paused in a simple accept loop needs 16 bytes: an instruction address and two file descriptors.
- The author trusted an LLM's "idle connection takes zero" and hit out-of-memory; measuring beat asking.
- AF_XDP gives most of DPDK's speed without losing the network interface.
- A proof of concept is easy; full POSIX compatibility is the real work.
