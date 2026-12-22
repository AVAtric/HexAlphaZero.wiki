<p align="center">
  <img src="https://raw.githubusercontent.com/AVAtric/HexAlphaZero/main/img/play.jpeg" alt="The Play page of HexAlphaZero" width="860">
</p>

HexAlphaZero is one native window for Windows, macOS and Linux. It needs no browser and no internet,
adapts to high-resolution screens, and keeps working while searches and matches run in the background.
The visible page updates itself every one or two seconds.

**On this page:** [Choosing the game](#choosing-the-game) - [The pages](#the-pages) - [Expert mode and the control room](#expert-mode-and-the-control-room) -
[Settings](#settings) - [Disk space](#disk-space) - [Closing the window](#closing-the-window) -
[Errors and log files](#errors-and-log-files) - [Keyboard](#keyboard)

## Choosing the game

The box at the top left of the sidebar (also **View > Game**) chooses the game: **Hex**,
**Checkers**, **Chess**, **Reversi** or **Gomoku**. Every page is then built for that game and lists only its training runs, networks,
templates, matches and saved games; runs and files of HexAlphaZero 1.3 and older are Hex. Training
runs of other games keep running, and the window remembers the game for the next start. The rules
of the games and how their moves are entered are on the [Checkers](Checkers), [Chess](Chess),
[Reversi](Reversi) and [Gomoku](Gomoku) pages.

## The pages

### Overview

The starting page. A guide with three steps (plan your agent, train it, play against it) marks the next
step to take. Below it: all training runs with their live state, matches and tournaments that are
running, and every network (checkpoint) of the project. Double-click a run to open it.

### Templates

All training templates with the estimated training time on this computer, checks with one-click fixes,
and their settings.

- **Wizard**: four questions (goal, board size, time, device) give a complete, explained template.
- **New, Copy, Edit, Delete**: the editor explains every value; the "TOML file" tab edits the file
  directly. Base templates are read-only, and a template used by a running run cannot be deleted.
- **What the software has learned**: findings from past runs with their evidence, the switch for
  automatic adaptation, and the history of changes with **Revert**.

Details: [Templates and learning](Templates-and-Learning).

### Training

- **Start or resume** a run from a template. Without Expert mode only the number of iterations and the
  device can be set; with it also board size, network, simulations, games, workers and any
  `section.key=value`. Resuming continues with the run's own stored settings.
- **Monitor**: phase and running time, time left, losses, evaluation scores, game length, speed,
  learning rate, size on disk and the log. A sentence in plain words says how strong the agent is.
- **Stop after iteration** finishes and saves the current iteration; **Stop now** ends the training and
  all its workers at once (resuming continues from the last checkpoint).
- **Switch device** moves a running run, for example from the Apple GPU `mps` to `cpu`, after its
  current iteration (keep the window open until then).
- **Free space** and **Delete**: see [Disk space](#disk-space).

A run whose process disappeared (crash, reboot) is shown as **interrupted** and can be resumed.

Training started from the window runs at a lower priority than the window itself, so the window stays
responsive while it works. When nothing else needs the processor the training is as fast as before.

### Play

Play X or O against any network, the search engine with random games ("rollout") or a random player,
on boards from 3x3 to 19x19, or let two agents play each other. Mode, agents and simulations can be
changed in the middle of a game.

- **Hint** suggests a move. **Undo** and **Save game** do what they say.
- **Show what the agent thinks** (off by default) colours the board by how much the agent searched each
  move, numbers its expected continuation and lists its top moves. Without it only the win probability
  is shown.

### Arena

Matches between any two players, each with its own search budget, or a round-robin tournament with
Elo ratings. Every opening is played with both colours, so neither side gains from moving first.

### Game review

Replay any stored game: your own, matches, tournaments, and the self-play and evaluation games that
training stores. Use the arrow keys to step through it. A network can analyse each position, or the
whole game to draw the win-probability graph and list the biggest mistakes.

### Analysis

Opening statistics from self-play (how often each first move is played and how often it wins), the
trend of the game length, how the network's opening preferences changed across checkpoints, and a
position explorer: set up any position and see what the network and its search think of it.

## Expert mode and the control room

Without Expert mode the pages show only what is needed to create, train and play an agent. Expert mode
(**File > Settings...**, or **View > Expert mode**) adds every training setting and, on the Play page,
the **control room**. It shows for every position the AI searches:

- its *intuition* (the move probabilities of the network alone) next to the moves its *search* chose;
- the win chance after the search and from the network alone, the search speed, and the size and depth
  of the search tree;
- how its opinion (win chance and best move) developed during the search, including when it changed its mind;
- the lines it considered: the most searched moves with the continuation it expects after each.

## Settings

**File > Settings...** (Ctrl+, or the **Settings** button at the bottom of the sidebar):

| Setting | What it does |
|---|---|
| Text size | Small, normal, large or larger text (applies after a restart). |
| Expert mode | Every training setting and the control room. |
| Device | Where Play, Game review, Analysis and Arena run their networks: `cpu` (lowest latency for small networks), `mps` or `cuda`. Only the devices of this computer are offered. Training has its own device field. |
| Simulations | How long the agent thinks per move on the Play page. |
| Analysis | Whether the Play page shows what the agent thinks (off by default). |
| When I close the window | Ask, keep training in the background, stop after the current iteration, or stop at once. |
| Learning | Whether the software may improve your adaptive templates automatically. |
| Disk space | How much the runs of this project use, and **Free space** for all runs that are not training. |

The settings are kept per user in `settings.json` of the configuration folder (the parent of the log
folder, see [Errors and log files](#errors-and-log-files)); the learning switch belongs to the project.

## Disk space

Training stores a checkpoint per iteration, the replay buffer (often the largest file) and the games of
every iteration. **Free space** (Training page for one run, Settings for all) removes, for runs that are
not training:

- the replay buffer (a resumed run refills it with new games);
- old checkpoints `iter_XXXX.pt`, except the milestones (every 10th iteration by default);
- stored games, except those of the last 10 iterations.

`best.pt`, `latest.pt`, the metrics, the log and the settings stay, so the run can still be played,
analysed and resumed. **Delete** removes a run completely. Both ask first and refuse while a run trains.
On the [command line](Command-Line): `runs`, `clean`, `delete`.

## Closing the window

Closing the window ends the program. Training runs are separate processes: if one is running,
HexAlphaZero asks whether to **keep training** in the background (open HexAlphaZero again to watch or
stop it), **stop after this iteration** or **stop now**. The answer can be fixed in the Settings.
Matches and tournaments end with the window. Runs started on the command line appear in the window too.

## Errors and log files

Unexpected errors are shown in a dialog and written to the log; the window keeps working.
**File > Show log files** opens the folder:

| System | Log folder |
|---|---|
| macOS | `~/Library/Application Support/HexAlphaZero/logs` |
| Windows | `%APPDATA%\HexAlphaZero\logs` |
| Linux | `~/.config/HexAlphaZero/logs` |

Please attach the log to a [GitHub issue](https://github.com/AVAtric/HexAlphaZero/issues) when you report a problem.

## Keyboard

| Keys | Action |
|---|---|
| Ctrl+1 to Ctrl+7 | Switch pages |
| Ctrl+, | Settings |
| Ctrl+Q | Quit |
| Left / Right, Home / End | Step through a game in Game review |

From a source checkout the window starts with `python main.py`; `python -m hexzero gui --root FOLDER`
opens another project folder.
