---
type: topic
updated: 2026-12-28
---
# AI Compute

**Where do all the AI chips go, and who controls them?** Headlines count chips and gigawatts; the useful questions are what's running, for what, and who owns it.

## Most AI compute isn't the final training run

**The famous big run is a small slice.** Experiments and serving users take most of the chips, so judge a lab's fleet by those.

- **Lab fleets:** final runs take only ~5–10% of a lab's compute, and experiments over half. Sarvam trained a 105B model on 4,096 GPUs because only ~9–10B of its parameters are active at a time. ([[convo-2026-12-20-ai-chip-supply-chain-wafers-to-h100e|AI chip supply chain]])
- **Published splits:** final runs were 9.6% of R&D compute spending at OpenAI and 22.6% at MiniMax. Inference was ~70% at Meta in 2021 but about a quarter of OpenAI's 2024 spend, so ask whose compute and what date. ([[clip-training-vs-inference-how-ai-compute-is-actually-split|training vs inference]])

## Announced compute isn't running compute

**Big numbers mix chips, promises and different units.** Ask whether a figure is running, contracted or announced, and whether it counts chips or computing power.

- **GPU pledges:** South Korea announced 260,000 GPUs and about 53,000 are estimated to have arrived. Thinking Machines announced 1 GW, while its confirmed cash rents about 23 MW. ([[convo-2026-12-20-nvidia-gpu-stockpile-who-owns-who-rents|GPU stockpile]])
- **H100 equivalents:** China holds ~18% of the chips but 9–10% of the compute. One Indian fleet is worth 74,200 H100s for training or 192,400 for low-precision serving. ([[convo-2026-12-20-ai-chip-supply-chain-wafers-to-h100e|AI chip supply chain]])

## Power and sites are scarcer than chips

**A GPU is useless without a powered building and credit behind it.** Control sits at the few points everything must pass through: chipmaking machines, packaging, power and funding.

- **Nvidia:** it backs buildings with up to $118B in guarantees, and a ready site can beat your place in the queue. Firms hoard power, sites and future orders, not idle chips. ([[convo-2026-12-20-nvidia-gpu-stockpile-who-owns-who-rents|GPU stockpile]])
- **The chain above Nvidia:** ASML alone makes the EUV machines that leading-edge chips need, and multi-gigawatt sites take 2–4 years to build. China gets by with older tools at 20–40% yields. ([[convo-2026-12-20-ai-chip-supply-chain-wafers-to-h100e|AI chip supply chain]])
- **Shakti Cloud:** Yotta already had powered data centers and its own cloud when Nvidia looked for Indian partners. The buildings came first; the 16,000 GPUs followed. ([[clip-sunil-gupta-shakti-cloud-the-backbone-of-india-s-ai-powered-gcc-ecosystem|Shakti Cloud]])
