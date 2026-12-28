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
## What's new in 0.7.6
### Accounts
- Added Unlink to the Chess.com account on the Insights page. You can keep the imported games or remove them.
- Without an account you can now play the computer, review one game a day, solve the daily puzzle and 5 rated puzzles a day, and try the first lesson of each course and the first opening course. Everything else asks you to make a free account.
### Play
- Changed checkmate to match the game end: Checkmate and Winner labels on the two kings, then small badges on their squares. During the label a white outline of the mated king tips onto its side.
### Stats and achievements
- Added ten tiers: Bronze, Silver, Gold, Sapphire, Ruby, Emerald, Amethyst, Pearl, Obsidian and Diamond.
- Games medals and rating badges now use all ten tiers.
- Books now climb all ten tiers with the number of games you play in that opening, from 1 up to 1,000.
- Changed the points bar to ten ranks, from Bronze to Diamond.
### Puzzles
- Rebuilt the Puzzle path: raised tiles, a shaded pawn, and a real hop to the next level, with a squash on landing, a puff of dust and the finished tile turning green.
### Navigation and Home
- Your streak flame now changes colour as the streak grows, with new colours at 7, 14, 30, 50 and 100 days and beyond.
### Fixes
- Fixed the Insights page stopping partway through drawing, after Your Elos.
- Fixed the Account button spilling out of the sidebar.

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
