# The first dungeon: design draft

Status: agreed as the starting design. Nothing is built yet. Every number is a starting guess, to be tuned in V0.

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
