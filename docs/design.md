# The first dungeon: design draft

Status: agreed as the starting design. Disposable experiments exist, and so does a [first slice of V0](#v0-first-slice-fetch-the-relic) without hazards; the rest of the game described below is not built yet. Every number is a starting guess, to be tuned in V0.

## Disposable room preflight

This headless experiment is not V0 and does not change the game design below. It has one fixed room, eight health, a ghost with three hidden strength, a relic, and a visible clue that salt blocks ghosts. The starting number is recorded but does not change this fixed room. Attack removes one ghost strength. An unblocked ghost present at the start of a turn deals two damage after the action, even on the attack that defeats it. Salt blocks it immediately and for the rest of the run; take acquires the relic. Exit wins only if the adventurer is alive and carrying the relic; exiting empty-handed or dying loses. Score is one only on a win, otherwise zero. Actions after a terminal outcome do not change state.

The player view exposes the clue, ghost presence, health, salt, relic possession, turn and outcome, but not the starting number or the ghost's remaining strength. Full trace frames contain the input, full state, player view and score; they are diagnostic records, not player observations. Replaying the recorded inputs from the same start reproduces every frame. A losing `Attack, Attack, Take, Exit` run can be forked after its first attack: replace the second attack with salt and keep the remaining two actions to win without changing the original trace.

Run the two-script batch from the workspace root (Blood 0.0.28):

```text
blood test -k "scripted batch without trace" --show-output
blood test -k "scripted batch with trace" --show-output
```

Both use starting number 17. The brute script attacks three times, takes and exits: five turns, two health, score 1. The clue script uses salt, takes and exits: three turns, eight health, score 1. The first command emits no frames; the second emits post-turn frames. For example, its last clue-script frame (source-location prefix omitted) is:

```text
Frame { action: Action.Exit, state: State { seed: 17, health: 8, ghost: 3, salted: true, relic: true, turns: 3, outcome: Outcome.Won }, view: View { health: 8, ghost_present: true, clue_salt: true, salted: true, relic_carried: true, turns: 3, outcome: Outcome.Won }, score: 1 }
```

## Disposable multi-room journey

This separate, headless rules experiment does not change the one-room preflight or the game design below. Four rooms form a connected diamond: entrance 0, arms 1 and 2, and relic room 3. At either end left and right select the two arms, swapped on odd seeds; from either arm left returns to the entrance and right goes to the relic. Seeds modulo four choose which arm initially has a ghost; the relic room always has one. These are small, repeating scenario classes, not a general dungeon generator.

Health starts at 10 and persists throughout. A ghost attacks for two health after each action in its room, even a defeating attack or departure. Three attacks defeat it; unlimited salt blocks it immediately and permanently in that room. The visible clue says salt blocks ghosts, an optional advantage not apparent from ghost presence alone. The player can take the relic only in room 3, and exit only at the entrance: exiting there without the relic loses, while exiting alive with it wins. Death loses; otherwise the 300th action loses unless it already won. Terminal states never change. There is no inventory limit, healing, other monster, or simulated map beyond the diamond; actions with no applicable effect still consume a turn.

A player gets only the current room's observation, including its room number, exits, local ghost and salt, clue, health, relic, turns and outcome; neither seed nor future rooms are exposed. Referee state and replay frames are private diagnostics, not policy input. Recorded actions can be replayed from the seed and compared against every post-action state, observation and score.

### Paired observation-only comparison

This is a disposable scripted experiment, not a V0/V1 pass-mark assessment or a claim about understanding language. The two disjoint sets, selected before examining outcomes, are seeds **0–999** and **1000–1999**, inclusive. Each contains four distinct labeled route/hazard scenarios, one for each seed modulo four, repeated 250 times; these are not 1,000 independent layouts. Room numbers and the exit behavior are fixed simplifications the scripts use for navigation.

Each run starts from the same seed for all three policies. All receive only the current `View`; the referee alone holds the seed and state. The brute policy attacks any unblocked ghost until it disappears; the clue-aware policy salts it when the visible salt clue is present, otherwise attacking. The clue-blanked policy is exactly the clue-aware policy with `clue_salt` removed from each observation. All take the relic when visible, take the left arm from the entrance, move right to the relic, then return by left moves and exit. They do not search or remember unseen rooms. The policies and sets were fixed rather than tuned to the observed sample.

Run from the workspace root with Blood 0.0.30:

```sh
yard slot run -- blood test -k "journey paired policy comparison and replay" --show-output
```

The test checks the following literal totals for each set, plus equality of brute and blanked outcomes on every paired start. Health and turns below are means over **all** 1,000 runs, including losses; health is zero on death.

| Set | Policy | Wins / win rate | Mean final health | Mean turns |
|---|---|---:|---:|---:|
| 0–999 | brute | 500 / 50% | 2 | 8 |
| 0–999 | clue-aware | 1000 / 100% | 10 | 7.5 |
| 0–999 | clue-blanked | 500 / 50% | 2 | 8 |
| 1000–1999 | brute | 500 / 50% | 2 | 8 |
| 1000–1999 | clue-aware | 1000 / 100% | 10 | 7.5 |
| 1000–1999 | clue-blanked | 500 / 50% | 2 | 8 |

In each set, clue-aware wins and brute loses on 500 paired starts; the reverse occurs on zero. Clue-aware versus blanked has the same 500–0 difference, while brute versus blanked has zero differing outcomes. There are no timeouts in these runs. This deliberately small world gives salt unlimited, immediate protection, so the result demonstrates this particular rule and script, not generalization or a language capability.

A separate [clue trust experiment](clue-trust.md) compares trusting, checking and ignoring a sometimes-false salt clue.

A separate [clue test cost experiment](clue-cost.md) measures when a health-costly test beats both trusting and ignoring.

For a contrast, seed 0 has a ghost on the chosen arm and in the relic room. Brute's post-action health is `Left:10, Attack:8, Attack:6, Attack:4, Right:4, Attack:2, Attack:0`: it dies on turn 7. Clue-aware's is `Left:10, Salt:10, Right:10, Salt:10, Take:10, Left:10, Left:10, Exit:10`: it wins on turn 8. The blanked policy follows the brute trace. The command prints private diagnostic frames for these three runs and replays their actions, checking every state, observation and score; traced and untraced terminal results are checked for parity. These diagnostic frames are never policy input. Steady-state timing is outside this comparison.

### Steady-state tracing costs

The [multi-room tracing measurement](journey-tracing-measurement.md) reports warmed, alternating trace-off/on batch timings and separate executable peak RSS. It is a disposable experiment and does not change the pass marks below.

## V0 first slice: fetch the relic

The `v0` package starts step 1 of the order of work. It is separate from the disposable experiments above and replaces none of their results. It has the ten-room grid, the relic and the way home; it has no monsters, items, other world rules, words, brute-force or expert script yet.

**The dungeon.** The starting number alone decides it. Ten rooms grow one at a time inside a five-by-five grid, each joined to a room already there, so every room can be reached. Each remaining wall between neighbouring rooms then opens with a one-in-four chance, which gives some dungeons loops. Every exit works both ways. The entrance and the relic are in two different rooms, chosen at random.

**Turns.** The actions are north, east, south, west, take and wait. Each costs one turn, including a move into a wall and a take with nothing there, which change nothing else. Take picks up the relic in its room. Stepping into the entrance alive with the relic wins at once; there is no exit action, and being at the entrance without the relic ends nothing. A game not won by the end of turn 300 is lost; a win on turn 300 counts. Health starts at 10 and nothing lowers it yet. After a win or a loss, actions change nothing. The score is 1 for a win and 0 otherwise.

**What a player sees.** The current room only: its exits, whether the relic is there, and its place counted in rooms east and north of the entrance, plus whether the relic is carried, health, turns and the outcome. The place lets a player recognise a room it has visited, and it could be worked out from the player's own moves. The starting number, the relic's room, the other rooms and the position inside the five-by-five grid are not shown.

**The exploring script.** Its only input is the list of views so far. It takes the relic when it sees it. Otherwise it enters the first unvisited room in the order north, east, south, west, and when there is none goes back the way it first entered the room. With the relic it goes back that way to the entrance, which is not always the shortest way.

Run from the workspace root with Blood 0.0.30:

```sh
blood test v0/lib.blood -k "v0 "
```

The tests check these figures for seeds **0–999**, inclusive:

| Measure | Result |
|---|---:|
| Distinct layouts | 1,000 of 1,000 |
| Relic brought home by the exploring script | 1,000 of 1,000 |
| Mean turns | 10.808 |
| Most turns | 19 |

Two layouts count as the same when their rooms, exits and relic match as seen from the entrance, wherever they sit in the grid. Replaying each game's starting number and actions gives the same state, view and score after every turn.

This shows that a player can find its way home from views alone. It is not a testbed pass mark: with no hazards, nothing here separates careful play from brute force.

### Plain terminal play and replay

From the workspace root, with Blood 0.0.30, run `blood run plain -- 0` (replace 0 with any unsigned 64-bit starting number). Enter one command per line: `n`, `e`, `s`, `w` (or the full direction), `t` or `take`, and `wait`. Moves into walls and taking nothing still cost a turn. Invalid commands cost nothing. `r` or `replay` displays the initial observation and every post-action observation again, using the same starting number and recorded actions; it does not advance the game. `q` or `quit` ends the session, and EOF ends it after processing any final unterminated command. Replay remains available after a win or timeout. The run and replay exist only in memory; there is no save file.

For example, the beginning of seed 0 is:

```text
Room east=0 north=0; exits N=false E=false S=true W=false; relic here=false
Health=10 carried=false turn=0 outcome=Outcome.Playing
Visited rooms:
  east=0 north=0 exits N=false E=false S=true W=false relic=false
Commands: n/e/s/w, t (take), wait, r (replay), q (quit)
> wait
Room east=0 north=0; exits N=false E=false S=true W=false; relic here=false
Health=10 carried=false turn=1 outcome=Outcome.Playing
```

The room list remembers only observations from visited rooms, updated on a return; it does not reveal the seed, unvisited rooms or the relic's location before seeing it. The view covers only this implemented slice, not the later hazards, items or actions. It does not implement training or V1.

## What we want to find out

1. Can an AI discover how a world works by playing in it, without being told?
2. Once words matter, is a small language model worth its cost over a tiny network, and for which jobs?

Proving this comes first. Making a good game comes later.

## The idea behind the game

You can brute-force your way through, but it costs you. Looking around, reading clues and using the world's rules is cheaper. The gap between those two ways of playing is what we measure.

## The game

- One adventurer, turn by turn. Ten rooms on a grid, with a new layout every game.
- You see the room you are in and remember the rooms you have visited.
- 10 health and room for 4 items. 300 turns.
- Actions: move, attack, pick up, use, throw, read, wait.
- The same starting number always gives the same dungeon, so every player can face identical games.
- It runs without graphics. A plain view lets a person play it or watch a replay.

The separate [hidden-bid duel experiment](hidden-bid-duel.md) explores simultaneous reveal; it does not change this dungeon's turn-based design.

## The world's rules

These never change. The player is told none of them.

1. Oil burns, and fire spreads across it.
2. Fire burns wooden doors and webs.
3. Water puts out fire.
4. Water carries lightning to everything standing in it.
5. Noise wakes sleeping monsters in the next room.
6. Breaking a door, fighting and throwing metal all make noise.
7. Awake monsters go towards the last noise they heard.
8. Ghosts can't cross salt.
9. Beasts stop to eat meat.
10. Armoured guards shrug off blades, but not fire or lightning.
11. Monsters can set off traps too.
12. Taking the relic wakes the whole dungeon.
13. *Against common sense:* ghosts are drawn to light.
14. *Against common sense:* healing potions make beasts stronger when thrown at them, and harm ghosts.

Rules 13 and 14 help separate what an AI learned here from what it already knew.

**Held back from training:** luring monsters onto oil with noise and then lighting it; luring a ghost away with light; leading a guard over a trap. Training dungeons never offer these set-ups. Test dungeons do.

## V0: no words

One job every time: get the relic and return to the entrance alive. It proves that the game, the scoring and the training work. We expect the tiny network to win.

## V1: words matter

**A different job each game, in plain English:**
- Fetch: "Bring back the blue idol."
- Fetch with a limit: "Bring back the relic, but kill nothing."
- Rescue: "Get the prisoner out before the torch dies." (The prisoner only follows; talking comes later.)
- Destroy: "Burn the ledger. Nobody must know you were here."

Tests use wording never seen in training, and some new combinations of job and limit.

**Written clues**, 3 to 5 in each dungeon:
- They cover where things are, what a monster fears, which way is safe, or how a rule works.
- About 1 in 4 is wrong or out of date. Every wrong clue can be caught, by another clue or by looking.
- No job needs a clue. Clues make it cheaper, not possible.

## Scoring

- **Main score:** the share of games where the job was done, every limit was kept and the player got out alive.
- **Also recorded:** health left, turns used, games played in training, time per decision and memory used.

## Who plays

| Player | Why it's there |
|---|---|
| Brute-force script | Sets the floor |
| Expert script that knows every rule and every true clue | Sets the ceiling |
| Tiny network, without the words | Shows how far reflexes go |
| Tiny network, with the words turned into numbers by a small ready-made text reader | Gives it a fair chance at V1 |
| Small language model, before training | Shows what it brings with it |
| Small language model, after training | Shows what it can learn |
| Small language model that plans, with the tiny network moving | The mix we expect to win |
| Frontier model | Shows how far thinking alone goes |

All play the same unseen test dungeons. Target PC: a graphics card with 8 GB of memory, shared with the game.

## Pass marks

**The testbed, before we train anything**
- The expert script does at least 85% of jobs, and the brute-force script 20 to 40%.
- In V1, the expert does at least 20 points worse when its clues are blanked out.
- Scores for the same player on two separate sets of 1,000 dungeons are within 5 points.

**V0**
- The tiny network beats the brute-force script by at least 20 points on unseen dungeons.
- It uses at least one held-back combination more often than a player acting at random. If not, it learned tricks, not the world.

**V1**
- *The language model earns its place* if it, or the mix, beats the better tiny network by at least 10 points on unseen jobs, and averages under 1 second a decision on the target PC.
- *It doesn't* if the tiny network with words stays within 10 points. We would report that plainly and use the cheaper AI.
- **Taught or found out:** we tell the small model a rule in one sentence, and compare that with letting it play until it finds the rule.

## Order of work

1. The game, both scripts and the plain view. Check the testbed pass marks.
2. V0: train the tiny network.
3. V1: add jobs and clues, and check the testbed marks again.
4. V1: run every player and write up the result.
5. Next: a prisoner to question, who may lie.

Each step stops if its pass marks fail, and we fix the design before going on.

## Still open

- Which small language model to start from.
- How many training games each player gets. V0 will show what is practical.
- Whether 14 rules are too many to discover in a 300-turn game.
