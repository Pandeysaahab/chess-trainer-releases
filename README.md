# Chess trainer

**Learn to sacrifice like Tal.** A free desktop app for playing, training and reviewing your games, with full-strength Stockfish running on your own computer. Every move is rated and explained, every sacrifice comes with the reason it works, and your progress follows you to every computer you sign in on.

### [⬇ Download the latest version](https://github.com/Pandeysaahab/chess-trainer-releases/releases/latest)

Or **[play in your browser](https://pandeysaahab.github.io/chess-trainer-releases/)**, with nothing to install. It works on any computer or phone with a modern browser. The desktop app is faster (full multi-core Stockfish) and imports your Chess.com games by itself.

| Your computer | File to download |
|---|---|
| Mac (Apple Silicon or Intel) | `.dmg` |
| Windows 10 or 11 | `-setup.exe` |
| Linux | `.AppImage` or `.deb` |

Once installed, the app updates itself.

**First launch on a Mac:** the app is not signed by Apple yet. If macOS blocks it, open System Settings, then Privacy & Security, and click Open Anyway.

<!--latest-->
## What's new in 0.6.0
- Chess trainer is now also a website: pandeysaahab.github.io/chess-trainer-releases. Nothing to install, and it works on any computer or phone with a modern browser. Sign in and your progress and games follow you between the website and the desktop app. The desktop app stays faster (full multi-core Stockfish) and is still the one that imports your Chess.com games by itself.
- New in Puzzles: From the Polgár book, with the rest of László Polgár's book: 569 miniature games stopped just before the winning blow, 139 simple endgames to win or hold, and 121 combinations from the Polgár sisters' own games. Mate in 1, 2, 3 also gains 8 problems that were missing. Stockfish checked every solution; 49 positions whose book move is not clearly best were left out.
- Phone-size screens: the tab bar fits, and signing in moved under More.
- Settings, App & engine has a new About and credits section: Stockfish, Maia, the Lichess puzzles and the other open projects the app is built on, with links.
- Back up now works in a browser too: it downloads the backup file.
- Openings opens straight away again. With a big game history, the "Your preparation" table made the page freeze for seconds while it replayed every game; it now compares your games with the courses without replaying them, and builds the table in the background.

[All versions and their changes](https://github.com/Pandeysaahab/chess-trainer-releases/releases)
<!--/latest-->

## What's inside

- **Play** against human-style bots (Maia, 1100 to 1900) or the engine, with a coach that explains every move as you play.
- **Puzzles:** sacrifice puzzles, mates in 1, 2 and 3, custom puzzles by theme, puzzle rush, a daily puzzle with a calendar, and puzzles made from your own mistakes.
- **Learn:** a step-by-step basics path, courses, and 33 endgames in six themes, each with a demo, practice against the engine and a timed challenge.
- **Openings:** build your repertoire, drill it with spaced repetition, and see how well prepared you are.
- **Your games:** import from Chess.com, have the engine check them, and see where your mistakes happen, by phase and by piece.
- **Light mode** for older computers, and a **Test my setup** button that checks everything in half a minute.

## Credits

Chess trainer is free. It uses [Stockfish](https://github.com/official-stockfish/Stockfish) (GPL-3.0) for analysis, [Maia](https://github.com/CSSLab/maia-chess) by the University of Toronto CSSLab (GPL-3.0) for the human-style bots, puzzles from the [Lichess puzzle database](https://database.lichess.org/#puzzles) (CC0), and [chess.js](https://github.com/jhlywa/chess.js) (BSD-2-Clause). Piece sets keep their own licences; see the credits inside the app.
