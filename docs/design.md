# The first dungeon: design draft

Status: agreed as the starting design. Disposable experiments exist, and so does a [first slice of V0](#v0-first-slice-fetch-the-relic) with ghosts, a beast, an armoured guard, salt, noise, doors, throwing, fire, oil, water, lightning, meat, light, a healing potion and a trap, in training and test dungeons; the rest of the game described below is not built yet. Every number is a starting guess, to be tuned in V0.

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

The `v0` package starts step 1 of the order of work. It is separate from the disposable experiments above and replaces none of their results. It has the ten-room grid, the relic, the way home, ghosts, salt to stop them, wooden doors, a web, one piece of metal to throw, jars of oil, water, fire and lightning, noise, a beast, an armoured guard, meat, a healing potion, a lamp and a trap (all 14 world rules). It has no words. Its expert and brute-force scripts [meet the testbed pass marks for step 1](#step-1-check).

**The dungeon.** The starting number and the mode, training or test, alone decide it. This describes a test dungeon; [what training leaves out](#training-and-test-dungeons) comes after. Ten rooms grow one at a time inside a five-by-five grid, each joined to a room already there, so every room can be reached. Each remaining wall between neighbouring rooms then opens with a one-in-four chance, which gives some dungeons loops. Every exit works both ways. The entrance and the relic are in two different rooms, chosen at random. Four single portions of salt lie in four different rooms, chosen at random from the eight that are neither the entrance nor the relic's. Two sleeping ghosts are in two different rooms, chosen at random from the nine that are not the entrance, so a ghost can share a room with the relic or with salt. One piece of metal lies in a room chosen at random from the four that are not the entrance and hold neither the relic nor salt. Two different doorways, chosen at random from all of them, start with a closed wooden door. Metal and doors are drawn last, so they leave the rooms, relic, salt and ghosts of every starting number as they were before metal and doors existed. After them, for the same reason, come the web and the jars. One more doorway, chosen at random from those without a door, starts with a web across it. Five jars, two of oil and one each of water, fire and lightning, lie in five different rooms chosen at random from the nine that are not the entrance, so a jar can share a room with anything else. Last, and again so that nothing above changes, come the other monsters and items. One sleeping beast and one sleeping armoured guard are in two more rooms chosen at random from those that are not the entrance and hold no ghost, so the four monsters start in four different rooms. One piece of meat, one healing potion and one lamp lie in three different rooms chosen at random from those that are not the entrance and hold no jar. After all of these, one more doorway, chosen at random from those with neither a door nor a web, has a trap. Every floor starts bare.

**Turns.** The actions are north, east, south, west, take, wait, attack, use salt on the north, east, south or west doorway, throw the metal north, east, south or west, use a jar of any of the four kinds or throw one north, east, south or west, use the meat, the potion or the lamp or throw one north, east, south or west, and read. Each costs one turn, including one with no effect, such as a move into a wall or a take with nothing there. Take picks up one item: the relic first, then salt, then metal, then a jar, meat, the potion or the lamp, no two of which start in one room (if they come to share one, they are taken in that order). **Read** is always allowed and does nothing but use the turn, because V0 has no words to read. Stepping into the entrance alive with the relic wins at once; there is no exit action, and being at the entrance without the relic ends nothing. A game not won by the end of turn 300 is lost; a win on turn 300 counts. Health starts at 10, only monsters, fire, lightning and the trap lower it, and only drinking the potion restores it. Reaching 0 loses at once, even on the step into the entrance. After a win or a loss, actions change nothing. The score is 1 for a win and 0 otherwise.

**Inventory.** There are four slots. The relic, the metal, each portion of salt, each jar, the meat, the potion and the lamp fill one each. Take with no free slot does nothing. Using salt, throwing the metal, or using or throwing anything else frees its slot. Only the meat and the lamp can be put down quietly.

**Salt.** Using a portion lays a line across one doorway of the current room, for the rest of the game. No ghost can cross that doorway in either direction; the adventurer, the beast and the guard can. Using salt on a wall or on a doorway already salted does nothing and keeps the portion.

**Doors.** A closed door is seen from both of its rooms. Moving into it breaks it for good and uses the turn, and the adventurer stays where they are; the next move goes through. There is no separate action for this, no way to open a door quietly and no way to close one. A door stops the adventurer and anything thrown. It also stops the beast and the guard, which neither break it nor open it. It does not stop ghosts, which only salt does, and salt can be laid across its doorway before or after it is broken.

**Webs.** A web is seen from both of its rooms. Moving into it tears it for good and uses the turn, just as with a door, but makes no noise. It stops only the adventurer: monsters and thrown things pass through and leave it whole.

**Trap.** A trap is seen from both of its rooms. The first to walk through its doorway, either way, sets it off and still arrives: the adventurer loses two health, as from a monster's blow, and a monster of any kind loses three strength, which armour does not stop. It is then gone for good. If several cross in one turn, the adventurer is first, then the ghosts, the beast and the guard. Setting it off is silent and wakes nothing. Thrown things fly over it, fire and water leave it alone, and there is no way to disarm, move or make one. Monsters take no notice of it when they choose a route.

**Jars.** Using a jar breaks it in the adventurer's own room. Throwing it breaks it where thrown metal would land: in the next room, or in the adventurer's own when a wall or a closed door is in the way. Either way the jar is spent, even if it changes nothing. Using or throwing a jar that is not carried does nothing. Breaking a jar is silent.

- **Oil** covers the room's floor. In a burning room it catches at once. On a wet floor it is washed away.
- **Water** puts out any fire in the room, washes away any oil, and leaves the floor wet for the rest of the game. A wet room cannot burn.
- **Fire** sets the room alight, unless its floor is wet.
- **Lightning** strikes everything standing in the room if its floor is wet: each monster there, asleep or awake, loses three strength, and the adventurer, if there, loses six health. On any other floor it does nothing.

**Fire.** An oiled room burns for three turns, counting the one in which it catches, and the oil is used up. Any other room burns for one. More oil on a burning room starts its three turns again; more fire does nothing. When a room catches, every closed door and web on its doorways burns away at once and in silence. Each turn a burning room takes one strength from every monster in it, asleep or awake, and two health from the adventurer if they are in it. It then lights every oiled room that a doorway joins to it, salted or not. A room lit that way first does harm, and first spreads, on the next turn, so fire crosses oil one room a turn and leaves the adventurer one action to get out. Fire does not cross a room without oil. Items, salt and the relic do not burn, and neither fire nor lightning wakes a monster that lives through it.

**Meat.** Using the meat sets it down in the adventurer's own room, and throwing it lands it where thrown metal would land. Both are silent. An awake beast in a room where meat lies stops and eats: the meat is gone at once, and for three turns, counting the one in which it starts, the beast neither strikes nor moves, whatever is done to it. It still hears noises, and afterwards goes towards the last one. Meat does not wake a beast or call one from another room. Ghosts and guards ignore it.

**Potion.** Using the potion drinks it: the adventurer regains six health, up to ten, and nothing else in the room is touched. Throwing it breaks it where a thrown jar would break, in silence. A beast there, asleep or awake, gains three strength, with no upper limit, and each ghost there loses three. It does nothing to a guard or to the adventurer, and wakes nothing. Either way the potion is spent, even if it changes nothing.

**Light.** The lamp is always lit and never goes out, whether it lies in a room or is carried. Using it sets it down in the adventurer's own room, and throwing it lands it, unbroken, where thrown metal would land. Both are silent. An awake ghost sees it in its own room and through a doorway from the next room, unless a closed door is in that doorway; salt and webs do not hide it. A ghost that sees the lamp goes to it and stays with it, and pays no attention to noise meanwhile, though it still remembers the last one it heard. If the doorway between them is salted, it waits on its own side and does not look for a way round. Once it no longer sees the lamp it goes back to following noise. Light does not wake a ghost, and beasts and guards ignore it. The lamp is the only light: a burning room draws nothing.

**Throwing.** Thrown metal flies through the doorway and lands in the next room. A wall or a closed door stops it, and it lands in the adventurer's own room without breaking the door. It hurts nothing, and it can be picked up and thrown again. Throwing with no metal does nothing.

**Noise.** Three things make a noise, and nothing else does: breaking a door and attacking a monster, both in the adventurer's room, and thrown metal, in the room where it lands. Walking, taking, using salt, waiting, reading, drinking, attacking with no monster there and being struck by one are silent, and so is throwing anything but metal. A noise wakes every sleeping monster in its own room and in every room joined to that one by a doorway, whether or not the doorway has salt or a closed door. It wakes nothing through a wall or two rooms away. A monster already awake hears every noise in the dungeon; one that sleeps through a noise has not heard it. Each monster remembers only the last noise it heard, and the noise that wakes it counts.

**Monsters.** Ghosts, the beast and the guard each have three strength and begin asleep. A sleeping monster does nothing. Picking up the relic wakes every monster, wherever it is, but is not a noise; otherwise only noise wakes one. An attack strikes one monster in the room: a ghost first, the lowest-numbered if there are two, then the beast, then the guard. It removes one strength from a ghost or the beast. It does nothing to the guard, whose armour turns the blade, but is still a noise. Only fire, lightning and the trap hurt the guard. A monster with no strength left is gone. Everything is decided in this order each turn:

1. The adventurer's action happens, including any noise and waking, a jar's or potion's effect and any door or web it burns.
2. An awake beast in a room where meat lies starts to eat.
3. Every awake monster that began the turn in the adventurer's room, and is not eating, takes two health, even if the action defeated it or the adventurer walked away. Defeating one ghost or beast by attacks therefore costs six health.
4. Every burning room does its harm, burns down by one turn and spreads. An adventurer who walked out this turn is not hurt; one who walked in is.
5. Every awake monster that is not eating moves at most one room. A ghost that sees the lamp does as set out above. Any other goes along a shortest route to the last noise it heard, trying north, east, south, west in that order when routes tie. A ghost's route uses only unsalted doorways, and a beast's or guard's only those without a closed door. It goes even when it is with the adventurer, so a noise elsewhere can draw it away. With no such route, or once it is where the noise was, it stays where it is. A monster that arrives beside the adventurer does not strike until the next turn.

A monster that is awake but has heard no noise, which only taking the relic can bring about, stays where it is until it hears one or, for a ghost, sees the lamp. It still strikes an adventurer who is with it. Monsters never know where the adventurer is, but a ghost that sees a carried lamp follows it.

There is no chance in any of this. Three strength, two damage and ten health are carried over from the earlier experiments. The counts, the placement, the rules for doors, webs, the trap, throwing, jars, fire, noise, meat, the potion, light, the beast and the guard, and the ignore, brute and salt-aware scripts below were written down before any game was measured with them and were not changed afterwards. The expert came later, was replaced once, and was tuned on seeds below 2000 only; no number in the game was changed for it.

**What a player sees.** The current room only: its exits, which of its doorways are salted or have a closed door, a web or a trap, whether the relic, salt or metal is there, which jar is there, whether the meat, potion or lamp is there, whether its floor is bare, oiled or wet, whether it is burning, how many sleeping and awake ghosts are there, whether the beast is there and is asleep, awake or eating, whether the guard is there and is asleep or awake, and its place counted in rooms east and north of the entrance, plus whether the relic is carried, how much salt is carried, whether the metal is carried, how many jars of each kind are carried, whether the meat, potion and lamp are carried, health, turns and the outcome. A monster's remaining strength, the noise it is heading for, how long a beast will go on eating and how long a fire will last are not shown. A room lit on a bare floor has burnt out by the time it is next seen, so only the harm and the missing doors and webs show it burned. The place lets a player recognise a room it has visited, and it could be worked out from the player's own moves. The starting number, the mode, the contents of other rooms, the other rooms themselves and the position inside the five-by-five grid are not shown.

**The scripts.** Each script's only input is the views so far, and for the expert also what it did itself; none is ever given the starting number or the referee's state. The first three share one exploring script:

- **Ignore** is the exploring script alone. It takes the relic when it sees it, and takes salt when it sees it and carries fewer than three portions, which keeps a slot for the relic. Otherwise it enters the first unvisited room in the order north, east, south, west, and when there is none goes back the way it first entered the room. With the relic it goes back that way to the entrance, which is not always the shortest way. It pays no attention to ghosts, and breaks any door, tears any web and sets off any trap in its way by walking on.
- **Brute** attacks whenever an awake ghost is in the room, and otherwise explores.
- **Salt-aware** acts only when an awake ghost is in the room. If the doorway on its way home is unsalted and it has salt, it salts that doorway; once the doorway is salted, it walks through, leaving the ghost behind. With no salt it attacks. Otherwise it explores.
- **Expert** knows every rule. From its views and its own actions it keeps a dungeon as it believes it to be: a map, where each thing lies, where each monster should be by now and which noise it is following. Each new view corrects that belief. It acts in this order:
  1. Visit every room it can reach unharmed without waking anything, and take the potion if it can be reached the same way.
  2. If jars it can safely reach would save health, throw water then lightning, or oil then fire, from next door into the room whose sleepers would cost it most. This kills them in silence. After fire it waits for the flames to die.
  3. Play out ways to the relic and home, or to a new room, by the game's own rules in the dungeon it believes in. It starts from the cheapest way, then tries adding one action at each stop: lay salt, throw metal, set down or throw the meat or the lamp, throw the potion, break or throw any jar, attack, or wait. It keeps the one that leaves most health and looks for another to add, up to three. It counts on drinking the potion when the next step would kill it, or at four health or less when nothing would strike. An item need not be carried yet if it can be fetched unharmed.

  It follows the plan for as long as each view is the one it expected, and otherwise plans again. It is not a perfect player: it adds actions one at a time, uses each kind of thing once in a plan, and only guesses at the harm from monsters it has not met.

  Its use of the rules wins games. In seeds 0–299 there are games it wins and would lose if one use of salt, metal, meat, the lamp or a thrown potion were wasted and its other moves kept. The tests check this for each of the five.

The rest of this paragraph is about ignore, brute and salt-aware. None takes notice of the beast or the guard: all three walk on past them, and brute answers only ghosts, so that brute and salt-aware still differ in one thing. None picks up or uses the metal, a jar, the meat, the potion or the lamp, or reads, or listens for what its own noise will do. None attacks a sleeping ghost, and brute carries salt it never uses. So on one starting number all three make the same moves until the first turn that begins beside an awake ghost, and brute and salt-aware differ only in how they answer it. Ignore is there to show what walking on without either answer is worth.

### Training and test dungeons

One starting number gives the same rooms, doorways and placement in both modes. A test dungeon has everything described above. A training dungeon is that dungeon with just enough left out that none of the three set-ups [held back from training](#the-worlds-rules) can happen in it. The player carries things between rooms, so no arrangement of rooms could prevent them; only a missing ingredient can.

Each set-up is defined twice. It is **used** when this happens in play:

- **Oil:** a monster walks towards a noise into a room with oil on its floor, and the oil catches while that monster is still there. Washing the oil away first undoes it.
- **Light:** a ghost goes from one room to another because it sees the lamp, whether the lamp is carried or lying there.
- **Trap:** the guard sets off the trap. Only noise makes a guard walk, so it was led there.

It is **offered** by a dungeon, at the start or at any later turn, while all its ingredients are left anywhere, carried or not:

- **Oil:** a monster; oil, in a jar or on a floor; and fire, in a jar or burning.
- **Light:** a ghost and the lamp.
- **Trap:** the guard and the trap.

Noise is not in the list because there is no way to take it out: an attack on any monster makes one. Nothing in the game makes a new monster, jar, lamp or trap, so a set-up that is not offered at the start can never be used, whatever the player does.

Offered means that the ingredients are there, not that every dungeon makes the set-up easy. To show that it can be done, the tests also play seeds 2000–2199 with a simple plan for each set-up that knows the whole dungeon. In the 200 test dungeons the plans bring off oil in 140, light in 194 and the trap in 36; a miss means only that the plan failed there. In the training dungeons of the same seeds they bring off none. On seeds 12000–13999, every test dungeon offers all three set-ups and no training dungeon offers any.

The choices for a training dungeon are drawn after everything else. First, with equal chances, it leaves out both jars of oil, or the jar of fire, or all four monsters. If the monsters stay, it then leaves out, with even chances, either both ghosts or the lamp, and, again with even chances, either the guard or the trap. The dungeons without monsters are there so that training can still show that oil burns and carries fire.

The referee's state holds the mode and which set-ups have been used, so every replay frame records both. Neither is in the player's view.

### Fighting against scarce salt

This comparison is exploratory. It is not the testbed pass mark, and nothing was trained. The sets are seeds **0–999** and **1000–1999**, inclusive, chosen in advance. Every game uses a test dungeon. They have been looked at, and the expert was tuned on them, so the [step 1 check](#step-1-check) uses fresh ones.

Run from the workspace root with Blood 0.0.30:

```sh
yard slot run -- blood test v0/lib.blood -k "v0 "
```

Outside the shared build host, leave out `yard slot run --`. The tests check every figure below except the differences, which follow from them. Health and turns are means over all 1,000 games, with health 0 on death.

| Set | Script | Wins | Deaths | Timeouts | Mean final health | Mean turns |
|---|---|---:|---:|---:|---:|---:|
| 0–999 | ignore | 584 (58.4%) | 416 | 0 | 3.378 | 11.938 |
| 0–999 | brute | 369 (36.9%) | 631 | 0 | 2.412 | 11.348 |
| 0–999 | salt-aware | 441 (44.1%) | 526 | 33 | 2.784 | 20.849 |
| 0–999 | expert | 967 (96.7%) | 33 | 0 | 8.076 | 25.253 |
| 1000–1999 | ignore | 599 (59.9%) | 401 | 0 | 3.348 | 11.898 |
| 1000–1999 | brute | 371 (37.1%) | 629 | 0 | 2.234 | 11.428 |
| 1000–1999 | salt-aware | 445 (44.5%) | 514 | 41 | 2.698 | 23.138 |
| 1000–1999 | expert | 965 (96.5%) | 35 | 0 | 7.986 | 25.592 |

Brute and salt-aware on the same starting numbers:

| Set | Both win | Only salt-aware wins | Only brute wins | Neither wins | Salt-aware's lead |
|---|---:|---:|---:|---:|---:|
| 0–999 | 358 | 83 | 11 | 548 | 7.2 points |
| 1000–1999 | 362 | 83 | 9 | 546 | 7.4 points |

Between the two sets, the win rate differs by 1.5 points for ignore, 0.2 for brute, 0.4 for salt-aware and 0.2 for the expert, and salt-aware's lead over brute by 0.2.

Each set has 1,000 distinct layouts. The two sets share one, so there are 1,999 in all. Two layouts count as the same when their rooms, exits and relic match as seen from the entrance, wherever they sit in the grid; monsters, salt, doors, webs and the other items are not compared. Replaying each game's starting number and actions gives the same state, view and score after every turn.

Adding the trap changed these figures. The scripts and everything else in the dungeon are the same, but none of the three knew about the trap, so some games now lose two health to it. Ignore won 62.4 and 64.5% before, brute 37.7 and 36.8%, and salt-aware 46.9 and 46.5%. Salt-aware's timeouts fell from 98 to 74.

Adding the beast and the guard, before that, changed the figures too. The scripts and the earlier placement are the same, but two more monsters wake with the relic or a noise, walk to noises and strike, and salt stops neither. Every script won less often afterwards: ignore won 88.2% of each set before, brute 60.9 and 58.4%, and salt-aware 66.1 and 66.7%. Salt-aware's timeouts fell from 264 to 98.

Adding the web and jars, earlier still, changed the figures a little. The scripts leave jars alone, but tearing the web costs a turn, so games run about half a turn longer. Ignore won 884 and 885 before; brute and salt-aware win and lose exactly as often as they did.

The figures before those replaced others measured before noise, doors and metal were added, when awake ghosts always knew where the adventurer was. The scripts are the same. Ghosts now come only when a noise calls them, so every script wins more often: ignore won 56.7 and 57.3% before, brute 16.0 and 15.0%, and salt-aware 58.3 and 55.3%.

**What it shows.** On these dungeons, walking on past monsters beats both simple answers to ghosts: ignore wins 14.3 and 15.4 points more often than salt-aware. An awake monster that hears nothing new does not follow, so stopping to answer a ghost mostly costs health, and fighting calls every other monster that is awake or near. Salt still beats fighting. All 74 of salt-aware's timeouts are one fault in that script: a door it broke woke a ghost before it had the relic, it retreated behind its salt to the entrance, found no unvisited room it could still reach by its own rule, and waited there until turn 300.

**Two contrasting games.** Seed 36 is the first that salt-aware wins and brute does not. Both scripts set off the trap on the first move, then wake the ghost in the relic's room by taking the relic on turn 4, which leaves them six health. From there, the health after each action is:

- Brute: `Attack:4, Attack:0`. The first blow calls the guard, which then strikes as well, and brute dies on turn 6.
- Salt-aware: `SaltSouth:4, South:2, West:2`. It makes no noise, so the guard never comes, and it wins on turn 7.

Seed 104 is the first that brute wins and salt-aware does not. On turn 22 both walk into the relic's room with full health and find a ghost awake there. Brute defeats it for six health, takes the relic on turn 26 and is home on turn 28 with four health. Salt-aware lays salt, walks back to the entrance with six health, and waits there until time runs out.

**Gaps.**

- No training dungeon has both a ghost and the lamp, so training cannot show rule 13, that ghosts are drawn to light. Any dungeon with both would let the player lure the ghost.
- The expert has no plan aimed at leading a monster over the trap or onto oil. It does either only when playing out a way home shows that it saves health.
- An earlier expert used no metal, meat or lamp and laid salt only to free a slot, and still won 95.1% of each set here. Those rules save health and win a few more games, but most dungeons can be won without them.
- Salt-aware gives up the search when a ghost cuts it off before it has the relic.
- Brute wins 37% of games here, inside the 20 to 40% the pass marks ask for, but ignoring every monster wins 58 to 60% without knowing any rule. The numbers have not been tuned to change that.
- Attacking a sleeping ghost is possible. Only the expert weighs it up.

### Plain terminal play and replay

From the workspace root, with Blood 0.0.30, run `blood run plain -- 0` (replace 0 with any unsigned 64-bit starting number) for a test dungeon, or `blood run plain -- 0 training` for a training one. Enter one command per line: `n`, `e`, `s`, `w` (or the full direction), `t` or `take`, `a` or `attack`, `un`, `ue`, `us`, `uw` (or `use north` and so on) to lay salt across a doorway, `tn`, `te`, `ts`, `tw` (or `throw north` and so on) to throw the metal, `oil`, `water`, `fire`, `lightning` (or `use oil` and so on) to break that jar here, `oil n` (or `throw oil north`) and so on to throw it, `meat`, `potion`, `lamp` (or `use meat` and so on) to set down the meat or lamp here or drink the potion, `meat n` (or `throw meat north`) and so on to throw one, `read`, and `wait`. Moving into a closed door breaks it, moving into a web tears it, and moving through a trapped doorway sets off the trap. Actions with no effect, such as moving into a wall, still cost a turn. Invalid commands cost nothing. `r` or `replay` displays the initial observation and every post-action observation again, using the same starting number, mode and recorded actions, under a heading that names the mode; it does not advance the game. `q` or `quit` ends the session, and EOF ends it after processing any final unterminated command. Replay remains available after a win, death or timeout. The run and replay exist only in memory; there is no save file.

For example, the beginning of seed 0 is:

```text
Room east=0 north=0; exits N=false E=false S=true W=false; salted N=false E=false S=false W=false; doors N=false E=false S=false W=false; webs N=false E=false S=false W=false; traps N=false E=false S=false W=false
Here: relic=false salt=false metal=false jar=none meat=false potion=false lamp=false floor=bare burning=false ghosts asleep=0 awake=0 beast=none guard=none
Health=10 carried=false salt carried=0 metal carried=false jars carried oil=0 water=0 fire=0 lightning=0 meat carried=false potion carried=false lamp carried=false turn=0 outcome=Outcome.Playing
Visited rooms, as last seen:
  east=0 north=0 exits N=false E=false S=true W=false salted N=false E=false S=false W=false doors N=false E=false S=false W=false webs N=false E=false S=false W=false traps N=false E=false S=false W=false relic=false salt=false metal=false jar=none meat=false potion=false lamp=false floor=bare burning=false ghosts=0 beast=none guard=none
Commands: n/e/s/w, t (take), a (attack), un/ue/us/uw (use salt on a doorway), tn/te/ts/tw (throw metal), oil/water/fire/lightning (break that jar here; add n/e/s/w to throw it), meat/potion/lamp (set down here, or drink the potion; add n/e/s/w to throw it), read, wait, r (replay), q (quit)
> wait
Room east=0 north=0; exits N=false E=false S=true W=false; salted N=false E=false S=false W=false; doors N=false E=false S=false W=false; webs N=false E=false S=false W=false; traps N=false E=false S=false W=false
Here: relic=false salt=false metal=false jar=none meat=false potion=false lamp=false floor=bare burning=false ghosts asleep=0 awake=0 beast=none guard=none
Health=10 carried=false salt carried=0 metal carried=false jars carried oil=0 water=0 fire=0 lightning=0 meat carried=false potion carried=false lamp carried=false turn=1 outcome=Outcome.Playing
```

The room list remembers only observations from visited rooms, updated on a return. It does not reveal the seed, unvisited rooms, or the relic, salt, metal, jars, doors, webs, trap, floors, fires, meat, potion, lamp or monsters before they are seen. A monster listed there may have moved since, and a fire gone out. It does not say what a monster has heard or how long a fire will last. The view covers only this implemented slice, not the later words. It does not implement training or V1.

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

### Step 1 check

**The dungeon meets every testbed mark that applies to step 1, so by these marks it is fit for training.** The mark on blanked clues waits for V1, and nothing was trained.

This is the second check. The first used an expert that made no use of metal, meat or the lamp and laid salt only to free a slot, so it did not know every rule. That one won 95.4 and 94.7% on seeds 10000–10999 and 11000–11999. Those seeds had then been seen, so they could not judge its replacement.

The new expert was tuned only on seeds below 2000. The dungeon, its numbers and the brute-force script stayed as they were. Everything was frozen in a commit that named the new sets, **14000–14999** and **15000–15999**, which nothing had used before. They were then run once in test dungeons, and nothing was changed after seeing them. Both scripts are given only views and their own past actions. Health and turns are means over all 1,000 games, with health 0 on death.

| Set | Script | Wins | Deaths | Timeouts | Mean final health | Mean turns |
|---|---|---:|---:|---:|---:|---:|
| 14000–14999 | expert | 969 (96.9%) | 31 | 0 | 7.926 | 24.835 |
| 15000–15999 | expert | 961 (96.1%) | 39 | 0 | 7.982 | 24.758 |
| Difference | expert | 0.8 points | 8 | 0 | 0.056 | 0.077 |
| 14000–14999 | brute | 377 (37.7%) | 623 | 0 | 2.370 | 11.746 |
| 15000–15999 | brute | 357 (35.7%) | 643 | 0 | 2.398 | 11.431 |
| Difference | brute | 2.0 points | 20 | 0 | 0.028 | 0.315 |

| Mark | Result | |
|---|---|---|
| Expert does at least 85% of jobs | 96.9 and 96.1% | Pass |
| Brute does 20 to 40% of jobs | 37.7 and 35.7% | Pass |
| Expert's two scores within 5 points | 0.8 | Pass |
| Brute's two scores within 5 points | 2.0 | Pass |

The same frozen scripts were run on the first check's seeds in the same go. These are not fresh, so they do not decide anything, but every mark passes on them too:

| Set, already seen | Script | Wins | Deaths | Timeouts | Mean final health | Mean turns |
|---|---|---:|---:|---:|---:|---:|
| 10000–10999 | expert | 978 (97.8%) | 22 | 0 | 8.126 | 25.607 |
| 11000–11999 | expert | 963 (96.3%) | 37 | 0 | 7.970 | 25.718 |
| Difference | expert | 1.5 points | 15 | 0 | 0.156 | 0.111 |
| 10000–10999 | brute | 378 (37.8%) | 622 | 0 | 2.390 | 11.471 |
| 11000–11999 | brute | 347 (34.7%) | 653 | 0 | 2.224 | 11.621 |
| Difference | brute | 3.1 points | 31 | 0 | 0.166 | 0.150 |

To check these figures, run from the workspace root:

```sh
yard slot run -- blood test v0/lib.blood -k "v0 pass marks"
```

All of these seeds have now been seen, so a later check must use others.

**A warning for V0.** Brute is a low floor. On the development seeds the ignore script, which uses no rule, beats it by 21.5 and 22.8 points, so a network could pass the first V0 mark above just by walking on past monsters. Its score should be read against ignore's as well.

A subsequent [V0 imitation baseline](v0-imitation.md) trains a tiny observation-only policy on expert demonstrations from training dungeons and compares it with untrained, ignore, brute and expert on two fresh paired sets. This particular learner falls below both ignore and brute; it does not establish a V0 pass, and the separate held-back combination test remains undone. The experiment changes neither the dungeon nor the pass marks.

A fixed [V0 development ladder](v0-ladder.md) found that richer observable inputs improved the baseline from 208 to 346 wins in 1,000 paired development games, while changes to the demonstration count, model layer and learner-state labeling did not. The richer policy still fell below brute (371) and ignore (599); none of these candidates is recommended for a fresh pass-mark check. The ladder is diagnostic, not a V0 pass, and does not settle the held-back combination mark.

**Short-memory experiment, revised protocol fixed before the revised evaluation.** Compare that unchanged richer learner against a separately retrained linear learner with the same 64 expert training games, initialization generator and seed, three ordered passes and learning rate. Its 98 inputs consist of the 44 richer inputs, 51 one-hot previous-action flags, a missing-previous-action flag, and flags for equality of the current player-visible `View` with the views one and two decisions ago, comparing every field except the turn counter. Missing views produce false equality flags; history starts empty in each game. Training and play use the same feature construction and actual preceding action. There is no action filtering or scripted escape.

Before comparing the variant, count in the richer control's timed-out games the number of decision observations equal to the previous observation and the number equal to the observation two decisions earlier, both excluding the turn counter (counted independently, with missing history excluded). Count the same metrics for variant timeouts. Neither count establishes a loop. Evaluate only the paired test-mode development starts 1000–1999, reporting both learners' wins, deaths, timeouts and repeat counts, paired learner win changes and paired wins against ignore and brute. No fresh or reserved starts, rule changes, pass claim, or V1 work are part of this investigation.

This revision follows an initial evaluation in which equality included the turn counter, making both repeat flags always zero; that variant obtained 413 wins, 275 deaths and 312 timeouts. The revised protocol was chosen to correct that defect after those results were seen, so its development evaluation is not a blind, fresh test. The wider model uses the same initialization generator and seed, but its different width changes the arrangement of initialized weights. Rerun with `yard slot run -- blood test v0/memory.blood --show-output`.

**Visited-room experiment, protocol fixed before evaluation.** Separately retrain the 98-input short-memory learner with eight additional inputs: for each doorway in north, east, south, west order, whether its destination has been visited and whether it leads back to the room from which the current room was first entered. Only visible views and actual actions supply history; it resets each game. Non-exits have neither flag, and the entrance has no first-entry direction. Use the same 64 training games, initialization generator and seed, three ordered passes and learning rate; do not filter actions, search routes or add scripted escape. Leave the 98-input learner unchanged.

Compare paired test-mode development starts 1000–1999 only, with no fresh sets and no starts 20000–21999. Report wins, deaths, timeouts, two-turn returns in timeout games, paired win changes against the short-memory learner, brute and ignore, and a rerun command. Propose a fresh V0 check only if development wins reach brute + 200, or 571 of 1000. This is an exploratory hypothesis test, not a pass claim; it changes no rules or marks and makes no V1 claim. Record a negative result too.

**Ignore-teacher experiment, protocol fixed before evaluation.** Train a separate copy of the 106-input visited-room linear learner on ignore's actions and trajectories in place of the expert's, with the same 64 training-mode starts, initialization, three ordered passes and learning rate. Keep the expert-trained learner unchanged; use no action mask, route search or scripted escape. Labels and features use only visible history and actual actions.

Evaluate only paired test-mode development starts 1000–1999, not 20000–21999 or any fresh set. Report wins, deaths, timeouts and paired win changes against both the expert-trained visited learner and ignore. Also report action agreement with ignore, with numerator and denominator, on ignore's own trajectories and on the learner's trajectories in training-mode starts 600–615. Give a rerun command. At 571 wins or more, read this as the learner fitting a winning behaviour and the teacher being the next thing to change; below 571, the learner or its training is next. This diagnostic is not a V0 candidate or pass claim, changes no rules or marks, and says nothing about V1.

**Ignore-teacher fit diagnostic, protocol fixed before evaluation.** Compare the unchanged `ignore_train` 106-input control, trained for three ordered passes on ignore's 64 training-mode games 0–63, with two separate variants. The first uses the same linear initialization, inputs, labels, online squared-error updates and learning rate 0.01 but takes 30 ordered passes. The second uses the same inputs and examples with three ordered passes, but replaces the linear scores with an eight-unit ReLU hidden layer and 51 linear outputs, with no extra biases; initialize hidden then output weights with the same generator and seed as the control, and use the ladder's online squared-error backpropagation and learning rate. Both select the highest score with the existing tie break. Neither adds an action mask, route search or scripted escape; no existing learner changes.

For each model, first report agreement with ignore on all training decisions (including repeats), then wins, deaths and timeouts on paired test-mode development starts 1000–1999, and agreement with ignore on ignore's and the learner's own trajectories in training-mode starts 600–615, with numerators and denominators and a rerun command. Do not evaluate fresh sets or starts 20000–21999. Low training agreement that rises with more passes points toward fitting; a rise with the hidden layer points toward expressiveness, though changing architecture also changes optimization and initialization. High training agreement with few wins points toward states the training games never showed. An inconclusive result does not prove either cause. This is diagnostic only: no pass claim, rule or mark change, or V1 work.

**Learner-trajectory aggregation, protocol fixed before evaluation.** Round 0 is the unchanged ignore-trained 106-input linear control, with its examples from ignore's training-mode games 0–63. For each of three rounds, play the current learner on training-mode starts 0–63, label every decision with ignore's action using the actual visible history, append those examples in seed and decision order to all earlier examples, and retrain from the same initialization with three ordered passes and learning rate 0.01. Round 3, not the best round, is the candidate. Do not mix teacher actions into learner play, mask actions, search routes, add scripted escape, or change existing learners.

For every round including round 0, report example count and agreement on its training examples, wins, deaths and timeouts on paired test-mode development starts 1000–1999, and agreement with ignore on ignore's and the learner's own trajectories on training-mode starts 600–615, with numerators, denominators and a rerun command. Include repeated decisions. Use no fresh sets or starts 20000–21999. Read the result as follows: 571 or more round 3 wins means unseen states were the main limit; rising own-trajectory agreement with few wins points elsewhere; neither rising points to fit or inputs. This is diagnostic only, not a pass claim; it changes no rule or mark and makes no V1 claim.

**Hybrid tactics diagnostic, protocol fixed before evaluation.** Train a separate 106-input visited linear learner from the expert's training-mode starts 0–63, with the visited initialization generator and seed, three ordered passes and rate 0.01. Map the four directional moves to output 0, continue; map every other action to its existing `choices()` index minus three. Thus Take, including taking the relic, is a learned action, not automatic. The 48 outputs retain the existing order and lowest-index tie break. For continue only, use `explore` on visible history, including its normal relic and salt taking; all other outputs execute the mapped action unchanged. History and previous actual actions reset each game. No expert, hidden state, action mask or tactical rescue is used during play.

On paired test-mode starts 1000–1999 only, compare the hybrid, forced continue using the same routing, ignore and the unchanged expert-trained visited learner. Report wins, deaths, timeouts, hybrid-only and comparator-only wins, tactical action counts and a rerun command. Interpret net gain over forced continue separately from the 571 development reference; record negative results. This is diagnostic only: no fresh or 20000–21999 starts, pass claim, mark change or V1 work.

**Outcome-rescue diagnostic, protocol fixed before evaluation.** On training-mode starts 0–255, run forced continue (`explore`). For each losing game, branch at every decision and try each of the 47 non-continue hybrid outputs once, followed by routing. Record every winning (turn, output), and count losing games, rescuable games and rescues by output. Train on every routing decision from all 256 games: a rescue turn uses its lowest-index rescuing output; all others target continue. Inputs are exactly `visited_inputs` of visible views and actual prior actions, never simulator state. Initialize the 106-by-48 linear weights from the existing visited initializer, use three seed-and-turn ordered online squared-error passes, rate 0.001, and weight each non-continue target 10 versus 1 for continue. The output score tie breaks at the lowest index. No action mask or simulator is used at play time.

On paired test-mode starts 1000–1999, report learner and forced-continue wins, deaths and timeouts, paired gains and losses, and all output prediction counts. Separately enumerate the number of forced-continue test losses saved by a single action: this is a hidden-simulator ceiling, not a player. Record the rerun command and negative results. Positive net versus forced continue is the learned-benefit bar, distinct from 571. No fresh sets, starts 20000–21999, rule or mark changes, pass claim or V1 work.

**Outcome-rescue diagnostic result.** Forced continue lost 34 of the 256 training-mode games; 3 were rescuable by one action. There were 4 winning (start, zero-based decision, action) records: (18, 2, Salt West), (49, 10, Attack), (247, 7, Salt North), and (247, 8, Salt North). Attack had 1 rescue, Salt North 2 and Salt West 1; every other non-continue output had zero. Every recorded rescue, including those found in test losses, was independently replayed from its start and won. These are action-turn pairs, not necessarily distinct games.

On the 1,000 paired test-mode starts, the learner and forced continue each won 599, died 401 times and timed out zero times. Learner-only and routing-only wins were 0 and 0 (net 0). The learner predicted continue 11,898 times and each of the other 47 outputs zero times; continue itself can take items. Of the 401 routing losses, 27 were rescuable by one action followed by routing. This 27 is a **hidden-simulator ceiling**, not a player or a learned result. The learner did not clear the positive-net learned-benefit bar, although its 599 wins exceed the separate 571 reference. The few rescue labels and this single fixed training procedure limit the conclusion; no pass is claimed. The original diagnostic can be rerun at d8d6384 with `yard slot run -- blood run v0.main` (the debug output lists action counts in hybrid output order).

**Expanded outcome-rescue diagnostic, protocol fixed before evaluation.** Repeat the outcome-rescue diagnostic with the same search, visible inputs, 106-by-48 learner, initialization, ordered passes, rate and weights. Change only the training games to training-mode starts 0–999 and 2000–4095, in ascending order. Report training losses, rescuable games and rescue action-turn counts by output; after fitting, report the number of rescue turns on which the model selects any rescuing output, and non-continue prediction counts on other training decisions. Replay every recorded rescue independently. On test-mode starts 1000–1999 report learner and forced-continue wins, deaths and timeouts, paired gains and losses and prediction counts by output, with a rerun command. Positive net over forced continue is the learned-benefit bar, separate from 571; record negative results. No fresh sets, starts 20000–21999, rule or mark changes, pass claim or V1 work.

**Expanded outcome-rescue diagnostic result.** Of 3,096 training games, forced continue lost 433; 57 games had at least one single-action rescue. There were 149 distinct rescue turns. Counting each winning action-turn pair, Take had 2, Wait 4, Attack 13, Salt North 48, Salt East 34, Salt South 46 and Salt West 33; each of the remaining outputs 8–47 had 4. The latter outputs are, in order, the four directional throws, four jar uses, 16 directional jar throws, three thing uses, 12 directional thing throws and Read. Every recorded rescue replayed as a win. On the 149 rescue turns the fitted model selected a rescuing action 0 times, allowing any winning action rather than just the lowest-index target. On all other training decisions it predicted each non-continue output 0 times.

On paired test-mode starts 1000–1999 the learner and forced continue each won 599, died 401 times and timed out zero times. Learner-only gains and forced-continue-only wins were both 0, net 0. The learner predicted continue 11,898 times and each other output 0 times. The unchanged hidden-simulator ceiling is 27 rescuable routing losses, not a learned result. More examples under this fixed procedure did not yield a positive net, nor did the model fit these rescue turns; this does not prove whether another training procedure or inputs could do so. This is not a pass claim. Rerun with `yard slot run -- blood run v0.main`; debug output lists rescue action-turn counts and prediction counts in hybrid output order, and rescue-turn total before hits.

**Balanced outcome-rescue diagnostic, protocol fixed before evaluation.** Repeat the expanded diagnostic on the same training-mode starts 0–999 and 2000–4095, in the same order, and test-mode starts 1000–1999. Keep its search, replay, visible inputs, lowest-index rescue target, 106-by-48 initializer, three ordered online squared-error passes, 0.001 rate and prediction tie break. Before fitting, count rescue turns whose complete 106-component input vector equals that of any non-rescue training decision, and the distinct complete input vectors among rescue turns. Each turn counts once even if it has several rescuing actions. Set the weight of each non-continue target to the number of continue targets divided by the number of rescue targets, with continue weight 1; no other training change. Report this weight, rescue-turn hits accepting any rescuing output, and non-continue predictions by action on other training decisions. On paired test starts report wins, deaths, timeouts, gains and losses against forced continue, prediction counts by action and a rerun command. Positive net over forced continue is the learned-benefit bar, separate from 571; the 27 of 401 hidden-simulator ceiling is not a player. Record negative results and limitations. No fresh sets, starts 20000–21999, rule or mark changes, pass claim or V1 work.

**Balanced outcome-rescue diagnostic result.** The 149 rescue turns had 149 distinct input vectors; 14 of those turns had an input vector exactly equal to at least one non-rescue decision in the same training games. These collisions make those particular identical inputs ambiguous to this policy, but do not show that the remaining inputs are linearly separable. There were 42,165 training decisions: 149 rescue targets and 42,016 continue targets, giving a non-continue weight of 42,016 / 149 = 281.9865771812081. The balanced learner selected a rescuing action on 16 of the 149 rescue turns. On the other 42,016 decisions it predicted Salt West 21,252 times and every other non-continue action zero times.

On test-mode starts 1000–1999, the learner won 58, died 72 times and timed out 870 times; forced continue won 599, died 401 times and timed out zero times. Learner-only gains were 0 and forced-continue-only wins were 541, net −541. The learner predicted continue 2,065 times, Salt West 259,963 times and each of the other 46 actions zero times. The hidden-simulator ceiling remains 27 of 401 routing losses, not a learner result. This balanced weighting improves rescue-turn fit over zero but produces many false positives and does not meet the positive-net bar; it suggests investigating training and its false positives before treating inputs alone as the explanation. It does not establish that this weighting or these inputs are generally sufficient, or that further input improvements are unnecessary. No pass is claimed. Rerun the historical weighted diagnostic at 358219e with `yard slot run -- blood run v0.main`; its debug output lists collision counts, weights and paired results.

**Pickup-as-continuation diagnostic, protocol fixed before evaluation.** Repeat the hybrid's expert training on training-mode starts 0–63 with identical inputs, 48-output initialization, ordering, three passes and learning rate, changing only Take targets to continue. The Take output remains trainable with a zero target and executes normally if predicted; continue uses unchanged `explore`, including its pickups. Use no mask or rescue. Count raw expert labels and fitted predictions by action on the training decisions, including attacks and item use, to distinguish absent demonstrations from absent predictions.

On paired test-mode starts 1000–1999 only, report wins, deaths, timeouts, prediction counts and paired wins gained and lost against the unchanged hybrid and forced continue, with a rerun command. Interpret positive net wins over forced continue separately from the 571 development reference: matching routing's 599 wins is not a learned benefit. Record negative results. No fresh sets or starts 20000–21999, rule or mark changes, pass claim or V1 work are included.

**Pickup-as-continuation diagnostic result.** On 1,000 paired development starts the variant won 599, died 401 times and had no timeouts. The unchanged hybrid won 495, died 312 times and timed out 193 times; forced continue won 599, died 401 times and had no timeouts. Variant-only versus hybrid-only wins were 104–0 (net +104), and variant-only versus forced-continue-only wins were 0–0 (net 0). The variant exceeds 571 but does not demonstrate a learned benefit over routing. It predicted continue 11,898 times and every other output zero times; continue can itself execute Take.

The 1,224 expert training decisions, in `choices()` order, had these nonzero raw labels: North 270, East 247, South 266, West 239, Take 164; Salt North/East/South/West 2/1/2/2; Throw South 1; Use Water jar 1; Throw Water jar North 5; Throw Fire jar North/East/West 3/2/3; Throw Lightning jar North 5; Use Meat 2, Use Potion 7; Throw Meat South 1 and Throw Potion West 1. All remaining labels, including Attack, were zero. On those same training decisions the fitted model predicted continue 1,224 times and every other output zero times: the item-use demonstrations were present but produced no item-use predictions. This single procedure does not rule out other learned tactics. Rerun with `yard slot run -- blood test v0/pickup_continuation.blood --show-output`.

**Expert action-family diagnostic, protocol fixed before evaluation.** On paired test-mode development starts 1000–1999 with the normal 300-turn limit, compare forced continue (`explore`), full expert, and the expert with each of attack, salt, all throwing (metal, jars and things), item use (jars and things), or waiting removed in turn. Also remove every non-movement expert action except Take, retaining expert movement and pickups. When a proposed action is removed, execute `explore` on the complete actual visible history, even if that fallback itself belongs to a removed family; this is a substitution experiment, not a guarantee that the executed action is absent. The expert receives each real view, and after any substitution its last action is set to the action actually executed and its interrupted plan is discarded before the next view. All variants use the same starting numbers and turn limit. Report wins, deaths, timeouts and paired gains and losses against both baselines for every variant; removals can interact, so their effects need not add up. Test the no-removal run against the unchanged expert. Choose one learning target based on the results and give an opt-in rerun command. This is diagnostic only: no fresh sets or starts 20000–21999, player, game or mark changes, pass claim or V1 work.

**Salt-advice teacher diagnostic, protocol fixed before evaluation.** On paired test-mode starts 1000–1999 with the normal 300-turn limit compare forced continue (`explore`) with a teacher that follows the unchanged expert only for Salt North, East, South or West and otherwise routes on the actual visible history. Set the expert's previous action to the actual action and discard an interrupted plan as in the jar-throw protocol. Report wins, deaths, timeouts, paired gains and losses, actual salt picked up, and salt actually laid by direction; zero laid is a fault. Only if the teacher has positive net wins, collect teacher-check play on training-mode starts 0–999 and 2000–4095 and train linear and 128-ReLU learners with five outputs (continue and the four salt directions), otherwise as in the jar-teacher learner protocol. Report matched laid turns, false lays and paired results, or why no learner was trained. Record an opt-in rerun command. No fresh sets, starts 20000–21999, rule or mark changes, pass claim or V1 work.

**Salt-advice teacher diagnostic result.** On the 1,000 paired test starts, forced continue won 599, died 401 times and timed out zero times; the salt-advice teacher won 598, died 402 times and timed out zero times. Teacher-only wins were 1 and route-only wins were 2, net −1. Forced continue picked up 1,644 salt portions and laid none; the teacher picked up 1,651 and actually laid 11 north, 6 east, 10 south and 6 west. These counts measure inventory changes, not merely proposed actions. The teacher did not have positive net wins, so the protocol did not train either learner; this says nothing conclusive about whether a learner could learn salt use or whether another intervention could help. No pass is claimed. Rerun with `yard slot run -- blood run v0.measure_salt_teacher`; rows are route then teacher, with pickups and laid counts in north/east/south/west order, followed by paired gains and losses.

**Jar-throw teacher and learner diagnostic, protocol fixed before evaluation.** On test-mode starts 1000–1999 with the normal 300-turn limit, compare forced continue (`explore`) against a teacher-check player. At every real view consult the unchanged expert, execute its advice only when it is a directional jar throw, and otherwise execute `explore` on the actual visible history. Set the expert's previous action to the actual action and discard any interrupted plan before the next view. Report wins, deaths, timeouts, paired gains and losses against forced continue, and counts for all 16 jar throws in `choices()` order.

Only if the teacher has positive net wins over forced continue, collect the same teacher-check play on training-mode starts 0–999 and 2000–4095. Train linear and 128-ReLU policies with 17 outputs: continue followed by those jar throws in `choices()` order. Use the stable outcome-rescue diagnostic's visible inputs, seed-12345 initializer, three ordered interleaved balanced online squared-error passes, rate 0.001, and lowest-index tie break; interleave throw examples cycling in original order after each continue example. Report throw turns matched and false throws on other decisions, plus paired test results. Otherwise record why no learner was trained. Positive net over forced continue, not 571, is the bar. Record negative results and an opt-in rerun command; no fresh sets, starts 20000–21999, rule or mark changes, pass claim or V1 work.

**Jar-pickup rerun, protocol fixed before evaluation.** On paired test-mode starts 1000–1999 with the 300-turn limit, compare forced continue, pickup only, and teacher check. Pickup only follows `explore` except that it takes when a jar is visible, the relic is not here, and fewer than three items total are carried. This fixed rule is independent of expert advice; the game's Take priority and unchanged routing still apply. Teacher check uses the unchanged expert's directional jar throw when advised and pickup only otherwise; after substitution discard the interrupted expert plan and set its previous action to the action actually taken. Report wins, deaths, timeouts, paired gains and losses for each comparison, actual jars picked up and all 16 throws in `choices()` order. Zero pickups is a fault, not a result. Only if the teacher gains net wins over both controls, use the preceding jar-teacher learner protocol with the same pickup rule in play. Otherwise do not train. No fresh sets, starts 20000–21999, rule or mark changes, pass claim or V1 work.

**Reserved-slot jar-pickup diagnostic, protocol fixed before evaluation.** Repeat the jar-pickup rerun on paired test-mode starts 1000–1999, with the 300-turn limit and the same three players, measurements and teacher plan handling. Change only the diagnostic pickup players: when carrying three or more items, take only a relic, never salt or a jar; otherwise retain the previous pickup rule. For routing when salt is suppressed, run unchanged `explore` on a copy of the history with only the current salt presence hidden. Report wins, deaths, timeouts, paired gains and losses for every comparison, actual jar pickups and all 16 throws in `choices()` order. If pickup-only timeouts remain, report a repeating state for at least one. Only if the teacher has positive net wins over both controls, train and report learners as in the jar-teacher learner protocol using this pickup rule; otherwise record why not. No fresh sets, starts 20000–21999, rule or mark changes, pass claim or V1 work.

**Reserved-slot jar-pickup diagnostic result.** On the 1,000 paired starts, forced continue won 599, died 401 times and timed out 0 times; pickup only won 599, died 401 times and timed out 0 times; teacher check won 600, died 400 times and timed out 0 times. They picked up 0, 1,157 and 1,161 jars respectively. Row-only wins / comparator-only wins were pickup versus forced continue 3 / 3 (net 0), teacher versus forced continue 4 / 3 (net +1), and teacher versus pickup 1 / 0 (net +1). Thus no pickup-only timeout remains to inspect. Forced continue and pickup only threw no jars. The teacher's 16 throw counts in Oil, Water, Fire, Lightning order, north/east/south/west within each, were 1/0/1/0, 1/0/0/0, 2/0/3/0 and 1/0/0/0.

The teacher met both positive-net prerequisites. Its training-mode trajectories contained 44,014 continue and 50 throw decisions. The linear and 128-ReLU learners both remained finite and matched all 50 throw decisions on those trajectories; they falsely predicted throws on 6,730 and 2,735 continue decisions respectively. On paired test starts, linear won 324, died 120 times and timed out 556 times; its gains / losses were 0 / 275 against both forced continue and pickup only. ReLU won 532, died 353 times and timed out 115 times; its gains / losses were 3 / 70 against forced continue and 1 / 68 against pickup only. The results show no learned net improvement under this fixed training procedure, not that throws cannot be learned. The teacher's one-game net advantage is also small and limited to this development set. No pass is claimed.

Rerun the paired teacher measurement with `yard slot run -- blood run v0.measure_jar_pickup` and the conditional learner measurement with `yard slot run -- blood run v0.measure_jar_learners`. The latter prints training counts, finite status, matched and false throws, test totals, paired results against forced continue then pickup, and all 17 prediction counts. Both learners have 17 outputs, use actual-action histories and the reserved-slot pickup rule for continue; their initial weights are the first 17 outputs of the existing seed-12345 capacity initializer.

**Jar-pickup rerun result.** The earlier zero-throw run was not a test of the idea: `explore` picks up only the relic and salt, so the teacher never carried a jar to throw. With the fixed protocol above, the paired results were:

| Player | Wins | Deaths | Timeouts | Jars picked up | Gains / losses vs forced continue | Gains / losses vs pickup only |
|---|---:|---:|---:|---:|---:|---:|
| Forced continue | 599 | 401 | 0 | 0 | 0 / 0 | 165 / 0 |
| Pickup only | 434 | 231 | 335 | 1157 | 0 / 165 | 0 / 0 |
| Teacher check | 434 | 232 | 334 | 1161 | 0 / 165 | 0 / 0 |

Pickup only threw no jars. Teacher throws in north/east/south/west order were Oil 1/0/1/0, Water 1/0/0/0, Fire 2/0/3/0 and Lightning 1/0/0/0. Against each other the teacher and pickup-only player each had zero unique wins, net zero; against forced continue both lost 165 net wins. The unchanged `Take` priority can pick up something before a jar, and the unchanged route can keep trying to take salt despite the extra inventory; these interactions limit what this fixed pickup experiment says about jar use generally. Since the teacher did not improve net wins over either control, no learner was trained; this does not show whether one could learn throws. This diagnostic is not a pass claim. The original measurement used the earlier version of `v0.measure_jar_pickup`; the current command runs the reserved-slot diagnostic instead.

**Jar-throw teacher and learner diagnostic result.** On the 1,000 paired test-mode starts, both teacher check and forced continue won 599, died 401 times and timed out zero times. Teacher-only gains and forced-continue-only wins were both 0 (net 0). All 16 jar-throw counts were zero: Oil North/East/South/West 0/0/0/0, Water 0/0/0/0, Fire 0/0/0/0, and Lightning 0/0/0/0. The teacher check therefore followed the route throughout these games; it did not demonstrate a benefit from jar throws. Because the specified positive-net prerequisite was not met, no learner was trained. This result does not establish that jar throws cannot help under another policy or that a learner cannot learn them; expert plans and routing can interact. It is not a pass claim. Rerun the opt-in measurement with `yard slot run -- blood run v0.measure_jar_teacher`; the output lists both totals, gains and losses, then zero-based throw indices and counts in `choices()` order.

**Expert action-family diagnostic result.** On the 1,000 paired starts, gains and losses count wins unique to the row and to the comparator respectively:

| Policy | Wins | Deaths | Timeouts | Gains / losses vs continue | Gains / losses vs expert |
|---|---:|---:|---:|---:|---:|
| Forced continue | 599 | 401 | 0 | 0 / 0 | 1 / 367 |
| Full expert | 965 | 35 | 0 | 367 / 1 | 0 / 0 |
| Replace attack | 963 | 36 | 1 | 366 / 2 | 1 / 3 |
| Replace salt | 729 | 41 | 230 | 252 / 122 | 0 / 236 |
| Replace throwing | 587 | 65 | 348 | 173 / 185 | 0 / 378 |
| Replace item use | 843 | 110 | 47 | 284 / 40 | 1 / 123 |
| Replace waiting | 954 | 46 | 0 | 358 / 3 | 0 / 11 |
| Movement and Take only | 469 | 112 | 419 | 116 / 246 | 0 / 496 |

Replacing throwing and salt has the largest individual effects against full expert, followed by item use; attack and waiting have much smaller effects here. The large timeout counts show that the particular route fallback and repeated interruptions can also derail the expert's plan; these are not clean estimates of the value of never executing an action family, and the effects are not additive. The movement-and-Take variant does worse than routing despite retaining expert movement, consistent with expert tactics and planning working together. A concrete next learning target is deciding when and where to throw a jar, evaluated as a learned policy rather than assuming these substitutions prove it can be learned. These are development-set observations, not a pass or evidence of generalization.

Rerun with `yard slot run -- blood run families.main` (without `--release`, which strips debug output). Rows are printed in the table order, each with its index, totals, gains and losses versus continue, then gains and losses versus expert. The expensive measurement is opt-in; `yard slot run -- blood test v0/expert_families.blood` checks no-removal parity and the family definitions separately.

**Expert-opening diagnostic, protocol fixed before evaluation.** On paired test-mode development starts 1000–1999, compare unchanged forced continue with expert for the first 1, 4, or 8 actual decisions followed by forced continue, and full expert. Keep the same game and normal turn limit at handoff; routing sees the real complete visible history, including the effects of all prior actions. Stop at terminal even during the opening. No future outcome determines when to hand off. Report wins, deaths, timeouts, paired gains and losses versus routing, and gains at 8 that are not gains at 1; provide a changed-outcome paired trace if available and a rerun command. The 8-decision opening is primary: net gain above 27 shows more headroom than the single-change hidden-simulator ceiling, not that a learner can attain it. This is diagnostic only: no fresh sets or starts 20000–21999, player, game or mark changes, pass claim, or V1 work.

**Expert-opening diagnostic result.** On the 1,000 paired starts, the outcomes and paired win changes against forced continue were:

| Policy | Wins | Deaths | Timeouts | Gains | Losses | Net |
|---|---:|---:|---:|---:|---:|---:|
| Forced continue | 599 | 401 | 0 | — | — | — |
| Expert 1, then continue | 600 | 400 | 0 | 27 | 26 | +1 |
| Expert 4, then continue | 507 | 390 | 103 | 91 | 183 | −92 |
| Expert 8, then continue | 445 | 314 | 241 | 108 | 262 | −154 |
| Full expert | 965 | 35 | 0 | 367 | 1 | +366 |

Of the 108 gains at 8, 94 were not gains at 1. The primary net of −154 does not exceed 27; the 108 gross gains do not establish net headroom above the single-change ceiling. Routing after an expert opening can also lose games routing alone wins, often by timing out. This development comparison does not show what a learner can attain or claim a pass.

For a concrete changed outcome, start 1000 wins under routing in 18 decisions: North, Take, East, East, North, Take, North, South, East, East, Take, South, Take, North, West, South, West, South. With 8 expert decisions it dies in 13: North, Take, Salt South, South, East, East, North, North, then routing chooses Take, North, South, East, East. Both traces start from the same test dungeon; the handoff is after the second North at decision 8, not a reset.

Rerun with `yard slot run -- blood run opening.main` (without `--release`, which strips debug output). The output shows the first changed 8-decision pair, totals in routing/1/4/8/full order, gains and losses in 1/4/8/full order, and the count of new 8-decision gains. The full-expert run uses an opening limit of 1000, above the game's 300-turn limit. The expensive measurement is opt-in; `blood test opening/main.blood` checks the handoff separately.

**Stable outcome-rescue diagnostic, protocol fixed before evaluation.** Use the expanded diagnostic's same training-mode starts 0–999 and 2000–4095, search, replay, visible inputs, lowest-index rescue labels and test-mode starts 1000–1999. Compare the 106-by-48 linear learner and the 106-128-48 ReLU learner, both initialized with seed 12345 as in [the capacity diagnostic](v0-hybrid-capacity.md). Use three ordered online squared-error passes at rate 0.001, without per-example weights. In each pass take every continue example once in original order; interleave one rescue example after each continue, cycling rescue examples in original order from the beginning of the pass until the counts match. Keep the lowest-index prediction tie break, routing and no action mask or simulator at play time. Stop and report any nonfinite score or weight for each model.

For each model report rescue turns selecting any rescuing action, non-continue predictions by action on other training decisions, and on paired test starts wins, deaths, timeouts, gains and losses against forced continue, with a rerun command. Positive net over forced continue is the learned-benefit bar, separate from 571; the hidden-simulator ceiling is 27 of 401 routing losses. Record negative results. No fresh sets, starts 20000–21999, rule or mark changes, pass claim or V1 work.

**Stable outcome-rescue diagnostic result.** Both models completed without a detected nonfinite training score or updated weight. The linear model selected a rescuing action on 80 of 149 rescue turns; the 128-unit ReLU model did so on 142. On the other 42,016 training decisions, non-continue prediction counts were:

| Model | Attack | Salt North | Salt East | Salt South | Salt West | All other non-continue outputs |
|---|---:|---:|---:|---:|---:|---:|
| Linear | 15 | 1,334 | 707 | 1,007 | 180 | 0 |
| 128 ReLU | 36 | 893 | 503 | 784 | 295 | 0 |

On test starts, forced continue won 599, died 401 times and timed out 0 times. The linear learner won 368, died 94 times and timed out 538 times, with 3 paired gains and 234 losses (net −231). The ReLU learner won 490, died 222 times and timed out 288 times, with 0 gains and 109 losses (net −109). Neither met the positive-net bar. Better rescue-turn fit did not avoid false positives or carry to useful test-game gains under this protocol; these two fixed models and this schedule do not establish that stable training or the inputs can never succeed. The 27 of 401 hidden-simulator ceiling is not a player. No pass is claimed.

Rerun with `yard slot run -- blood run v0.main` (not `--release`, which strips debug output). It prints each model's width and finite flag, rescue-turn denominator and hits, non-continue counts in hybrid output order, then paired outcomes, gains, losses and test prediction counts. The large diagnostic is not a default test.

**Hybrid capacity diagnostic, protocol fixed before evaluation.** A separate CPU-only diagnostic compares the original hybrid's 106 inputs, 48-label mapping, routing and expert demonstrations from training starts 0–63, in their original order, for three ordered online squared-error passes at rate 0.01. Compare a bias-free linear model with bias-free 8- and 128-unit ReLU hidden models. Use initialization seeds 12345, 23456 and 34567 for each architecture, the visited generator and linear scale for linear weights, and uniform fan-in-scaled initialization in each hidden model layer (bounds ±sqrt(3/fan-in)). Report the actual parameter counts and any nonfinite failures. No action masks or tactical overrides are allowed. On paired test-mode development starts 1000–1999 only, report per-seed outcomes, paired gains and losses against forced continue, and prediction counts by action; report training agreement separately for continue, Take and other tactics with denominators. Compare all seeds without selecting a best one. No fresh evaluation, rule changes or pass claims; the protocol, results and rerun command are recorded in a [separate page](v0-hybrid-capacity.md).

**Hybrid tactics diagnostic result.** On the 1,000 paired development starts, the hybrid won 495, died 312 times and timed out 193 times. Forced continue and ignore each won 599, died 401 times and never timed out; the unchanged expert-trained visited learner won 410, died 312 times and timed out 278 times. Hybrid-only versus forced-continue-only wins were 0–104 (net −104); the same comparison against ignore was 0–104. Against the visited learner they were 220–135 (net +85).

The hybrid made 15,729 continue predictions and 50,668 Take predictions; every other tactical label, including Attack and all item-use labels, was predicted zero times. Continue may itself execute Take as part of ignore routing, so those are prediction counts, not counts of all executed Takes. This run does not demonstrate a tactical win gain over routing, nor does it reach 571; the two comparisons answer different questions. Its one training procedure and development set do not rule out other learned tactics. The 48-output model initializes from the first 5,088 weights of the unchanged visited initializer, so its output width changes the model relative to the 51-output control. Rerun with `yard slot run -- blood test v0/hybrid.blood --show-output`.

**Learner-trajectory aggregation result.** The fixed protocol gave the following results. Training examples include the original demonstrations and every decision collected in earlier learner rounds; agreement denominators include repeated decisions.

| Round | Examples | Training agreement | Wins | Deaths | Timeouts | Ignore-trajectory agreement | Own-trajectory agreement |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 | 799 | 713/799 | 218 | 539 | 243 | 200/233 | 408/2228 |
| 1 | 8221 | 7788/8221 | 205 | 202 | 593 | 172/233 | 1833/3925 |
| 2 | 19237 | 15933/19237 | 154 | 542 | 304 | 198/233 | 1378/2795 |
| 3 | 26129 | 19801/26129 | 163 | 234 | 603 | 166/233 | 1827/4211 |

Round 3's own-trajectory agreement rose from about 18% to 43% relative to round 0, but wins fell from 218 to 163, below 571. Under the predeclared reading, improved agreement with few wins points elsewhere than unseen states as the sole limit. The changing trajectories and denominators, and this single fixed training procedure, limit the conclusion; they do not establish a general cause or a pass. Rerun with `yard slot run -- blood test v0/aggregation.blood --show-output`.

**Ignore-teacher fit diagnostic result.** The fixed protocol produced the following counts; training agreement is on the 799 actual decisions from the 64 demonstration games. Each trajectory denominator includes repeated decisions.

| Model | Training agreement | Wins | Deaths | Timeouts | Ignore-trajectory agreement | Own-trajectory agreement |
|---|---:|---:|---:|---:|---:|---:|
| Unchanged control, 3 passes | 713/799 | 218 | 539 | 243 | 200/233 | 408/2228 |
| Linear, 30 passes | 729/799 | 234 | 522 | 244 | 205/233 | 230/2513 |
| 8-unit hidden layer, 3 passes | 427/799 | 65 | 108 | 827 | 122/233 | 619/4511 |

The modest training-agreement rise with more passes points to some fitting limitation, not a demonstration that the linear model can perfectly express the labels. The hidden model fits worse under this fixed training budget, so it does not establish an expressiveness advantage; its different initialization and optimization also limit the comparison. The control and longer-pass learner already agree on roughly nine tenths of training decisions yet win relatively few games, consistent with exposure to states absent from demonstrations; their much lower agreement on their own trajectories further motivates investigating distribution shift. These observations do not prove the cause or settle the model-versus-training choice in general. Rerun with `yard slot run -- blood test v0/ignore_fit.blood --show-output`.

**Ignore-teacher result.** On the 1,000 paired development starts, the ignore-trained learner won 218, died 539 times and timed out 243 times. The expert-trained visited control reproduced 410 wins, 312 deaths and 278 timeouts; ignore won 599 and died 401 times, with no timeouts. The ignore-trained learner alone won on 83 starts and the expert-trained control alone on 275 (net −192); against ignore the corresponding counts were 20 and 401 (net −381).

On training-mode starts 600–615, the learner agreed with ignore on 200 of 233 decisions on ignore's trajectories, and on 408 of 2,228 decisions on its own trajectories. Each denominator counts every decision, including repeated observations. At 218 wins, below the predeclared 571 threshold, the learner or its training is next to investigate. This one training run does not distinguish limited expressiveness from failure to fit, and the agreement figures are not an independent V0 pass. Rerun with `yard slot run -- blood test v0/ignore_teacher.blood --show-output`.

**Visited-room result.** On the 1,000 development starts the visited-room learner won 410, died 312 times and timed out 278 times; the unchanged short-memory control reproduced 428 wins, 286 deaths and 286 timeouts. In timeout games their two-turn returns were 50,234 and 42,475 respectively. Brute won 371 and died 629 times; ignore won 599 and died 401 times. Neither timed out, so their timeout-game two-turn return counts are zero. These returns count equal decision observations excluding the clock, not necessarily actual loops, and the timeout populations differ.

The new learner won on 39 starts where the short-memory control did not, and the control alone won on 57, a net loss of 18 wins. Against brute the corresponding counts were 189–150 (net +39), and against ignore 93–282 (net −189). The 410 wins fall short of the predeclared 571 threshold, so this result does not propose a fresh V0 check. This one retrained model does not isolate the effect of room information from its changed initialization width and does not establish whether room memory generally helps. No pass is claimed. Rerun with `yard slot run -- blood test v0/visited.blood --show-output`.

**Revised short-memory result.** The unchanged richer control reproduced 346 wins, 251 deaths and 403 timeouts; the memory variant had 428 wins, 286 deaths and 286 timeouts. In timeout games, the control had 5,872 unchanged decision observations and 115,093 two-turn returns; the variant had 29,184 and 42,475 respectively. These count observations, not distinct games, and overlap is allowed. Equal views need not mean a repeated state or loop, and differing timeout populations prevent a direct per-game comparison.

The variant won where the control lost on 186 starts, and the control won where the variant lost on 104, a net gain of 82 wins. Against ignore the control's learner-only and ignore-only wins were 88–341, and the variant's were 96–267. Against brute the respective pairs were 167–192 and 195–138. Ignore had 599 wins and brute 371. This single development comparison suggests that this particular memory variant reduces timeouts; it does not isolate the contributions of the action and equality inputs or establish that memory generally helps. The development set is not a fresh pass-mark check, and the held-back combination mark remains open.

## Order of work

1. The game, both scripts and the plain view. Check the testbed pass marks. ([Checked: all pass](#step-1-check).)
2. V0: train the tiny network.
3. V1: add jobs and clues, and check the testbed marks again.
4. V1: run every player and write up the result.
5. Next: a prisoner to question, who may lie.

Each step stops if its pass marks fail, and we fix the design before going on.

## Still open

- Which small language model to start from.
- How many training games each player gets. V0 will show what is practical.
- Whether 14 rules are too many to discover in a 300-turn game.
