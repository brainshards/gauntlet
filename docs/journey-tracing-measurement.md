# Multi-room tracing measurement

This is a disposable journey experiment, not a V0/V1 pass-mark assessment or a general performance claim. On one shared Linux x86_64 machine, using Blood `0.0.30 (#b47e811c, store vintage #0a10e4f8)` and GNU Time 1.10, the following was run in one build slot from the workspace root. The executable uses Blood's default build settings, with no explicit optimization or release flags. `$TMPDIR` is scratch space; the same binary is used for every trial.

```sh
yard slot run -- bash -c '
set -eu
blood build duel_batch.measurement.main -o "$TMPDIR/journey-measure"
"$TMPDIR/journey-measure"
/usr/bin/time -f "off_peak_kib=%M" "$TMPDIR/journey-measure" --off
/usr/bin/time -f "on_peak_kib=%M" "$TMPDIR/journey-measure" --on
/usr/bin/time --version | head -1
blood -V
'
```

Each measured batch repeats seeds 0–1999 a thousand times for each of three observation-only decision rules: brute, clue-aware, and the equivalent of clue-aware with the clue blanked. The last uses the same brute decisions rather than physically modifying the observation. The diamond has only four recurring scenario classes; these are not millions of independent layouts. Each batch performs 6 million runs and 47 million turns, producing 4 million wins and aggregate final health 28 million in either mode. The driver implements the documented policy decisions independently; `journey` remains the rules authority. Its parity test compares trace modes and checks the documented literal totals; the existing journey comparison also checks per-policy traced/untraced results on seed 0.

Timing is `std.perf.now_ns()` around the batch only, after one smaller warm-up of each mode. Compilation, process startup, printing, and warm-up are excluded. The measured work includes initialization, observations, policy decisions, state transitions, scoring and totals. Trace-off constructs no frames. Trace-on constructs post-action frames with action, state, view and score, stores them in a per-run vector, and consumes their fields after each run; allocation and consumption are included. It does not print or replay frames. This therefore measures this particular capture-and-consume workload, not frame construction alone, and not production tracing or storage.

Six paired trials alternated order: off/on, on/off, repeated three times. Nanoseconds in pair order were:

| Pair | Off | On |
|---|---:|---:|
| 1 | 357744958 | 964775786 |
| 2 | 350302409 | 901459898 |
| 3 | 343324545 | 942489027 |
| 4 | 346901995 | 889357716 |
| 5 | 343806276 | 882767447 |
| 6 | 357066367 | 917447657 |

Off median time was 348.60 ms, or 134.82 million turns/s; individual rates ranged from 131.38 to 136.90 million turns/s. On median time was 909.45 ms, or 51.68 million turns/s; rates ranged from 48.72 to 53.24 million turns/s. The ratio of median times gives **160.9%** overhead, `(on - off) / off`; paired time overheads ranged from 156.4% to 174.5%. These are observed spreads, not confidence intervals. There is visible noise and drift on a shared machine; the short fixed world and optimizing compiler limit how far this comparison generalizes.

Separate `/usr/bin/time` invocations of the already-built executable reported peak RSS of **1740 KiB off** and **1848 KiB on**. Each invocation runs one batch without the paired driver's warm-up, so these are whole-process peaks including startup and runtime, not incremental frame memory or a compiler peak. One RSS observation per mode cannot establish a reliable memory difference.
