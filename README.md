# GPU Speedrun

English · [简体中文](README.zh-CN.md)

**A coding-agent skill for making GPU workloads faster without quietly changing the task.**

Give the agent a training command, a quality target and a compute budget. It identifies where time is going, builds a small benchmark for each promising change, then checks whether the improvements survive a full run.

The division of work matters: **the agent proposes new approaches; code handles the thousands of small decisions** about which variants to build, reject, time and combine. This repository contains the instructions and playbook. The agent builds on your project's code and tests; there is no bundled training framework.

## Case study: nanoGPT

In [modded-nanogpt PR #422](https://github.com/KellerJordan/modded-nanogpt/pull/422), the same 1,049 training steps took **1.581 seconds less** on the same 8× H100 node. The changes included specialized short-window attention, fused MoE routing and gradients, FP8 weight refresh, and overlapping n-gram updates with optimizer work.

| Original submission | Final benchmark time ↓ | Validation CE ↓ | Peak allocated memory ↓ |
| --- | ---: | ---: | ---: |
| [#416](https://github.com/KellerJordan/modded-nanogpt/pull/416) | 29.397 s | 3.2760 | 34,310 MiB |
| [#422](https://github.com/KellerJordan/modded-nanogpt/pull/422) | **27.816 s** | 3.2773 | 35,692 MiB |

**What the numbers support:** 5.38% less elapsed time in this comparison, at the cost of 1,382 MiB more peak allocation. Both runs came in below the 3.28 CE target. Floating-point reductions were not bitwise identical.

**What they don't support:** the [original logs](https://github.com/bangzhehuang/modded-nanogpt/tree/3fd4aaccb08bc6885a818c0e3f23faf2df82f634/records/track_1_short/2026-12-13_H100Kernels) contain one unseeded run per version. They don't establish average performance, equal quality, or the contribution of each individual kernel.

## Try it

For a local Codex installation, clone the skill into a **new** directory:

```sh
git clone https://github.com/bangzhehuang/gpu-speedrun.git "${CODEX_HOME:-$HOME/.codex}/skills/gpu-speedrun"
```

Start a new session in your project. For a first pass, ask for a plan before allocating GPUs:

```text
Use $gpu-speedrun to inspect my training entry point and benchmark.
Keep the model, data order, optimizer, steps and validation fixed.
Identify the biggest likely bottlenecks and propose one cheap test for each.
Do not launch jobs yet.
```

For a bounded experiment, replace the example limits with your own:

```text
Use $gpu-speedrun on GPU 0 for at most 30 minutes, including compilation.
Check outputs and gradients against the reference before timing variants.
Reserve time for a full comparison. If it won't fit, label results as probes.
Keep all results local and stop when the budget expires.
```

## How it works

| Phase | Decision |
| --- | --- |
| 0. Define the benchmark | Which clock, quality gate and outputs must stay fixed? |
| 1. Profile | Which work actually delays completion? |
| 2. Automate | Can the next batch run without the agent choosing every tile? |
| 3. Explore | Could a different layout, backward pass or execution order remove work? |
| 4. Screen | Which variants pass correctness checks and beat measurement noise? |
| 5. Combine | Do the gains survive when kernels share memory, streams and bandwidth? |
| 6. Confirm | Does a fresh full run still win under the original protocol? |

**When a kernel gets faster but training doesn't**, check whether its time was hidden behind communication or whether a new layout added a copy. Re-profile the combined region before tuning more tile sizes.

[Single-operator guide](SKILL.md) · [Full training playbook](references/infra-search.md)
