# Hidden-bid duel experiment (P-24742)

This disposable, headless experiment is separate from the first dungeon. It asks whether a second scripted opponent can act without seeing the first bid, regardless of submission order. It is not a training or shared-game harness.

## Rules and replay

A duel has two players, 0 and 1. Each submits one unsigned integer bid. A higher bid scores 2 points and the loser scores 0; equal bids score 1 point each. Until both have submitted, a player's view contains only their own bid, no opponent bid, and zero scores. The second submission reveals both bids and scores at once. The referee ignores a repeated submission or a player other than 0 or 1. A fresh `duel.start()` begins each duel.

The referee keeps the `duel.State` private and gives an opponent only `duel.view(state, player)` for player 0 or 1. This is an in-process interface convention, not a security boundary against a caller handed the referee state. The rules package declares `caps: []`; the batch runner is the separate host-facing package.

The ordered `duel.Input` records are sufficient to replay: start a fresh state, apply `duel.submit` to each input in order, and capture the state and both views after each input. No opponent scripts, clock, or random source are needed. The replay test compares every state, both views, and their scores to a recorded literal trace, including a rejected duplicate. Keep records private until reveal: an input contains the bid itself.

## Scripted batch

With Blood v0.0.28 from the repository root:

```sh
blood run duel_batch.main -- --trace
blood run duel_batch.main
```

The first script bids 2, 3, then 4; the second always bids 3. The second script submits first in the middle duel. Each submission counts as a turn. With tracing off, the complete output is:

```text
duels=3 turns=6 scores=3:3
```

With tracing on, the first duel is:

```text
turn 1: next player1=View { own: Option.None, opponent: Option.None, complete: false, own_score: 0, opponent_score: 0 }
turn 2: player0=View { own: Option.Some { value: 2 }, opponent: Option.Some { value: 3 }, complete: true, own_score: 0, opponent_score: 2 } player1=View { own: Option.Some { value: 3 }, opponent: Option.Some { value: 2 }, complete: true, own_score: 2, opponent_score: 0 }
recorded: Input { player: 0, bid: 2 } then Input { player: 1, bid: 3 }
```

The trace shows only the pending player's view before reveal; it prints both views and recorded bids after reveal. The remaining duels tie and then give player 0 a win, producing the same summary as the untraced run.
