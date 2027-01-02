# Three prototype traces and costs

These are disposable experiments, not the V0/V1 testbed. This comparison is evidence for future reuse, not a harness, training result, budget, or a substitute for the [testbed pass marks](design.md#pass-marks).

## Measurement

One Linux x86_64 machine, Blood `0.0.30 (#b47e811c, store vintage #0a10e4f8)`, GNU Time 1.10; workspace default build settings, no release or optimization flags. From the workspace root, execute the following in one build slot, in this order. Inputs are fixed by the existing scripts. Output was sent to the terminal, including trace output; don't redirect just one mode when comparing them.

```sh
yard slot run -- bash -c '
set -eu
/usr/bin/time -f "elapsed_seconds=%e peak_rss_kib=%M" blood test -k "scripted batch without trace" --show-output
/usr/bin/time -f "elapsed_seconds=%e peak_rss_kib=%M" blood test -k "scripted batch with trace" --show-output
/usr/bin/time -f "elapsed_seconds=%e peak_rss_kib=%M" blood test -k "batch trace off" --show-output
/usr/bin/time -f "elapsed_seconds=%e peak_rss_kib=%M" blood test -k "batch trace on" --show-output
/usr/bin/time -f "elapsed_seconds=%e peak_rss_kib=%M" blood run duel_batch.main
/usr/bin/time -f "elapsed_seconds=%e peak_rss_kib=%M" blood run duel_batch.main -- --trace
'
```

One observation per command, elapsed wall time rounded to 0.01 s; peak RSS is GNU Time's maximum resident set size for the command, not a sum across concurrent processes. Rates divide the scripted turns by the displayed elapsed time. Overhead is `(on - off) / off`, not an isolated trace cost.

| Batch | Turns (definition) | Off: seconds, turns/s, peak KiB | On: seconds, turns/s, peak KiB | Observed time overhead | Score parity |
|---|---|---|---|---|---|
| Dungeon | 8 actions (5 brute + 3 clue) | 0.30, 26.7, 217588 | 0.22, 36.4, 185272 | -26.7% | Both assert scores 1 and 1, health 2 and 8. |
| Interception | 4 resolved ticks | 0.25, 16.0, 195456 | 0.22, 18.2, 188052 | -12.0% | Both assert 3 hits, 1 miss. |
| Duel | 6 submissions across 3 duels | 0.28, 21.4, 201528 | 0.03, 200.0, 75424 | -89.3% | Both print `duels=3 turns=6 scores=3:3`. |

The negative overheads are observed differences, **not evidence tracing makes the rules faster**. These batches are extremely short; startup, compilation, test runner, caching, output, scheduling and timer resolution dominate. In particular the traced command follows the untraced command and can benefit from warmed caches; the duel changes especially sharply. Dungeon and interception run filtered tests while duel uses `blood run`; dungeon also constructs and checks replay frames in both modes. Thus neither these rates nor RSS isolate game execution or establish a fair ranking. A meaningful steady-state or incremental tracing cost remains unmeasured; repeat with controlled cache state and sufficiently long representative workloads before making a performance decision. No workload was enlarged or new harness introduced here.

## Evidence and differences

- **Dungeon:** fixed seed 17, actions `Attack, Attack, Attack, Take, Exit` and `Salt, Take, Exit`. The trace records post-action input, full state, player view and score; its clue run ends with `Exit`, health 8, turn 3, won, score 1. Both modes construct frames and replay them, comparing every state, view and score. The separate fork test changes the second action of a losing trace without changing the original. The player view hides seed and remaining ghost strength; full diagnostic frames do not and must not be sent as player observations. No deadline is modeled.
- **Interception:** four ticks aim at the current target, offsets 5, 5, 6, 5; trace views show `Hit, Hit, Late, Hit`. Input records include action presence, arrival offset and aim. A separate replay test checks each resulting state and view; arrivals and no-action are replayed without a clock. Deadline 5 is inclusive, offsets 6–9 are late, and 10 or later is treated as no action, not queued. Views expose the resolved tick and cumulative score, not future inputs. This is simulated timing, not a measured wall-clock decision deadline.
- **Duel:** three pairs of bids (2:3, 3:3, 4:3), with player 1 submitting first in the middle duel. Before reveal, the next player's trace view has neither bid and zero scores; after reveal both views and recorded inputs are printed. Ordered player/bid inputs replay state and both views, including a rejected duplicate in the replay test. Inputs contain private bids and the trace must stay private until reveal. Views hide the other bid until both submissions; this in-process convention is not a security boundary for a caller holding referee state. No deadline is modeled.

The rules packages declare `caps: []`: replay uses recorded inputs rather than a live clock, random source or opponent. The duel batch is a separate host-facing package with environment and stdio capabilities and a dependency on `duel`; the other batches are tests inside their rules packages. The dungeon's seed is recorded but does not vary its fixed room. The trace-on examples and full commands are also described in [dungeon design](design.md#disposable-room-preflight), [interception](../interception/README.md), and [duel](hidden-bid-duel.md).

## Reuse or gaps

A reusable *test pattern* is promising: record initial conditions and ordered inputs, replay without scripts or clocks, and compare each public view, state and score against captured or literal evidence. Privacy tests should compare views from distinct hidden states, and timing tests should cover the deadline boundary and absent/late input. Dungeon's immutable fork test and duel's both-orders/rejected-input tests are useful specialized patterns, not requirements for every game.

A small generic replay iterator or trace assertion helper is a candidate only after another real consumer shows that its typed inputs, state, per-player views and timing semantics fit; no shared library is justified by these three tiny prototypes yet. Dungeon retains full diagnostic state, duel needs reveal-aware access to private records, and interception requires recorded arrival decisions; flattening them into a single player-visible trace would leak information or lose timing evidence. Gaps include a durable/versioned record format, access controls for stored traces, real clock-to-input capture, representative long-running performance measurements and any common API that preserves each game's semantics. These are observations, not commitments to build them.
