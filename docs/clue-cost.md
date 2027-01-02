# Clue test cost experiment

This disposable experiment is separate from the existing game and clue-trust packages; it does not change their rules or pass marks. The following rules, policies, scenario weights and cost sweep were fixed before examining outcomes.

There are two equally weighted stretches: the adventurer starts with 4 or 8 health. Independently, the salt clue is true or false. The only clue says salt protects against the ghost. Initially truth is hidden. The player may test once before committing; testing costs k health, consumes a turn, and reveals whether the clue is true. Death at zero health is immediate. Testing at zero cost still takes a turn. No test is possible after committing.

On the stretch, salt commits to trusting the clue: if true it blocks the ghost and the player can exit safely on the next turn; if false the player dies immediately. Attacking commits to fighting: three attacks defeat the ghost, which deals two health after each attack, including the defeating attack. A surviving fighter can exit on the next turn. Death is terminal, as is exiting after a successful commitment. No other actions are needed. State and action replay are diagnostic; policies receive only their own view, including any test result, never hidden truth or the scenario's initial health separately.

The observation-only trust policy salts then exits; ignore attacks until the ghost is defeated then exits; check tests, salts on a true result and otherwise attacks until the ghost is defeated, then exits. The policies do not adapt to the observed results of the sweep. Enumerate the four distinct health/truth scenarios once for each integer k beginning at zero; stop after the first k at which checking is not strictly better in win rate than both alternatives at any of the requested false-clue shares. For false share p, each true scenario has weight (1-p)/2 and each false scenario p/2. A break-even cost is the greatest swept integer k for which check strictly beats both alternatives; ties do not count. This definition also reports when no such cost exists.

An inapplicable action leaves the state unchanged, including the turn count; a test after committing or a second test is inapplicable. Once terminal, all actions leave the state unchanged. The observation shows current health, turns, any test finding, commitment, whether salt blocked the ghost, ghost presence and outcome. It does not show truth until a test or the observed consequence of salt reveals it.

## Results

Each cell is outcome, final health, turns. These are the complete distinct scenarios, not repeated samples. The policies and rules above were fixed before these outcomes were examined.

| k | Starting health | Clue | Trust | Check | Ignore |
|---:|---:|---|---|---|---|
| 0 | 4 | true | win, 4, 2 | win, 4, 3 | loss, 0, 2 |
| 0 | 8 | true | win, 8, 2 | win, 8, 3 | win, 2, 4 |
| 0 | 4 | false | loss, 0, 1 | loss, 0, 3 | loss, 0, 2 |
| 0 | 8 | false | loss, 0, 1 | win, 2, 5 | win, 2, 4 |
| 1 | 4 | true | win, 4, 2 | win, 3, 3 | loss, 0, 2 |
| 1 | 8 | true | win, 8, 2 | win, 7, 3 | win, 2, 4 |
| 1 | 4 | false | loss, 0, 1 | loss, 0, 3 | loss, 0, 2 |
| 1 | 8 | false | loss, 0, 1 | win, 1, 5 | win, 2, 4 |
| 2 | 4 | true | win, 4, 2 | win, 2, 3 | loss, 0, 2 |
| 2 | 8 | true | win, 8, 2 | win, 6, 3 | win, 2, 4 |
| 2 | 4 | false | loss, 0, 1 | loss, 0, 2 | loss, 0, 2 |
| 2 | 8 | false | loss, 0, 1 | loss, 0, 4 | win, 2, 4 |

Exact win rates, with the above weights:

| False share | Trust, any k | Ignore, any k | Check, k=0 | Check, k=1 | Check, k=2 | Break-even k |
|---:|---:|---:|---:|---:|---:|---|
| 0 | 1 | 1/2 | 1 | 1 | 1 | none |
| 1/4 | 3/4 | 1/2 | 7/8 | 7/8 | 3/4 | 1 |
| 1/2 | 1/2 | 1/2 | 3/4 | 3/4 | 1/2 | 1 |
| 1 | 0 | 1/2 | 1/2 | 1/2 | 0 | none |

At k=2, checking no longer strictly beats both alternatives at any requested share, so the prescribed sweep stops. The two intermediate shares have a winning region at k=0 and 1. At share 0 checking ties trust, and at share 1 it ties ignore even when free.

By construction trust wins exactly on true clues, ignore wins exactly with 8 starting health, and fighting requires more than six health. Testing can only reduce health, so increasing k cannot turn a checked loss into a win; it cannot restore a winning region beyond the stopping point. Testing is perfect and its price is paid even for true clues. These results describe only these chosen stretches and policies, not a general estimate of the value of investigating clues. No game pass mark changes.

The `cost literal scenario results` test asserts every table cell; `cost view isolation and action replay` checks hidden truth and deterministic replay. Run both with `yard slot run -- blood test -k "cost "`.
