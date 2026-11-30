# Tic-Tac-Toe

A browser-based tic-tac-toe game built with HTML, CSS and JavaScript. Play locally against another person or choose a computer opponent. The game uses a notebook-inspired board, animated marks and a win counter.

![Tic-Tac-Toe board with a game in progress](docs/game.png)

## Play

1. Open `index.html` in a modern browser. No installation or build step is required.
2. Optionally enter player names.
3. Choose **Start** for two players sharing a device, or **Single start** to play against the computer. In single-player mode, select **Easy**, **Normal** or **Hard**.
4. Click a square to place a mark. Use the arrow in the upper-right corner to return to the menu.

You can also serve the repository locally, for example with `python -m http.server`, and open the address shown in the terminal.

## Features and current status

- Two-player and computer-opponent modes, with three selectable difficulty levels.
- Animated crosses and circles and a win counter.
- Game state is stored in browser local storage and can be restored after refreshing the page. A newly started game is not saved immediately. Against the computer, the player's move is saved after the approximately 1.2-second delay and the computer's turn; refreshing during that delay can lose the latest move. Local storage belongs to the browser and the address used to open the game.

The two-player opening moves and Easy games through player and computer wins, score updates and restart were checked in a Chromium-based browser. Restoration after refresh was checked after the computer's turn. Draws and the other difficulty levels have not yet been exhaustively tested.

## Project structure

- `index.html`: page entry point.
- `js/script.js`: game and interface logic.
- `js/robot.js`: computer-opponent logic.
- `js/local_storage.js`: saved game state.
- `css/`: styles, animations and visual assets.

The repository does not currently include an automated test suite.
