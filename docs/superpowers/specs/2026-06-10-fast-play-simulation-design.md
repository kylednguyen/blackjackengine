# Fast Play Simulation — Design

Date: 2026-06-10

## Goal

Add a "Fast Play" feature: a sandboxed simulator that lets the user set a
starting balance, a flat bet, and a number of rounds, then instantly plays
out that many rounds of blackjack using basic strategy and shows the
resulting bankroll trajectory as a line graph. This is separate from the
interactive Hit/Stand/Double table and never affects the live `balance`/`bet`
state.

## Scope

In scope:
- "Fast Play" trigger button in `BottomBar`
- Modal/overlay with editable starting balance, bet, and rounds inputs
- Basic-strategy auto-play simulation engine, including pair splitting
  (one re-split max), doubling, dealer hits-soft-17, blackjack pays 3:2
- 6-deck shoe with a randomly placed cut card in the last ~25% of the shoe,
  reshuffling between rounds once the cut card is reached
- Bankroll-over-rounds line chart (recharts) plus summary stats
- Simulation runs in a Web Worker so the UI never blocks
- Validation for invalid inputs (non-positive balance/bet/rounds, bet >
  balance, round cap)

Out of scope (explicitly):
- Syncing simulation results back to the live sidebar balance/bet
  (sandboxed only)
- Insurance side bets, surrender, re-splitting beyond one extra split
- Persisting/comparing multiple simulation runs (re-running replaces results)
- Card-by-card animation of simulated rounds

## UI: Fast Play Modal

- A "Fast Play" button is added to `BottomBar`, opening a modal overlay.
- Modal styling matches the existing flat dark palette: `#181818` panel on a
  dark backdrop over `#1d1d1d`, red (`#ef4444`/`red-600`) accent for the Run
  button, Framer Motion fade/scale-in consistent with other components.
- Inputs:
  - **Starting Balance** — editable number input, default `1000`.
  - **Bet per round** — editable number input, default `25`.
  - **Rounds to simulate** — editable number input, default `100`, capped at
    `100000`.
- **Run** button is disabled when:
  - `simBalance <= 0`
  - `simBet <= 0`
  - `simBet > simBalance`
  - `simRounds <= 0` or `simRounds > 100000`
  - Inline helper text explains which condition failed.
- On Run, the modal posts `{ startingBalance, bet, rounds }` to a Web Worker
  and shows a loading state until results return.
- **Results area** (shown after a run completes):
  - `BankrollChart`: recharts `LineChart`, single `Line` (bankroll vs round
    index), dashed reference line at the starting balance, dark-palette axes
    and gridlines, red line stroke.
  - Stats row: Final Balance, Net P/L (red if negative, default white if
    non-negative — no green, per the red-only-accent rule), Rounds Played,
    and Wins/Losses/Pushes/Blackjacks breakdown.
- Closing the modal discards results; re-running replaces them. No history of
  past runs is kept.
- The modal is fully self-contained (only needs open/close state from
  `page.tsx`), since it is sandboxed from the live game state.

## Simulation Engine

### Shoe model

- 6-deck shoe (312 cards), shuffled at the start of a simulation run.
- A cut card is placed at a random position in the last ~25% of the shoe
  (between 75% and 90% dealt).
- After a round completes, if the number of remaining cards is below the cut
  card position, the shoe is reshuffled before the next round.

### Per-round flow

1. Deal 2 cards to the player and 2 to the dealer (one up, one down) from the
   shoe.
2. **Dealer peek**: if the dealer's up card is an Ace or 10-value card, check
   for dealer blackjack.
   - If the dealer has blackjack: a player blackjack pushes (bet returned),
     and any other player hand loses immediately.
