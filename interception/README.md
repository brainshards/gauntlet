# Timed interception experiment

This disposable headless scenario is separate from the turn-based dungeon design. It asks whether a script that aims correctly can miss when its action arrives too late. Rules have no capabilities: callers supply recorded inputs, never a clock or script during replay.

A tick starts with the target at the position in state (initially 0) and covers arrival offsets 0 through 9. There is at most one action per tick, with an arrival offset and an aimed position. Offsets 0 through 5 inclusive are on time; 6 through 9 are late. An on-time action hits only the current target position. A late action, a wrong aim, or no action scores one miss; a hit scores one hit. Offsets 10 or greater have not arrived in this tick: they are treated as no action and are not queued; a caller must supply an arrival in the appropriate later tick. After resolution the target advances one position and the tick increments, even when there is no action. The view is emitted at the end of the tick and describes only that resolved tick and cumulative score; it contains no future inputs. No-action arrival and aim fields are ignored. The caller records each input including the no-action flag and replays by feeding the same sequence from the initial state. Every resulting state, view and score is deterministic.

## Scripted batch

From the repository root (Blood 0.0.28):

```sh
blood test -k 'batch trace on' --show-output
blood test -k 'batch trace off' --show-output
```

The script aims at the current target for four ticks, with offsets 5, 5, 6, 5. Both runs print the final state: 4 ticks, 3 hits, 1 miss. Trace on also prints each view; trace off prints no per-tick views. In the sample trace, `tick: target, outcome, cumulative hits/misses` is:

```text
0: 0, Hit, 1/0
1: 1, Hit, 2/0
2: 2, Late, 2/1
3: 3, Hit, 3/1
```

Run `blood check && blood test` for the normal workspace checks. The batch is not a training or shared harness.
