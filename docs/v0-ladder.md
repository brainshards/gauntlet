# V0 imitation development ladder

## Fixed protocol, before evaluation

This is a development investigation, not a V0 pass-mark check. The frozen baseline and its previously seen results remain in [v0-imitation.md](v0-imitation.md). Use only local CPU; change neither dungeon rules nor pass marks. All labels come from training-mode games. Evaluate each policy against ignore and brute on the same 1,000 test-mode starts 1000–1999; these are development results, not reserved final sets. Do not use starts 20000–21999 for this investigation.

The rungs below are independent changes from the baseline, not a cumulative search. They retain its 51 actions, squared-error online updates, fixed initialization seed 12345, three ordered passes and learning rate 0.01 unless specified otherwise. No action mask, referee state, seed or test-mode expert labels reach a policy. Fix these budgets before evaluation:

1. Baseline: 64 expert games, starts 0–63; 28 inputs; linear scores.
2. Data: 128 expert games, starts 0–127; otherwise baseline.
3. Capacity: one eight-unit ReLU hidden layer and 51 linear outputs, same 64 games and 28 inputs. Initialize all weights with the baseline generator.
4. Features: 44 inputs, adding four jar-kind flags and four directions each for doors, webs and traps, otherwise baseline.
5. Learner states: baseline's 64 expert games plus expert labels on eight training-mode learner trajectories, starts 128–135, using the baseline learner; retrain from the same initialization over the combined data for three passes. The expert is told the actual learner action each turn so its remembered history is faithful.

Measure expert agreement by decisions, separately on expert trajectories and each learner's own trajectories in unseen training-mode starts 600–615. Learner-state labels use the same action-aware expert procedure. These starts are disjoint from every training start and the test-mode development starts. Report wins, deaths and timeouts on the paired test starts, both agreement numerators and denominators, and training time for each rung. Training time includes demonstration collection and fitting, but excludes agreement and test evaluation; measure it with the same local wall-clock method for every rung. Fixed-seed reproducibility, observation isolation and disjoint split tests remain required.

## Results

Each row uses 1,000 paired test-mode starts. The agreement fractions count decisions rather than games; each learner visits a different distribution of states, so the own-state fractions are not directly comparable samples. The expert reconstructs its own imperfect view-based memory on these histories, not the referee state. On a disagreement, its planned continuation is discarded and its remembered last action is replaced with the action actually taken.

| Rung | Wins | Deaths | Timeouts | Agreement on expert states | Agreement on own states | Training wall seconds |
|---|---:|---:|---:|---:|---:|---:|
| Baseline | 208 | 588 | 204 | 235/394 | 1122/2214 | 0.42 |
| More games | 132 | 777 | 91 | 243/394 | 574/1088 | 0.54 |
| Hidden layer | 0 | 133 | 867 | 162/394 | 1959/4800 | 0.37 |
| Richer inputs | 346 | 251 | 403 | 268/394 | 1318/2546 | 0.42 |
| Learner-state labels | 36 | 249 | 715 | 201/394 | 1681/3633 | 0.48 |
| Ignore | 599 | 401 | 0 | — | — | — |
| Brute | 371 | 629 | 0 | — | — | — |

The times are single local `/usr/bin/time` wall-clock measurements of the corresponding `ladder train` test, including Blood startup and test-runner overhead as well as data collection and fitting. They are approximate, not controlled benchmarks. The hidden layer's initialization, width and three-pass optimization are part of that particular intervention; a poor result does not establish that nonlinear models cannot help. The additional learner labels are also a single small, fixed collection rather than a general test of aggregation methods.

Paired results are learner-only wins versus script-only wins: baseline 26–417 against ignore and 79–242 against brute; more games 14–481 and 41–280; hidden layer 0–599 and 0–371; richer inputs 88–341 and 167–192; learner-state labels 4–567 and 10–345. The baseline's reproduced weights are checked against the frozen implementation. The richer-input rung improves wins by 138 games over the development baseline and improves expert-trajectory agreement, while the other individual interventions do not improve wins. This identifies the omitted observable details as a demonstrated limitation of this baseline, not proof they are the only cause or that every omitted detail matters. The richer policy still loses to both floors and times out in 403 games, so **no candidate here is recommended for a fresh V0 pass-mark check**. Further investigation may alter more than one choice, but these development starts must then remain development data.

Run `yard slot run -- blood test v0/ladder.blood --show-output` for the complete experiment and reproducibility checks. The five `ladder train` tests can also be selected individually with `-k "ladder train zero"` through `-k "ladder train four"` for training-only timing. This is not a V0 pass; the held-back combination comparison against random remains open.
