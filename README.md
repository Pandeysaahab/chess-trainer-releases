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
## What's new in 0.7.5
### Getting started
- Added a welcome for new visitors: your experience level, a choice of three coaches, and a guided first puzzle.
- Added a guided tour of the app, again after you sign in, with a step to connect Chess.com.
- Added a walkthrough of the review screen the first time you review a game.
- Added a coach choice and Take the tour again to Settings.
### Navigation and Home
- Added a notification when a new game is ready to review. It opens a summary, then Game history and the review.
- Added Your last game to Home when signed in.
- Added Check for new games to Game history, to look for new Chess.com games right away.
- New icons for the sidebar and every puzzle mode.
- Moved rating goals into the Chess.com rating tiles on Home, replacing the bar to the next hundred.
- Rebuilt the previews on the Home page for visitors with real boards and moves.
- Added Morphy's Opera Game to Game review and Legal's mate to a new Lessons and traps preview.
- Changed Openings to a carousel showing the previous and next openings.
- Changed Training to a week of different daily plans, ticked off day by day.
- Changed Puzzles to show a puzzle solved, one missed and sent to the back.
- Changed Achievements to a points bar that unlocks bronze, silver and gold.
- Changed Brain games so the one you hover opens with a preview.
- Added a Get the desktop app link on the website.
- Moved Your Chess.com ratings to the top of Home when signed in. The stat chips now show only your streak and Puzzle path level.
- Rating goals are now for rapid, blitz and bullet, up to 3000.
### Stats and achievements
- Rebuilt the Achievements page: medals for games played, won, drawn and lost in bullet, blitz and rapid, a Books shelf for the openings you play, and the other groups folded underneath.
- Added a points bar with Bronze, Silver and Gold ranks.
- New medal artwork.
- Rating badges now go up to 2500.
- Changed Your Elos to horizontal bars on a scale that fits your ratings.
### Puzzles
- Added a green +N or red −N next to your rating after a rated puzzle, with the rating counting to its new value.
### Accounts
- Added an Account window, opened from the sidebar, with Change password and Sign out.
- Added Delete my account. Type DELETE to confirm. Your progress on this computer stays.
### Fixes
- Fixed rating graphs with tiny labels when shown in a narrow space, like the Puzzles page.
- Fixed player names overlapping in Game history.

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
