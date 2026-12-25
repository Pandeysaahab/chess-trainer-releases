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
## What's new in 0.6.5
- Puzzle points and the Puzzle path, a new card in Puzzles. Every rated puzzle you solve cleanly earns points: 15 for easy, 20 for hard and 25 for extra hard, compared with your rating, and a little more in higher tiers. Bonuses come from a streak, a fast solve, your hardest solve yet and every 100 solved. A miss earns nothing and ends the streak.
- The points climb 8 tiers of 20 levels each, named after transition metals in order of atomic number, from Titanium (Ti 22) to Gold (Au 79), with your pawn on the path. After the last tier you start again with a new pawn colour.
- Daily quest: solve 3 rated puzzles correctly in a day for 30 bonus points. It replaces the old daily goal of 5 rated puzzles.
- Rated puzzles now keep coming until you press Stop, instead of stopping after 5.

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
