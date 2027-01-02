# The first dungeon: design draft

Status: agreed as the starting design. Disposable experiments exist, and so does a [first slice of V0](#v0-first-slice-fetch-the-relic) with ghosts and salt; the rest of the game described below is not built yet. Every number is a starting guess, to be tuned in V0.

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

The `v0` package starts step 1 of the order of work. It is separate from the disposable experiments above and replaces none of their results. It has the ten-room grid, the relic, the way home, ghosts, and salt to stop them (world rules 8 and 12). It has no other monsters, items or world rules, no words, and no expert script that knows every rule yet.

**The dungeon.** The starting number alone decides it. Ten rooms grow one at a time inside a five-by-five grid, each joined to a room already there, so every room can be reached. Each remaining wall between neighbouring rooms then opens with a one-in-four chance, which gives some dungeons loops. Every exit works both ways. The entrance and the relic are in two different rooms, chosen at random. Four single portions of salt lie in four different rooms, chosen at random from the eight that are neither the entrance nor the relic's. Two sleeping ghosts are in two different rooms, chosen at random from the nine that are not the entrance, so a ghost can share a room with the relic or with salt.

**Turns.** The actions are north, east, south, west, take, wait, attack, and use salt on the north, east, south or west doorway. Each costs one turn, including one with no effect, such as a move into a wall or a take with nothing there. Take picks up one item. Stepping into the entrance alive with the relic wins at once; there is no exit action, and being at the entrance without the relic ends nothing. A game not won by the end of turn 300 is lost; a win on turn 300 counts. Health starts at 10, only ghosts lower it, and nothing restores it. Reaching 0 loses at once, even on the step into the entrance. After a win or a loss, actions change nothing. The score is 1 for a win and 0 otherwise.

**Inventory.** There are four slots. The relic and each portion of salt fill one each. Take with no free slot does nothing. Nothing can be dropped, but using salt frees its slot.

**Salt.** Using a portion lays a line across one doorway of the current room, for the rest of the game. No ghost can cross that doorway in either direction; the adventurer can. Using salt on a wall or on a doorway already salted does nothing and keeps the portion.

**Ghosts.** A ghost has three strength and begins asleep. A sleeping ghost does nothing. Picking up the relic wakes every ghost, and attacking a ghost wakes it. An attack removes one strength from the lowest-numbered ghost in the room, and a ghost with none left is gone. Everything is decided in this order each turn:

1. The adventurer's action happens, including any waking.
2. Every awake ghost that began the turn in the adventurer's room takes two health, even if the action defeated it or the adventurer walked away. Defeating one ghost therefore costs six health.
3. Every other awake ghost, and any the adventurer walked away from, moves one room along a shortest route to the adventurer through unsalted doorways, trying north, east, south, west in that order when routes tie. With no such route it stays where it is. A ghost that arrives does not strike until the next turn.

There is no chance in any of this. Three strength, two damage and ten health are carried over from the earlier experiments. The ghost and salt counts, the placement and the scripts below were written down before any game was measured and were not changed afterwards.

**What a player sees.** The current room only: its exits, which of its doorways are salted, whether the relic or salt is there, how many sleeping and awake ghosts are there, and its place counted in rooms east and north of the entrance, plus whether the relic is carried, how much salt is carried, health, turns and the outcome. A ghost's remaining strength is not shown. The place lets a player recognise a room it has visited, and it could be worked out from the player's own moves. The starting number, the contents of other rooms, the other rooms themselves and the position inside the five-by-five grid are not shown.

**The scripts.** Each script's only input is the list of views so far; it is never given the starting number or the referee's state. All three share one exploring script:

- **Ignore** is the exploring script alone. It takes the relic when it sees it, and takes salt when it sees it and carries fewer than three portions, which keeps a slot for the relic. Otherwise it enters the first unvisited room in the order north, east, south, west, and when there is none goes back the way it first entered the room. With the relic it goes back that way to the entrance, which is not always the shortest way. It pays no attention to ghosts.
- **Brute** attacks whenever an awake ghost is in the room, and otherwise explores.
- **Salt-aware** acts only when an awake ghost is in the room. If the doorway on its way home is unsalted and it has salt, it salts that doorway; once the doorway is salted, it walks through, leaving the ghost behind. With no salt it attacks. Otherwise it explores.

No script attacks a sleeping ghost, and brute carries salt it never uses. So on one starting number all three make the same moves until the first turn that begins beside an awake ghost, and brute and salt-aware differ only in how they answer it. Ignore is there to show what walking on without either answer is worth.

### Fighting against scarce salt

This comparison is exploratory. It is not the testbed pass mark, and nothing was trained. The sets are seeds **0–999** and **1000–1999**, inclusive, chosen in advance. They have now been looked at, so the full check at the end of step 1 must use fresh ones.

Run from the workspace root with Blood 0.0.30:

```sh
yard slot run -- blood test v0/lib.blood -k "v0 "
```

Outside the shared build host, leave out `yard slot run --`. The tests check every figure below except the differences, which follow from them. Health and turns are means over all 1,000 games, with health 0 on death.

| Set | Script | Wins | Deaths | Timeouts | Mean final health | Mean turns |
|---|---|---:|---:|---:|---:|---:|
| 0–999 | ignore | 567 (56.7%) | 433 | 0 | 3.560 | 12.127 |
| 0–999 | brute | 160 (16.0%) | 840 | 0 | 1.540 | 12.999 |
| 0–999 | salt-aware | 583 (58.3%) | 417 | 0 | 2.854 | 13.574 |
| 1000–1999 | ignore | 573 (57.3%) | 427 | 0 | 3.550 | 12.135 |
| 1000–1999 | brute | 150 (15.0%) | 850 | 0 | 1.428 | 13.054 |
| 1000–1999 | salt-aware | 553 (55.3%) | 447 | 0 | 2.640 | 13.588 |

Brute and salt-aware on the same starting numbers:

| Set | Both win | Only salt-aware wins | Only brute wins | Neither wins | Salt-aware's lead |
|---|---:|---:|---:|---:|---:|
| 0–999 | 159 | 424 | 1 | 416 | 42.3 points |
| 1000–1999 | 150 | 403 | 0 | 447 | 40.3 points |

Between the two sets, the win rate differs by 0.6 points for ignore, 1.0 for brute and 3.0 for salt-aware, and salt-aware's lead over brute by 2.0.

Each set has 1,000 distinct layouts. The two sets share one, so there are 1,999 in all. Two layouts count as the same when their rooms, exits and relic match as seen from the entrance, wherever they sit in the grid; ghosts and salt are not compared. Replaying each game's starting number and actions gives the same state, view and score after every turn.

**What it shows.** Salt beats standing and fighting by a wide margin. It does **not** show that salt is worth using: simply walking home past the ghosts does about as well, 1.6 points worse than salt-aware on the first set and 2.0 better on the second. Most of the lead over brute therefore comes from not fighting. This salt-aware script waits for a ghost to arrive before laying salt, and so usually pays two strikes, four health, to shake one off.

**Two contrasting games.** Seed 2 is the first that salt-aware wins and brute loses. Both scripts reach the relic with three portions and ten health, and step west into a room with an awake ghost on turn 17. From there, the health after each action is:

- Brute: `Attack:8, Attack:4, Attack:0`. The second ghost arrives during the first attack, and it dies on turn 20.
- Salt-aware: `SaltSouth:8, South:4`. It wins on turn 19, with both ghosts behind the line.

Seed 889 is the only game that brute wins and salt-aware loses. A ghost sleeps in the relic's room. Brute defeats it there and is home on turn 11 with two health. Salt-aware spends its one portion to leave it behind, but meets an awake ghost two rooms later with no salt left, and dies fighting on turn 10.

**Gaps.**

- Awake ghosts always know where the adventurer is. World rule 7, moving towards the last noise, is not built, and neither are noise, light and the other monsters and items.
- No script lays salt before a ghost arrives, plans a shorter way home, or chooses between walking on and salting. An expert script should do all three.
- Brute wins 15 to 16% of games here, below the 20 to 40% the pass marks ask for, and no script comes near 85%. The numbers have not been tuned to change that.
- Attacking a sleeping ghost is possible, but no script tries it.

### Plain terminal play and replay

From the workspace root, with Blood 0.0.30, run `blood run plain -- 0` (replace 0 with any unsigned 64-bit starting number). Enter one command per line: `n`, `e`, `s`, `w` (or the full direction), `t` or `take`, `a` or `attack`, `un`, `ue`, `us`, `uw` (or `use north` and so on) to lay salt across a doorway, and `wait`. Actions with no effect, such as moving into a wall, still cost a turn. Invalid commands cost nothing. `r` or `replay` displays the initial observation and every post-action observation again, using the same starting number and recorded actions; it does not advance the game. `q` or `quit` ends the session, and EOF ends it after processing any final unterminated command. Replay remains available after a win, death or timeout. The run and replay exist only in memory; there is no save file.

For example, the beginning of seed 0 is:

```text
Room east=0 north=0; exits N=false E=false S=true W=false; salted N=false E=false S=false W=false
Here: relic=false salt=false ghosts asleep=0 awake=0
Health=10 carried=false salt carried=0 turn=0 outcome=Outcome.Playing
Visited rooms, as last seen:
  east=0 north=0 exits N=false E=false S=true W=false salted N=false E=false S=false W=false relic=false salt=false ghosts=0
Commands: n/e/s/w, t (take), a (attack), un/ue/us/uw (use salt on a doorway), wait, r (replay), q (quit)
> wait
Room east=0 north=0; exits N=false E=false S=true W=false; salted N=false E=false S=false W=false
Here: relic=false salt=false ghosts asleep=0 awake=0
Health=10 carried=false salt carried=0 turn=1 outcome=Outcome.Playing
```

The room list remembers only observations from visited rooms, updated on a return, so a ghost listed there may have moved since. It does not reveal the seed, unvisited rooms, or the relic, salt or ghosts before they are seen. The view covers only this implemented slice, not the later monsters, items or actions. It does not implement training or V1.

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
