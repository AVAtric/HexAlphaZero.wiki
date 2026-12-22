HexAlphaZero learns Reversi with the same AlphaZero code as [Hex](Home), [Checkers](Checkers) and
[Chess](Chess). Choose **Reversi** at the top left of the window (or **View > Game**); every page then
shows only the runs, networks, templates, matches and saved games of Reversi.

**On this page:** [Rules](#rules) - [Notation](#notation) - [Playing in the window](#playing-in-the-window) -
[Templates](#templates) - [How the network sees the board](#how-the-network-sees-the-board) -
[Known results](#known-results)

## Rules

The rules are those of Othello, on boards of 6x6, 8x8 (the Othello board) and 10x10:

- The four centre squares start with two stones each, placed diagonally: on 8x8 White on d4 and e5,
  Black on d5 and e4. **Black moves first.**
- A move places a stone so that it **encloses** at least one straight line (horizontal, vertical or
  diagonal) of the opponent's stones between the new stone and another stone of the mover. All
  enclosed stones, in all eight directions, turn to the mover's colour.
- A player **without a legal move passes**, and the other player moves again. Passing is not a choice:
  it happens only when no move is possible.
- The game ends when **neither player can move** (always when the board is full). The player with more
  stones wins; equal numbers are a **draw**, which counts half a point in the Arena.

The move generator is checked in the tests against the published number of positions after 1 to 7
moves of 8x8 Othello (4, 12, 56, 244, 1396, 8200, 55092).

## Notation

Squares are named as in Othello: the column letter from the left and the row number **counted from
the top**, so the four opening moves on 8x8 are `c4`, `d3`, `e6` and `f5`. Move lists are numbered by
round (`1.f5 f4 2.c3 c4`); a pass appears as `pass` in the move list and in saved games. The command
line takes the same notation (`d3`).

## Playing in the window

- **Play**: click a square. The squares where you can play are marked with a dot. When a player has no
  move, the status line says so and the other player moves again.
- **Show what the agent thinks** colours the squares the agent considers, and the expected line is
  written below the analysis.
- **Game review** shows the win probability after every move and the final count (`37 to 27`).
- **Position explorer** (Analysis page): place black and white stones by clicking, choose who is to
  move and analyse. If the side to move has no move, the position is analysed for the other side.

## Templates

| Template | Board | Network | Meant for |
|---|---|---|---|
| `reversi6` | 6x6 | 4 blocks x 32 channels | a first Reversi agent on a CPU |
| `reversi8` | 8x8 | 6 x 64 | the Othello board; many hours, a GPU helps |

On the command line:

```bash
python -m hexzero train --template reversi6
python -m hexzero arena runs/reversi6/checkpoints/best.pt rollout --games 40
python -m hexzero arena rollout random --game reversi --size 8
```

The random-rollout baseline plays random moves to the end of the game, which is always reached within
the number of empty squares.

## How the network sees the board

The network sees two planes, the stones of the side to move and those of the opponent, plus a plane
of ones. The rules treat both colours alike, so no mirroring is needed. There is one policy plane:
action = square (`row x size + column`). A pass is not an action: it happens inside the game engine,
and the search backs values up by the player to move at each node, as it does for the multi-jumps of
Checkers.

All eight symmetries of the square (four rotations, each with or without a reflection) keep the rules
and the start position, so the replay buffer trains every position in a randomly chosen one of the
eight orientations (`symmetry = "dihedral"`).

## Known results

- 6x6 Othello is solved: with perfect play White (the second player) wins 20 to 16 (Feinstein, 1993).
  As the agent gets stronger, Black's share of the self-play wins on 6x6 should fall.
- 8x8 Othello was weakly solved as a draw (Takizawa, 2023).

These results make Reversi a useful test bed: the learned value of the start position can be compared
with the known outcome.
