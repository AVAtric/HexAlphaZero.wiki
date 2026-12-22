HexAlphaZero learns Gomoku with the same AlphaZero code as the other games. Choose **Gomoku** at the
top left of the window (or **View > Game**); every page then shows only the runs, networks, templates,
matches and saved games of Gomoku.

**On this page:** [Rules](#rules) - [Notation](#notation) - [Playing in the window](#playing-in-the-window) -
[Templates](#templates) - [How the network sees the board](#how-the-network-sees-the-board)

## Rules

Freestyle Gomoku:

- The board is empty at the start. **Black moves first**; the players place one stone of their colour
  on any empty square in turn. Stones never move and are never removed.
- The first player with **five or more** stones in an unbroken line (across, down or diagonally) wins.
  Freestyle means that a line of six or more (an overline) also wins and that no move is forbidden.
- A full board without such a line is a **draw** (half a point in the Arena).

Boards from 7x7 to 19x19 can be trained; the window offers 9x9, 11x11, 13x13 and 15x15 (the standard
board). Freestyle Gomoku on 15x15 is a proven win for the first player (Allis, 1994), so a strong
agent wins most self-play games with Black.

## Notation

Squares are named as in renju: the column letter from the left and the row number counted from the
**bottom**; `h8` is the centre of the 15x15 board. Moves are numbered one by one (`1.h8 2.i9`), and the
command line takes the same notation.

## Playing in the window

- **Play**: click an empty square. **Show what the agent thinks** colours the squares the agent
  considers, with the share of its search on each. The line that won the game is ringed in white.
- **Game review** and the **position explorer** work as for the other games; in the explorer the side
  with fewer stones is to move unless you choose otherwise.

## Templates

| Template | Board | Network | Meant for |
|---|---|---|---|
| `gomoku9` | 9x9 | 5 blocks x 48 channels | the quickest Gomoku run, on a CPU or Apple Silicon Mac |
| `gomoku15` | 15x15 | 6 x 64 | the standard board; many hours, a GPU helps |

```bash
python -m hexzero train --template gomoku9
python -m hexzero arena runs/gomoku9/checkpoints/best.pt rollout --games 40
```

The random-rollout baseline places four of five random stones next to stones already on the board:
uniformly random stones scattered over the board rarely make five and decide nothing.

## How the network sees the board

Two planes, the stones of the side to move and those of the opponent, plus a plane of ones; one
policy plane (action = square). All eight symmetries of the square keep the rules, so the replay
buffer trains each position in a randomly chosen orientation (`symmetry = "dihedral"`).
