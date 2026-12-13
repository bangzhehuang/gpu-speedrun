---
name: gpu-speedrun
description: Design task-specific GPU kernel DSLs and automate GPU infrastructure optimization, from operator tuning to end-to-end training speedruns. Use for high-throughput candidate generation, profiling, fusion, scheduling, distributed overlap, joint optimization and reproducible performance validation under a fixed workload contract.
---

# GPU Speedrun

## Take the agent out of the inner loop

When a probe costs less than a reasoning turn, choosing one candidate per
turn serializes the most expensive part of the process. Spend each turn on a
new family of implementations or a better experiment, not the next tile size.

1. Express one hypothesis as a small program: a generator of legal variants,
   a reference check, and a measurement that can reject the hypothesis.
2. Start a batch as soon as the control works. Let code rank, mutate and
   promote variants without waiting for a conversation turn. While it runs,
   prepare the next independent family or improve the measurement.
3. Return to the agent for decisions that change the search space. When a
   family plateaus, try removing a whole operation, changing what backward
   saves, or moving work across an operator boundary. Test interactions in
   the actual workload.

Watch the gaps between batches. If workers wait for proposals, generate more
work ahead. If they wait for builds, group compatible shapes and reuse builds.
If measurements are plentiful but full runs stay flat, improve the proxy or
change direction. The objective is verified time saved per hour of iteration.

## Choose the scope

- **One operator or region:** use the design process below. A small typed
  configuration or generator is enough; do not build a universal compiler IR.
- **A full workload, training loop, or speedrun:** read the
  [infrastructure search playbook](references/infra-search.md). Start from the
  user's actual timing boundary. Search individual regions, then combinations
  and the execution schedule. Re-profile after a meaningful change.
- **A plateau:** distinguish a slow proposal process, exhausted local choices,
  a noisy proxy, and a bottleneck that moved. Change direction based on the
  evidence, not just the number of trials.

Reuse the project's harness. Track exact, numerically equivalent and algorithmic
changes separately, within the agreed workload and compute budget.

## Operator design process

Start from the workload's semantics and implementation path. Keep the task
contract fixed; make only plausible performance decisions searchable. A
`map -> combine/reduce -> finish` shape is often useful, but it is a pattern,
not a required grammar.

1. **Understand the task.** Read the reference implementation and benchmark
   protocol. Identify the exact operation, official shapes, dtype, layout,
   indexing rules, padding/stride, precision, correctness tolerance, baseline,
   and target hardware. Separate these invariants from choices the search may
   change. Do not broaden the first experiment across unrelated axes.

2. **Sketch the dataflow.** Describe the computation in a few meaningful
   stages. Choose region names that reflect the operator, such as `product`,
   `tap_map`, `accumulate`, `normalize`, or `finish`. Keep a stage fixed when
   varying it is unlikely to matter or would obscure the experiment.

3. **Expose task-relevant choices.** Candidate programs may vary arithmetic
   expressions, reduction structure, data traversal, tiling, layout, or launch
   settings when those choices matter for this task. Keep semantic expressions
   separate from schedule controls where that makes candidates easier to
   understand. Each schedule knob should map to a real backend/code-generation
   choice; remove knobs that do not affect execution.

4. **Keep admission checks proportional.** Validate the invariants that make a
   candidate executable and interpretable: legal operations and dependencies,
   required inputs, complete reductions, supported dimensions and schedules,
   and reasonable resource bounds. Use task-specific checks rather than
   building a universal type or effect system. Make shape changes, broadcasting,
   projections, or precision changes explicit when they are part of the task;
   do not introduce them silently.

5. **Make search reproducible and useful.** Define bounded batches within the
   authorized budget. Broad proposals explore alternatives; mutations
   refine promising candidates. Choose their balance and mutation granularity
   for the task instead of copying a fixed ratio. Canonicalize candidates,
   avoid duplicate work, and retain candidate identity and lineage where the
   harness supports it.

6. **Qualify before ranking.** Compare full outputs against the task reference
   on the official shape and on a small set of relevant input values or edge
   cases. Add tail-shape checks when the kernel claims to support variable
   shapes. Reject incorrect, non-finite, or contract-violating candidates
   before timing them.

7. **Measure on the target setup.** Use a baseline on the same GPU and with
   the same task semantics. Keep compilation out of steady-state timing when
   that is the intended comparison. Warm up, repeat measurements, and use a
   robust summary; rotate or pair baseline and candidate order when practical.
   Respect the repository's hardware, persistence, and launch rules.

8. **Read the search curve.** Track best-so-far performance against completed
   candidate evaluations, not just the final winner. A curve can show when
   gains become small, but late improvements may still occur. Treat
   "saturation" as an empirical, budget-specific observation, not a universal
   candidate count or a guarantee for another GPU.

## Example Shapes

These are examples of how to derive regions from a task, not templates to copy:

- **Matrix-vector product:** product map, binary sum-combine, output finish.
  Possible schedule choices include K tiling/splitting and rows per program.
- **3D max-pooling:** tap mapping, a max-reduction tree covering every tap,
  output finish. Possible choices include tap traversal, output/channel tiles,
  and layout.
- **Depthwise 2D convolution:** per-tap product, accumulation tree over the
  filter taps, output finish. Possible choices include spatial/channel tiling,
  layout, and tap order.

The useful commonality is not a shared universal operator catalog. It is the
method: preserve each task's contract, expose a few meaningful semantic or
execution choices, and make each choice observable in the generated kernel.

## Deliverable

When proposing or implementing a task DSL, explain briefly:

- What is fixed by the task contract, and what the search may change.
- What each editable region means and which backend code it controls.
- Which schedule knobs are exposed and why they could affect performance.
- How malformed or semantically wrong candidates are rejected.
- The correctness and timing protocol, including its hardware and baseline.
- What the current search curve says, with uncertainty and unfinished work
  clearly labeled.

For a full workload, report the baseline and candidate on the same clock,
the quality and memory tradeoffs, repeat counts, and what remains unverified.
See the [public nanoGPT example](README.md#case-study-nanogpt) for how to
distinguish a measured run from a general speedup claim. Keep private run
details in the authorized project, never in reusable examples.
