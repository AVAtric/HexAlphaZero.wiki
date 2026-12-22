<p align="center">
  <img src="https://raw.githubusercontent.com/AVAtric/HexAlphaZero/main/img/system.jpeg" alt="The AlphaZero loop: self-play with MCTS and the network fills a replay buffer, the trainer updates the network, the arena evaluates it against the best network and an MCTS baseline" width="100%">
</p>

**On this page:** [Modules](#modules) - [Conventions](#conventions) - [Using a trained agent from your own code](#using-a-trained-agent-from-your-own-code) - [Performance notes](#performance-notes) - [The files of a run](#the-files-of-a-run)

## The AlphaZero loop

Self-play games, guided by the search and the current network, fill a replay buffer. The trainer
updates the network from batches of these positions. The arena plays the new network against the
best one so far and against a fixed MCTS baseline (Elo), and the best network continues the self-play.

## Modules

| Module | Purpose |
|---|---|
| `hexzero/games/base.py` | The `GameState` interface every engine offers and the `GameSpec` that describes a game: board sizes, network planes, symmetry, players, rules and notation, its `Look` in the window (board style, pieces, colours, editor palette) and its `Planning` (wizard, time estimates, size notes, default template). Everything else works through it. |
| `hexzero/games/__init__.py` | The registry: `GAME_MODULES` lists the game modules, `get_game(name)` returns a spec. |
| `hexzero/games/chess.py` | Chess engine (8x8 FIDE rules and Los Alamos 6x6): make/unmake legality check, castling, en passant, promotions, all draw rules, 73-plane AlphaZero move encoding, standard algebraic notation. Checked against perft counts. See [Chess](Chess). |
| `hexzero/games/checkers.py` | Checkers engine (English draughts): compulsory captures, multi-jumps as moves of the same player, kings, draw rules, canonical encoding by a 180° rotation with colour swap. See [Checkers](Checkers). |
| `hexzero/games/reversi.py` | Reversi engine (Othello rules) on 6x6, 8x8 and 10x10: cached rays per square, flips in eight directions, automatic passes (the same player may move twice), scoring by count; checked against the published perft counts. See [Reversi](Reversi). |
| `hexzero/games/gomoku.py` | Gomoku engine (freestyle five in a row, 7x7 to 19x19): line check through the last stone, the winning line for the board, a rollout that plays near the stones. See [Gomoku](Gomoku). |
| `hexzero/games/hex.py` | Fast Hex engine: flat board, flood-fill win check from the last stone, canonical (player-to-move) encoding via transpose + colour swap, 180° augmentation. Cross-checked against an independent breadth-first search in the tests. |
| `hexzero/network.py` | Fully convolutional residual network with squeeze-excitation (global pooling). The policy head gives one logit per cell and policy plane (Hex 1, Checkers 8, Chess 73, Reversi 1, Gomoku 1), and the value head uses mean+max pooling → tanh. It works for any board size. |
| `hexzero/mcts.py` | PUCT with the AlphaZero `c_puct(N)` schedule, FPU reduction, root Dirichlet noise, virtual loss, tree reuse, and `batched_search`, which serves leaves of many trees with one network call. |
| `hexzero/evaluator.py` | Batched NN evaluator with an LRU transposition cache; uniform and random-rollout evaluators (baseline). |
| `hexzero/selfplay.py` | Lock-step self-play of many games, playout-cap randomisation (KataGo), optional pool of worker processes. |
| `hexzero/replay_buffer.py` | Ring buffer (int8 planes) with augmentation by the symmetries the game declares (`rot180` for Hex, all eight `dihedral` symmetries for Reversi and Gomoku, none for Checkers and Chess, whose rules have a direction) and on-disk persistence. |
| `hexzero/trainer.py` | Soft-target policy cross-entropy (illegal moves masked) + value MSE; AdamW/SGD, warm-up + cosine LR, gradient clipping, bf16 autocast on CUDA. |
| `hexzero/arena.py` | Batched matches; each random opening is played with both colours; Elo with 95 % CI. |
| `hexzero/pipeline.py` | Training loop with automatic recovery from a diverged loss, checkpoints (`latest`, `best`, rolling `iter_*` plus milestones every 10 iterations), resume, graceful stop, live `status.json`, stored self-play/evaluation games, optional AlphaGo-Zero gating, JSONL/TensorBoard metrics. |
| `hexzero/templates.py` | Template files: schema with an explanation for every value, TOML writer, create/copy/edit/delete with protection of base templates. |
| `hexzero/learning.py` | Learning engine: run summaries, speed model of the computer, insights with statistical tests (exact Mann-Whitney, permutation test), template changes they recommend. |
| `hexzero/advisor.py` | Time estimates, template checks with fixes, and the template wizard. |
| `hexzero/agent.py` | Playing agent with analysis (win probability, top moves, PV), plus an adapter for `HexPosition.human_vs_machine`. |
| `hexzero/cli.py`, `hexzero/runtime.py` | Command line (the GUI is the default command); where the program runs (source, package or executable), the project folder and how to start training processes. |
| `hexzero/services/` | Everything the interface does, independent of it: `workspace.py` (runs, checkpoints, games, disk usage and clean-up), `training.py` (training processes: start, stop, kill, switch device), `analysis.py` (positions, MCTS, control-room data), `jobs.py` (matches, tournaments, Elo), `template_service.py` (templates and learning); `Services` bundles them for one project folder. |
| `hexzero/desktop/` | The native window (Tkinter): `app.py` (window, navigation, menu, closing, error handling and logging), `theme.py` (dark theme, high-DPI scaling, text size), `preferences.py` (the Settings dialog), `widgets.py` (background tasks, the Hex board and charts drawn on canvases), `boards.py` (the board of squares, move input and the per-game view the pages use), `pieces.py` (the stone and piece pictures, read without extra libraries), one module per page in `pages/`. |
| `packaging/` | PyInstaller spec, launcher and icons of the desktop application, the license check, and `release.py` (versions and the `#r` / `#b` / `#v` commit markers); [`release.yml`](https://github.com/AVAtric/HexAlphaZero/blob/main/.github/workflows/release.yml) builds the application for every system. |

## Adding a game

A game is one module in `hexzero/games/`; nothing else in the program names a game.

1. Write the engine: a state class with the methods of `GameState` in `hexzero/games/base.py`
   (`legal_actions`, `play`, `encode`, the canonical policy mapping, `random_playout_winner`,
   `from_board`, ...). Actions are `plane x size^2 + square`.
2. Define `SPEC = GameSpec(...)` at the end of the module: sizes, network planes, symmetry, players,
   whether a player without a move passes (`passes`), rules text,
   notation, a `Look` (board style `hex` or `square`, input `place` or `move`, the picture of each
   piece value, colours, the editor palette) and a `Planning` (game length and branching for the
   wizard and time estimates, notes on the board sizes, the default template).
3. Add the module name to `GAME_MODULES` in `hexzero/games/__init__.py`.
4. Add templates as `hexzero/base_templates/<game><size>.toml` with `game.name` set; they are found
   by their files.
5. Put the piece pictures in `img/stones/<colour>.png` or `img/figures/<white|black>/<piece>.png` and
   run `python packaging/make_pieces.py` (needs Pillow). It writes the 256-pixel pictures the window
   draws to `hexzero/desktop/pieces/` (`stone-<colour>.png`, `<white|black>-<piece>.png`).

The window, the wizard, the trainer, the arena and the command line then offer the game.
`tests/test_games.py` checks every registered game against the same contract: random games keep the
state consistent (copies are independent, the legal mask matches the legal moves, finished games
have a winner and a value), pruning never removes a legal move, notation round-trips, set-up positions
rebuild the same state, the templates, pictures and wizard plans exist, and the symmetry augmentation
moves the policy together with the board. `tests/test_app.py` opens every page for every game. Add
the game's own rule tests (perft counts, special moves) beside them.

## Conventions

Hex: player `+1` (X, "white") moves first and connects left–right. Player `-1` (O, "black")
connects top–bottom. Cell `(row, col)` has the index `row * size + col`. Moves are written as
column letter + row number (`C4`).

## Using a trained agent from your own code

```python
from hexzero.agent import AlphaZeroAgent
from hexzero.game import HexState

agent = AlphaZeroAgent.from_checkpoint("runs/hex7/checkpoints/best.pt", simulations=400)
state = HexState(7)
info = agent.analyse(state)          # best move, expected result (-1..1), top moves, principal variation
state.play(info.action)

# any game: the agent knows the game and board size it was trained for
agent = AlphaZeroAgent.from_checkpoint("runs/checkers8/checkpoints/best.pt", simulations=400)
state = agent.new_game()             # a CheckersState for a Checkers network
state.play(agent.select_action(state))

 for engines that pass a 2-D board (rows of 1 / -1 / 0) and the legal (row, col) moves:
move_function = agent.as_engine_machine()
```

## Performance notes

* On CPU, small networks are latency-bound. `selfplay.num_workers = -1` (default) runs
  several single-threaded self-play processes, which was about 4× faster than one
  multi-threaded process on an 8-core machine. On a CUDA GPU it batches in-process
  instead. On Apple Silicon (MPS) self-play also uses CPU workers; training uses MPS.
* The `hex7` template needs about 10 to 30 s per iteration on an 8-core CPU or Apple Silicon Mac
  (the Templates page shows the estimate for your computer). `hex9`/`hex11` are meant for a GPU.

## The files of a run

Every run is a folder `runs/<run_name>/` of the project folder:


`config.json` (the settings, including a learning rate lowered by an automatic recovery and the seed),
`environment.json` (for every start and resume: HexAlphaZero version, source commit, Python, PyTorch
and NumPy versions, device and machine), `template.json`
(the template it was started from), `train.log`, `metrics.jsonl` (one line per iteration, including the
device and computer it ran on), `status.json` (live state), `tensorboard/` (if installed),
`replay_buffer.npz`, `checkpoints/{latest,best,iter_XXXX}.pt`, `games/{selfplay,eval}_iter_XXXX.json`
(stored games for review). What the software learned is kept in `learning/` (`knowledge.json`,
`changes.jsonl`, `settings.json`).

To stop a run cleanly from anywhere, create an empty file named `STOP` in its run directory:
it stops after the current iteration. Games saved from the GUI go to `saved_games/`.

The [Disk space](The-Window#disk-space) section of the GUI page says which of these files can be removed.
