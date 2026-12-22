HexAlphaZero learns several games with the same AlphaZero code: Hex, Checkers (English draughts) and
[Chess](Chess).
Choose the game at the top left of the window (or **View > Game**). Every page then shows only that
game's runs, networks, templates, matches and saved games. Training runs of other games keep
running in the background.

**On this page:** [Rules](#rules) - [Notation](#notation) - [Playing in the window](#playing-in-the-window) -
[Templates](#templates) - [How the network sees the board](#how-the-network-sees-the-board)

## Rules

HexAlphaZero plays the rules of English draughts on a 6x6, 8x8 or 10x10 board.

- Pieces stand on the dark squares. Each side starts with `size / 2 - 1` rows of men: 6, 12 or 20 men.
- **Black** moves first and starts at the bottom. **White** starts at the top. The window shows black
  and white stones; a king carries a gold crown mark.
- A man moves one square diagonally forward. A king moves one square diagonally in any direction.
- **Capturing is compulsory.** A capture jumps over an adjacent enemy piece onto the empty square
  behind it; men capture forward only. A piece that can capture again must go on, and the same player
  moves again. When several captures are possible, any of them may be chosen.
- A man that reaches the far row becomes a king, and its move ends there, even if it could capture again.
- A player who cannot move loses: all their pieces are captured or blocked.
- **Draws**: 40 moves of each side (80 plies) without a capture or a man move, or a game longer than
  `5 x size x size` plies (320 on 8x8).

In the Arena and in tournaments a draw counts half a point for each player. Strong Checkers play
draws often: 8x8 Checkers is a draw with perfect play, so a growing draw rate in self-play
(chart **First-player win rate** on the Training page) is a sign of progress.

## Notation

Squares are named like a chess board: columns `a`, `b`, ... from the left, rows `1`, `2`, ... from
Black's side. A step is written `c3-d4`, a capture `c3xe5`. A multi-jump appears as several captures
of the same player in the move list (`c3xe5 e5xc7`). The command line accepts the same notation
(`play CHECKPOINT`).

## Playing in the window

- **Play**: click a piece, then its target square. When only one piece can move, or a piece has to
  capture again, it is already selected. The squares it can move to are marked with a dot, captures
  with a ring. The move list is numbered by round (`1.c3-d4 f6-e5 2.`...).
- **Show what the agent thinks** colours the squares of the pieces the agent considers moving, and
  arrows show the expected continuation.
- **Game review** and **Analysis** work as for Hex. The win probability is that of the player to
  move; a draw is 50 %.
- **Position explorer** (Analysis page): place Black and White men and kings on the dark squares,
  choose who is to move and analyse. **Starting position** restores the initial set-up.

## Templates

| Template | Board | Network | Meant for |
|---|---|---|---|
| `checkers6` | 6x6 | 4 blocks x 32 channels | a first agent on a CPU or Mac in well under an hour |
| `checkers8` | 8x8 | 5 x 48 | the standard board, several hours on a modern CPU or Apple Silicon Mac |

The wizard plans Checkers runs as well (on the Templates page while Checkers is chosen). On the command line:

```bash
python -m hexzero train --template checkers6
python -m hexzero arena runs/checkers6/checkpoints/best.pt rollout --games 40
python -m hexzero arena rollout random --game checkers --size 8
```

What the software learns from Checkers runs (speed, game lengths, insights) is kept apart from Hex:
a finding from one game never changes the templates of the other.

## How the network sees the board

The network always sees the position from the side to move. For White the board is rotated by 180
degrees and the colours are swapped, so the side to move always moves up. It gets five planes (own
men, own kings, opponent men, opponent kings, the piece that has to capture again) plus a plane of
ones. The policy has eight planes: one per direction for a step and one per direction for a jump,
each from the square the piece stands on. A move is therefore `kind x size^2 + square`, with
`kind = 4 x jump + direction`.

Because a multi-jump is a series of moves by the same player, the search backs a value up through
each node from the view of the player who moves there, not by alternating signs. Checkers has no
symmetry that keeps the rules (men move forward), so the replay buffer does not augment its positions.