3. **Player turn (basic strategy)**: using lookup tables keyed on the
   player's hand vs. the dealer's up card, the engine chooses Hit, Stand,
   Double, or Split:
   - **Pair table** (used only on the initial two cards when they form a
     pair): may indicate Split, Hit, Stand, or Double.
     - On Split: an additional bet equal to the original bet is placed
       (total wager for the round increases by one bet per split). If the
       remaining balance can't cover the extra bet, the engine does not
       split and instead plays the pair via the hard/soft total tables.
     - **Aces**: each split-ace hand receives exactly one card and then
       stands (no further hits, standard rule).
     - Non-ace split hands are played independently using the hard/soft
       total tables (hit/stand/double allowed).
     - **One re-split max**: if a non-ace split hand is dealt another
       matching pair, it may split once more (up to 3 hands total). A
       further matching pair after that is played as a hard total instead
       of split again.
   - **Hard total table** and **soft total table** (Ace-containing hands):
     used for all non-pair decisions and for split hands. Doubling is only
     available on a hand's first two cards.
   - A player hand busting ends that hand immediately (loss for that hand's
     bet).
4. **Dealer turn**: the dealer reveals its hidden card and hits until its
   total is 17 or higher, including hitting on a soft 17, then stands.
5. **Resolve each player hand independently** against the dealer's final
   hand:
   - Player blackjack (not already pushed in step 2) → win 1.5x that hand's
     bet.
   - Player bust → lose that hand's bet (already accounted for in step 3).
   - Dealer bust (and player hand not busted) → win 1x bet (2x if doubled).
   - Otherwise, compare totals → higher total wins 1x bet (2x if doubled);
     equal totals push (bet returned).
6. Sum the net result across all hands for the round, update the running
   balance, and record a bankroll point.
7. If the balance is less than the configured bet (so the next round's
   minimum wager can't be covered), stop the simulation early — the returned
   `roundsPlayed` will be less than the requested `rounds`.

### Output

```
{
  bankrollHistory: number[];   // one entry per completed round (+ starting balance as index 0)
  finalBalance: number;
  roundsPlayed: number;
  wins: number;
  losses: number;
  pushes: number;
  blackjacks: number;
}
```

## Web Worker Architecture

New files under `src/app/lib/sim/`:

- `strategy.ts` — basic strategy lookup tables as plain data (hard totals,
  soft totals, pairs), keyed by player hand value/composition vs. dealer up
  card.
- `engine.ts` — pure simulation logic (shoe construction/shuffling, cut card,
  round resolution per the flow above, exposing `simulateRounds(config):
  SimResult`). No DOM dependencies; usable directly in tests.
- `worker.ts` — Web Worker entry point that imports `engine.ts`, listens for
  `{ startingBalance, bet, rounds }` messages, and posts back the
  `SimResult`.

`FastPlayModal` creates the worker on Run, posts the config, shows a loading
state, receives the result, and terminates the worker after each run
(simpler than reuse, avoids stale-state issues).

## Charting

- Add `recharts` as a project dependency.
- `BankrollChart.tsx`: `ResponsiveContainer` > `LineChart` with a single
  `Line` (bankroll vs. round index), no/minimal dot markers for performance
  with many rounds, `XAxis`/`YAxis` styled with `white/40` text and
  `rgba(255,255,255,0.08)` gridlines, red (`#ef4444`) line stroke, and a
  dashed `ReferenceLine` (white/20) at the starting balance.

## File Summary

New:
- `src/app/lib/sim/strategy.ts`
- `src/app/lib/sim/engine.ts`
- `src/app/lib/sim/worker.ts`
- `src/app/components/FastPlayModal.tsx`
- `src/app/components/BankrollChart.tsx`

Modified:
- `src/app/components/BottomBar.tsx` — add "Fast Play" trigger button
- `package.json` — add `recharts` dependency

## Testing

- Unit-test `engine.ts` directly (pure function, no worker needed):
  shoe/cut-card reshuffling, dealer hits-soft-17, blackjack 3:2 payout,
  push/bust/double/split resolution, early stop when balance can't cover the
  bet.
- Typecheck and lint the new components.
- Manual browser verification: open Fast Play modal, run a simulation with
  default and edge-case inputs (e.g. rounds = 1, bet = balance), confirm
  chart renders and stats are consistent with `bankrollHistory`.
