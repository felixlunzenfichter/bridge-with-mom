# Bridge With Mom

Two-player bridge with perfect algorithmic partners. An iOS app.

## The Game

```
You + Algorithm    vs    Mom + Algorithm
    (N + S)                  (E + W)
```

All 4 hands visible. Pure strategy. No luck after the deal.

## Why It Works

Each human has a partner that plays perfectly. You learn bridge by watching optimal play.

- You bid → partner shows if it's right
- You play → partner shows the best card
- Pattern recognition through perfect feedback

## The Algorithm

Double dummy solver. Given all cards visible, compute exact number of tricks makeable.

**It's dynamic programming:**
- Finite states (52 cards, 4 seats)
- Perfect information
- Fully solvable via minimax + memoization

Runtime: <1ms per solve.

See [algorithm.algo](algorithm.algo) for implementation.

## Files

| File | Contents |
|------|----------|
| [ALGO.md](ALGO.md) | Pseudocode language spec |
| [algorithm.algo](algorithm.algo) | Double dummy solver |

## Rules Summary

### Setup
- Deal 13 cards to N, E, S, W (all face-up)
- Player 1 controls N + S
- Player 2 controls E + W

### Bidding
- Bids: 1♣ through 7NT
- Each bid = "we'll take 6 + level tricks"
- Must bid higher or pass
- 3 passes in a row ends auction

### Play
- 13 tricks
- Must follow suit if able
- Highest trump wins (or highest of led suit)
- Winner leads next

### Scoring
- Make contract → you score
- Miss it → opponent scores
