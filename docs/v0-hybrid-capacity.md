# Hybrid tactics: capacity diagnostic

This is the separate capacity comparison predeclared in [the design](design.md): it uses the original hybrid, not the pickup variant. It is a development diagnostic, not a pass claim or a rule change. It asks whether a larger network improves imitation and, separately, whether it wins games the routing baseline does not.

## Method

All nine models use the same 1,224 expert decisions, including repeats, in training-mode starts 0–63 in seed and decision order. Each has 106 visible-history inputs, 48 outputs, no biases, three online passes, squared-error updates and rate 0.01. The lowest index wins ties. Output 0 means continue via the original `explore` routing, which can itself take items; output 1 is Take; outputs 2–47 execute the corresponding `choices()` action unchanged. Actual actions and history reset each game. There are no masks or tactical overrides.

The linear model has 5,088 trainable weights; the 8-unit ReLU model has 1,232 (848 input and 384 output); the 128-unit model has 19,712 (13,568 input and 6,144 output). Each architecture uses seeds 12345, 23456 and 34567 with the visited linear-congruential generator. Linear initialization retains the original discrete values from −0.01 to 0.01. Each nonlinear layer maps the upper generator bits modulo 2,001 to evenly spaced values in ±sqrt(3/fan-in), with fan-in 106 for the hidden layer and 8 or 128 for the output layer. Backpropagation uses the output weights before their update. Nonfinite scores and updated weights stop training for that model; no such failures occurred in these nine runs.

Training agreement below is exact label agreement on the expert decisions, grouped by the expert label, not by the predicted action. All models use the same denominators: 1,022 continue, 164 Take and 38 other tactical decisions. Test outcomes are on paired test-mode development starts 1000–1999 only. Forced continue had 599 wins, 401 deaths and 0 timeouts. Gains are starts won by the model but not forced continue; losses are the reverse. Every seed is shown, not a selected best seed.

| Model | Init seed | Continue agreement | Take agreement | Other agreement | Wins | Deaths | Timeouts | Gains | Losses |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Linear | 12345 | 993/1022 | 115/164 | 0/38 | 495 | 312 | 193 | 0 | 104 |
| Linear | 23456 | 991/1022 | 115/164 | 0/38 | 495 | 311 | 194 | 0 | 104 |
| Linear | 34567 | 992/1022 | 115/164 | 0/38 | 495 | 311 | 194 | 0 | 104 |
| 8 ReLU | 12345 | 818/1022 | 18/164 | 0/38 | 432 | 340 | 228 | 1 | 168 |
| 8 ReLU | 23456 | 1022/1022 | 0/164 | 0/38 | 598 | 401 | 1 | 0 | 1 |
| 8 ReLU | 34567 | 1022/1022 | 0/164 | 0/38 | 596 | 395 | 9 | 0 | 3 |
| 128 ReLU | 12345 | 996/1022 | 107/164 | 0/38 | 495 | 311 | 194 | 0 | 104 |
| 128 ReLU | 23456 | 987/1022 | 110/164 | 0/38 | 495 | 307 | 198 | 0 | 104 |
| 128 ReLU | 34567 | 997/1022 | 108/164 | 0/38 | 492 | 306 | 202 | 0 | 107 |

## Development prediction counts

These count model outputs, not executed actions: continue can execute Take as part of routing. Counts are sparse: all indices not listed for a row are zero. Index 0 is continue; index 1 is Take; index `i` from 2 through 47 is `choices()[i + 3]` in the action order in `v0/imitation.blood` (for example 3 is Attack). This gives counts for every action, including zero predictions.

| Model | Seed | Index: prediction count |
|---|---:|---|
| Linear | 12345 | 0: 15729, 1: 50668 |
| Linear | 23456 | 0: 16042, 1: 50641 |
| Linear | 34567 | 0: 15790, 1: 50893 |
| 8 ReLU | 12345 | 0: 16904, 1: 4033, 4: 44, 6: 4122, 7: 1, 11: 253, 16: 711, 17: 3, 23: 2, 26: 8629, 29: 42, 33: 1, 37: 19305, 38: 1, 39: 1, 40: 1, 43: 3898, 45: 22507, 46: 110 |
| 8 ReLU | 23456 | 0: 11895, 16: 454, 18: 4, 24: 4, 32: 156, 34: 184 |
| 8 ReLU | 34567 | 0: 11858, 7: 295, 8: 1971, 12: 1, 14: 1, 18: 1, 22: 316, 30: 1 |
| 128 ReLU | 12345 | 0: 16965, 1: 49717 |
| 128 ReLU | 23456 | 0: 13889, 1: 53915 |
| 128 ReLU | 34567 | 0: 20884, 1: 48226 |

The 128-unit models imitate continue and Take at roughly the linear models' levels and never predict other tactical actions on these development games; they gain no wins over routing. The 8-unit models are much more initialization-sensitive: two nearly reproduce routing outcomes while failing to imitate Take, and one predicts many other actions but loses far more paired wins than it gains. Thus wins alone do not establish improved imitation or a useful learned tactic. These fixed seeds, initialization and training budget do not rule out other training procedures or architectures.

Rerun with `yard slot run -- blood test v0/hybrid_capacity.blood --show-output`. The file also runs bounded checks of dimensions, repeatable training, finite updates that reduce fixture loss, and the original action mapping.
