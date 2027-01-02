# V0 observation-only imitation baseline

This is a small CPU imitation experiment, not independent rule discovery. It uses the existing V0 dungeon and the existing observation-only expert, ignore and brute scripts, without changing the game or the pass marks. The learner is deliberately limited and the result is negative against both scripted floors. A later [development ladder](v0-ladder.md) investigates individual limitations without reusing these reserved results to tune or claim a pass.

## Protocol, fixed before looking at the reserved results

The expert supplies demonstrations on exactly 64 training-mode games, starting numbers 0–63, played to completion. Training mode withholds the three combination set-ups described in the [design](design.md#training-and-test-dungeons). The 1,224 observed decision/action pairs are traversed in game and turn order, three times, with no shuffle. There are no test-mode demonstrations, paid resources, validation runs, or evaluation-time expert inputs. The two test-mode sets, 20000–20999 and 21000–21999 inclusive, were reserved in advance and are disjoint from training and each other. The policy, features, training budget and evaluation sets were fixed before inspecting their results; reporting and replay checks were added afterwards without changing the policy or training. No tuning was done on those results.

The policy remembers the complete sequence of its own observations in a game, starting at the initial view. It is given neither seed, mode nor referee state; it does not need its past actions as separate inputs. From that history it computes 28 numerical inputs: a constant bias; four current exits; four flags for whether the adjacent room has ever been observed; four flags for the direction back to the room from which the current room was first entered; relic here and carried; salt here and carried divided by four; asleep and awake ghost counts divided by two; presence of the beast and guard; health divided by ten; turns divided by 300; potion here and carried; whether a jar is here; metal carried; and whether the room is burning. Direction order is north, east, south, west. Unvisited rooms and all other hidden state stay unknown. This lossy encoding omits many observable details, including jar kinds, doors, webs and traps.

The network is one linear layer with 28 inputs and 51 action scores, including the bias input: **1,428 learned weights**, no hidden layer and no additional biases. It chooses the highest score, breaking ties by the first action in the fixed list in `v0/imitation.blood`; there is no action mask or expert fallback. The untrained comparison uses the same deterministic initial weights as the trained network. Initialization is an explicit 64-bit wrapping linear congruential generator seeded 12345, with weights in increments of 0.00001 from -0.01 to 0.01. For each example, online gradient descent takes one step of size 0.01 on half the sum of squared errors against a one-hot expert action; all 51 output weights are updated. This is three passes over 1,224 examples, or 3,672 updates. Training always starts anew; the trained weights are held fixed for both test sets.

From the workspace root with Blood 0.0.30:

```sh
yard slot run -- blood test v0/imitation.blood --show-output
```

The test prints the number of examples, then the two sets in order. Within each set the five totals are untrained, trained, ignore, brute and expert; the following pairs are trained-only wins and comparator-only wins, against untrained, ignore, brute and expert respectively. It also prints a winning autonomous replay and the first death in the first set. The test checks identical training from the fixed seed, an actual update reducing a fixture's loss, matching decisions for equal observations from distinct hidden states, the split boundaries, and a replay of the autonomous actions against every state, view and score. `v0/imitation.blood` as measured has SHA-256 `3c1b5102d4c209ea3e3f96696f6ea3008b17beafaa356b77e761ca0b57a59ac7`.

## Results

Each row is 1,000 games on the same starts as the other rows in that set. Turns are means over **all** games, including deaths and timeouts. A loss at zero health is a death; a living loss at turn 300 is a timeout.

| Starts | Policy | Wins | Deaths | Timeouts | Mean turns |
|---|---|---:|---:|---:|---:|
| 20000–20999 | untrained | 0 | 20 | 980 | 294.106 |
| 20000–20999 | trained | 196 | 627 | 177 | 63.617 |
| 20000–20999 | ignore | 569 | 431 | 0 | 12.010 |
| 20000–20999 | brute | 374 | 626 | 0 | 11.539 |
| 20000–20999 | expert | 977 | 23 | 0 | 25.090 |
| 21000–21999 | untrained | 0 | 19 | 981 | 294.445 |
| 21000–21999 | trained | 182 | 609 | 209 | 72.672 |
| 21000–21999 | ignore | 581 | 419 | 0 | 12.024 |
| 21000–21999 | brute | 370 | 630 | 0 | 11.529 |
| 21000–21999 | expert | 972 | 28 | 0 | 25.566 |

Paired differences below are trained-only wins versus comparator-only wins. Their difference is the trained win-rate advantage in games per 1,000, not an independent-samples estimate.

| Starts | Versus untrained | Versus ignore | Versus brute | Versus expert |
|---|---:|---:|---:|---:|
| 20000–20999 | 196–0 (+19.6 points) | 34–407 (-37.3) | 65–243 (-17.8) | 1–782 (-78.1) |
| 21000–21999 | 182–0 (+18.2 points) | 30–429 (-39.9) | 67–255 (-18.8) | 1–791 (-79.0) |

For one losing trace, starting number 20002, the trained policy's actions and post-action health are `North:10, South:10, East:10, East:10, North:10, North:8, North:2, South:2, Take:0`. It dies on turn 9. In contrast the replayed run on 20000 wins in six actions: `West, South, South, Take, North, East`.

The comparison shows that this particular small classifier learned something from the demonstrations compared with its initialization, but it does not beat even brute, much less ignore. Its restricted inputs, shallow model, small demonstration set and distribution shift from expert histories to its own mistakes limit what can be inferred about larger or differently trained policies. The expert is itself a script, not a source of independent rule discovery. These fixed test starts have now been seen and should not be reused to tune a policy and then claim a fresh test. **V0 has not passed**: the first V0 mark is not met here, and the separate held-back combination-use comparison against random has not been performed.
