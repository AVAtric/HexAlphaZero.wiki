HexAlphaZero learns Chess with the same AlphaZero code as [Hex](Home) and [Checkers](Checkers). Choose
**Chess** at the top left of the window (or **View > Game**); every page then shows only the runs,
networks, templates, matches and saved games of Chess.

**On this page:** [Rules](#rules) - [Notation](#notation) - [Playing in the window](#playing-in-the-window) -
[Templates](#templates) - [How the network sees the board](#how-the-network-sees-the-board)

## Rules

Two board sizes are offered:

| Board | Rules |
|---|---|
| **8x8** | The FIDE rules: castling on both sides (not out of, through or into check), en passant right after a double pawn step, promotion to queen, rook, bishop or knight. |
| **Los Alamos 6x6** | The 6x6 chess of 1956 (the first chess game a computer played): no bishops, each side has `R N Q K N R` and six pawns; no double pawn step, no en passant, no castling; a pawn promotes to queen, rook or knight. |

On both boards White moves first, from the bottom. A game ends with:

- **checkmate** (a win) or **stalemate** (a draw),
- **draws** by the fifty-move rule (50 moves of each side without a capture or a pawn move), threefold
  repetition of a position (same pieces, side to move, castling rights and en passant square), or
  insufficient material (kings alone, or a king with one knight or bishop against a king),
- a **move limit** that keeps self-play games finite: 300 plies on 6x6, 512 on 8x8 (a draw).

The move generator is checked in the tests against the standard perft counts (the number of
positions after 1, 2, 3 ... moves) of the start position and four well-known test positions with
castling, en passant and promotions.

In the Arena and in tournaments a draw counts half a point for each player. Chess between strong
players is drawn often, so a rising draw rate in self-play is no sign of a problem.

## Notation

Move lists, the analysis and game review use **standard algebraic notation**: `e4`, `Nf3`, `exd5`,
`Nbd7` (the file or row is added where two pieces could go to the same square), `O-O`, `O-O-O`,
`e8=Q`, with `+` for check and `#` for mate. The moves are numbered by round: `1.e4 e5 2.Nf3 Nc6`.

The command line (`play CHECKPOINT`) takes moves as source and target square: `e2e4` or `e2-e4`;
promotions as `e7e8q`, `e7-e8=N`; castling as the king's move (`e1g1`).

## Playing in the window

- **Play**: click a piece, then its target square. The squares it can move to are marked with a dot,
  captures with a ring. To castle, move the king two squares. When a pawn promotes, a menu asks for the
  piece. A king in check is shown on a red square.
- **Show what the agent thinks** colours the squares of the pieces the agent considers moving, and
  arrows show the expected continuation.
- **Game review** shows the win probability after every move, the biggest mistakes, and why the game
  ended (checkmate, stalemate, repetition, fifty-move rule, insufficient material, move limit).
- **Position explorer** (Analysis page): choose one of the twelve pieces and place it by clicking,
  choose who is to move and analyse. The explorer checks the position: one king per side, no pawns on
  the first or last row, no bishops on 6x6, and the side not to move must not be in check. Castling is
  allowed where king and rook stand on their starting squares.

## Templates

| Template | Board | Network | Meant for |
|---|---|---|---|
| `chess6` | Los Alamos 6x6 | 5 blocks x 48 channels | a first Chess agent on a CPU or Apple Silicon Mac in hours |
| `chess8` | 8x8 | 6 x 64 | the full game; needs a GPU and days to reach a good level |

Chess learns far more slowly than Hex or Checkers: about 30 legal moves per position and games of
80 plies and more. Los Alamos 6x6 keeps the character of chess at a fraction of the cost and is the
recommended start. The wizard plans Chess runs as well. On the command line:

```bash
python -m hexzero train --template chess6
python -m hexzero arena runs/chess6/checkpoints/best.pt rollout --games 40
python -m hexzero arena rollout random --game chess --size 8
```

The random-rollout baseline plays at most 60 random plies and then scores the position by material
(a lead of three pawns or more counts as a win), since purely random chess games last hundreds of
moves and are decided by chance.

## How the network sees the board

The network always sees the position from the side to move: for Black the rows are mirrored and the
colours swapped, so the side to move always plays upwards. It gets 20 planes: six piece planes for
each side, four castling rights (own and opponent's, king and queen side), the en passant square, a
plane that marks a repeated position, and two planes for the fifty-move clock (50 and 80 plies
without a capture or pawn move), plus a plane of ones.

Moves are encoded as AlphaZero did: 73 move types per square the piece starts from. 56 types are
queen-like moves (8 directions x up to 7 squares), 8 are knight jumps and 9 are under-promotions
(knight, bishop or rook, each straight or capturing to either side); a pawn reaching the last row with
a queen-like move becomes a queen. A move is `type x size^2 + from-square`. Chess has no symmetry
that keeps the rules (castling is not mirror-symmetric), so the replay buffer does not augment its
positions.
