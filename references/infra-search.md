# GPU infrastructure search playbook

Use the rounds as decision points, not mandatory serial barriers. For a small
task, collapse rounds. For a long campaign, keep a queue of independent
directions ready while the current batch runs. Do not copy machine-specific
constants, private examples or the previous campaign's thresholds.

## Round 0: Freeze the comparison

Write a short contract before launching: baseline revision and source digest,
inputs and data order, shapes and their frequencies, precision, optimizer and
schedule, required outputs and saves, hardware allocation, timer, quality
threshold, allowed changes, cost cap and stop condition. Check current rules for
external benchmarks. Reproduce the baseline locally on the target hardware.

Keep separate incumbent tables:

| Class | Allowed change | Evidence |
| --- | --- | --- |
| Exact | Execution only, same observable bits | Byte checks of relevant outputs and state; qualify nondeterminism explicitly |
| Numerical | Same math, different rounding or reduction | Predeclared error limits, reference gradients/state and final quality |
| Co-design | Different model, schedule, optimizer algorithm or training distribution | Only with permission; separate controls and claims |

Measure three clocks separately: steady GPU work (events on the relevant
streams), training loop (including its stalls), and fresh-process wall through
required flush and exit. Also record the official timer when different. For
distributed work, use the benchmark's timing rule and inspect the slow rank.
Distinguish cold compile, warm file caches and a resident process. Never move
required work outside a timer to improve a score.

## Round 1: Find time worth recovering

Trace a representative slice per stage, including transitions, rare expensive
shapes, save boundaries and the tail. Compare unprofiled control runs. Break
down host launch gaps, device kernels, transfers, collectives, synchronization,
compilation, initialization and output. Time waiting for completion, not only
asynchronous submission. Avoid synchronizing every op in a throughput run.

Prioritize exposed time on the critical path. A first estimate is
`sum(calls_per_stage * median_delta_per_call * exposed_fraction)` across
stages. Treat overlap as uncertain; do not sum simultaneous savings. For
example, saving 5 us on 20,000 exposed calls can save 100 ms, while saving
50 us on 100 calls can save only 5 ms. If eliminating an entire region cannot
close the gap, change the scope of the next hypothesis.

## Round 2: Build an automatic experiment loop

Define each direction as a small plugin: reference, workload samples, generator,
legality predicate, canonical form, lowering, correctness test, benchmark and
installation into the parent. Require a no-op control through the same harness.
Prefer a few real implementation alternatives over many inactive flags.

```text
while authorized and within budget and not paused:
    choose a ready direction, reserving capacity for integration checks
    propose a batch from fresh structures and diverse qualified parents
    normalize inactive fields; discard invalid, duplicate and no-op variants
    build in isolation; verify actual dispatch and required test coverage
    measure survivors against interleaved controls on matching hardware
    persist all receipts; promote diverse survivors at the next fidelity
    if progress stalls: diagnose, rotate direction or request a new family
```

- Keep a stable candidate key from the parent source, normalized program and
  backend. Keep trial identity separate: input digest, environment, device,
  seed, cache regime, fidelity and repeat index. A repeat is not a new idea.
- Save immutable source manifests and append-only trial records. Record status,
  rejection reason, measured samples, correctness maxima, fallback, peak memory,
  elapsed wall and exit code. A launch marker is not a completion receipt.
- Reuse compiled artifacts only when compatible with source, shapes, dtypes,
  strides, compiler, runtime and architecture. Invalidate on change. Partition
  independent probes across authorized devices; keep a distributed timed run
  exclusive. Bound host compilers, memory, disk and queue depth.
- Use an allocation lock and a per-campaign pause signal. On restart reconcile
  active work with receipts, retry transient infrastructure failures separately,
  and retain failed attempts. Never kill unrelated jobs. Stop dispatch on pause,
  budget exhaustion, verified target, or a broken validation harness.

## Round 3: Search structures, not just launch parameters

Start a broad batch spanning materially different implementations. Refine
multiple parents with one-edit neighbors, occasional multi-edit mutations and
fresh proposals. Adjust the mix by valid unique yield and measured gain per
GPU-minute. Do not ask the agent to pick each tile or inspect every failure.
Useful directions, chosen by the trace:

