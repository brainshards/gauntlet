# Clue trust experiment

This disposable comparison is separate from the game and journey rules. Before looking at outcomes, fix the following rules and policies.

The four seed-modulo-four journey route/hazard classes each occur with weight 1/4. Cross each with a single run-wide true or false salt clue; truth has the specified share independently of route. The diamond, navigation, ten persistent health, two-damage strikes, three-hit ghosts, relic, 300-turn limit and other action semantics match journey. Salt is unlimited and placed permanently in a room. A true clue means placed salt immediately blocks strikes; a false clue means it never blocks strikes. The clue text and placement observation are identical for both truths. The referee keeps truth private; only subsequent health loss reveals a failure of salt.

All scripts receive only their own current observations and their own past-view memory. They take the left arm to the relic and return the same way, taking the relic and exiting. In an unsalted room with a ghost, trusting salts; ignoring attacks. Checking salts unless it has observed its health drop immediately after its own salt action, in which case it attacks every ghost for the rest of the run. Trusting proceeds past ghosts in salted rooms; checking does likewise unless it observed failure. Ignoring attacks until a ghost disappears. All choices and the scenario weights are fixed here without outcome-based tuning.

## Results

Each cell is outcome, final health, turns. The route class is the seed modulo four, not a repeated sample. Classes 0 and 3 have a ghost on the chosen arm; 1 and 2 do not. All eight rows have equal route weight conditional on truth.

| Class | Clue | Trust | Check | Ignore |
|---:|---|---|---|---|
| 0 | true | win, 10, 8 | win, 10, 8 | loss, 0, 7 |
| 1 | true | win, 10, 7 | win, 10, 7 | win, 4, 9 |
| 2 | true | win, 10, 7 | win, 10, 7 | win, 4, 9 |
| 3 | true | win, 10, 8 | win, 10, 8 | loss, 0, 7 |
| 0 | false | loss, 0, 6 | loss, 0, 7 | loss, 0, 7 |
| 1 | false | win, 4, 7 | win, 2, 10 | win, 4, 9 |
| 2 | false | win, 4, 7 | win, 2, 10 | win, 4, 9 |
| 3 | false | loss, 0, 6 | loss, 0, 7 | loss, 0, 7 |

For false-clue share p, each true row has weight (1-p)/4 and each false row p/4. Mean health includes losses. Exact weighted results are:

| False share | Trust win / health | Check win / health | Ignore win / health | Win-rate leaders |
|---:|---:|---:|---:|---|
| 0 | 1 / 10 | 1 / 10 | 1/2 / 2 | trust and check |
| 1/4 | 7/8 / 8 | 7/8 / 31/4 | 1/2 / 2 | trust and check |
| 1/2 | 3/4 / 6 | 3/4 / 11/2 | 1/2 / 2 | trust and check |
| 1 | 1/2 / 2 | 1/2 / 1 | 1/2 / 2 | all three |

Checking never beats both alternatives in win rate. On false clues it costs a strike and a salt turn before attacking: in the safe-arm cases that means two less final health and one more turn than ignoring. Trusting instead takes three strikes in the relic room and wins there with four health. On the hazardous-arm cases, all three die before completing the trip. By construction the scripts coincide when the clue is true until ignoring attacks, while the false clue can only be detected after damage; the result is specific to these fixed scripts and rules, not a general claim about checking clues. It does not change any game pass mark.

The package's literal scenario and replay tests can be run from the workspace root with `yard slot run -- blood test -k "literal paired scenario results"` and `yard slot run -- blood test -k "clue truth stays hidden until observed strike and actions replay"`.
