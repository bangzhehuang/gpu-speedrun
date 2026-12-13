# GPU Speedrun

English · [简体中文](README.zh-CN.md)

**Keep the GPU busy while the agent thinks.**

When a kernel is cheap to benchmark, the slowest part of tuning it is often the wait between experiments. The agent reads a timing, picks a tile size, edits the kernel and launches it again. Every candidate pays for another round of reasoning.

GPU Speedrun is a skill that teaches a coding agent to **write the experiment loop instead of being the experiment loop**.

## One idea, many experiments

Suppose a projection spends too much time copying its inputs. The interesting question is whether the next kernel can read the original layout directly. Choosing the best tile size for that layout is a job for the machine.

1. **The agent defines a family of implementations.** It describes what can vary, writes a reference check and builds a small generator for this workload.
2. **The runner explores the family.** It generates legal variants, checks outputs and gradients, times survivors and mutates promising candidates. Meanwhile the agent can work on the next hypothesis.
3. **The full workload decides.** Combine promising changes, measure them together and profile again. A faster projection might just move the copy into its consumer.

The same idea scales from a single reduction tree to an entire training step: search locally where variants are cheap, jointly where decisions interact, and return to the agent when the next gain needs a new idea.

## Case study: nanoGPT

In [modded-nanogpt PR #422](https://github.com/KellerJordan/modded-nanogpt/pull/422), the same 1,049 training steps took **1.581 seconds less** on the same 8× H100 node. The changes included specialized short-window attention, fused MoE routing and gradients, FP8 weight refresh, and overlapping n-gram updates with optimizer work.

| Original submission | Final benchmark time ↓ | Validation CE ↓ | Peak allocated memory ↓ |
| --- | ---: | ---: | ---: |
| [#416](https://github.com/KellerJordan/modded-nanogpt/pull/416) | 29.397 s | 3.2760 | 34,310 MiB |
| [#422](https://github.com/KellerJordan/modded-nanogpt/pull/422) | **27.816 s** | 3.2773 | 35,692 MiB |

In the [original comparison](https://github.com/bangzhehuang/modded-nanogpt/tree/3fd4aaccb08bc6885a818c0e3f23faf2df82f634/records/track_1_short/2026-12-13_H100Kernels) (one run per version), #422 took **5.38% less time** and used 1,382 MiB more peak memory. Both runs finished below the 3.28 CE target.

## Try it

For a local Codex installation, clone the skill into a **new** directory:

```sh
git clone https://github.com/bangzhehuang/gpu-speedrun.git "${CODEX_HOME:-$HOME/.codex}/skills/gpu-speedrun"
```

Start a new session in your project. Give the agent a workload and a budget:

```text
Use $gpu-speedrun to speed up this training run. You have GPU 0 for 30 minutes.
Keep the training recipe fixed. Profile the baseline, then build a runner
that can test batches of changes on its own. While it runs, prepare the next
direction. Save time to compare the best combination against the original.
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