| Symptom | Structural choices before fine tuning |
| --- | --- |
| Memory traffic or intermediate copies | Read strided banks directly, fuse gathers/scatters, change packing, move a transform into the consumer |
| Forward or backward dominates | Jointly vary saved tensors vs recomputation, reduction trees, split reductions, specialized backward and epilogues |
| Matmul or irregular dispatch | Per-shape library plans vs custom tiles, grouped ordering, persistent work distribution, layout and padded tails |
| Small optimizer kernels | Group compatible state updates, fuse pointwise passes, reorder independent launches, preserve update cadence |
| GPU bubbles or long pauses | Profile host reads, allocator churn, graph breaks, compilation, data staging, logging and writer backpressure |
| Distributed tail | Change bucket readiness, collective order and stream dependencies; overlap only work with verified independent lifetimes |

Only then vary tile dimensions, stages, warps, traversal and vector width inside
each family. Search cross-region changes directly when shared layout, aliasing
or communication makes the isolated kernel comparison misleading.

## Round 4: Qualify and promote cheaply

1. **Static:** check coverage, reduction completeness, bounds, alignment,
   dependencies, aliasing and resource limits. Verify the generated code really
   differs and dispatch selects it. Fail closed on unsupported shapes or mark
   explicit reference fallback; never attribute fallback timing to a candidate.
2. **Numerical:** replay real inputs plus edge cases. Compare full outputs,
   gradients, mutable buffers and multi-step state. Use per-tensor absolute and
   relative checks with a near-zero floor, not only a global norm. Check finite
   values and expected `(rank, stage, shape, path)` sets, not just row counts.
3. **Microbenchmark:** randomize or interleave baseline and candidate order,
   warm up both, repeat measurements, record dispersion and reject gains below
   the measured noise floor. Rank by weighted savings plus worst-shape guardrails.
4. **Short integrated run:** truncate execution, not the original schedule.
   Replay late-stage shapes separately if the prefix misses them. Preserve RNG,
   data position and optimizer state across comparisons. A resident trainer is a
   proxy until reset equivalence and ordering effects have been checked.
5. **Full run:** batch compatible improvements before costly cross-retests.
   Advance a few distinct winners and a control, not every microbenchmark win.
   Use a fresh process with the required saves, validation and timer. Keep proxy
   scores off the full-run leaderboard.

For causal workloads, perturb future inputs while holding scoring targets fixed;
also perturb a previous packed document. Verify protected outputs are unchanged
and an affected output actually changes. For asynchronous work, force buffer
reuse and slow consumers. For speculative execution, force rollback, replay and
compare RNG, sampler, optimizer, pending writes and outputs to the reference.
Check that graph capture and warmup leave the promised initial state intact.

## Round 5: Combine and redirect

Keep a compatibility table with prerequisites, conflicts, and a reference option
for each region. Start with a few compatible stacks and leave-one-out controls.
If full runs are costly and observations accumulate, fit a regularized model of
main effects and selected pairs, bootstrap proposals and reserve exploration.
For sparse data, a diverse beam with local edits is sufficient. A predicted win
only earns a trial; it is never a measured result.

Review by batch: proposed, unique, valid, timed, promoted, confirmed, best valid
time vs cost and rejection reasons. Use these to decide the next round:

- Mostly duplicates or invalids: fix normalization or generate valid structures
  by construction before increasing volume.
- Fast kernels but flat full runs: inspect dispatch, hidden copies, side streams,
  memory pressure and barrier timing. Compare the combined region, not more tiles.
- Unstable ordering: repeat the control, rotate device/order and recalibrate the
  proxy against full runs. Keep stalls in the reported time.
- No gain above noise across several independent batches: re-profile the current
  incumbent and change the transformation family. Report a budget-specific
  plateau rather than claiming a hardware limit.

## Round 6: Confirm and hand off

Freeze the winning source and test plan before confirmation. Use fresh seeds or
independent repeats as appropriate, interleave same-node controls, and specify
the statistical test and inclusion rule in advance. Keep all completed runs,
including quality misses. Separate discovery results from confirmation. Report
matched comparisons on matched runs and overall summaries on all eligible runs.
Never present a single best time as typical, or a local error bound as downstream
quality. Do not attribute a stack's gain to individual changes without ablations.

Verify the exact runnable tree against the intended revision, including non-code
assets. Exclude archive metadata and stray files. Audit source snapshots, log
headers, command lines and commit metadata before any authorized publication.
Use relative data paths from launch, keep raw logs private, document redactions,
and export only the intended evidence. Do not embed identities, infrastructure
details, unpublished work or credentials in reusable skills or examples.
