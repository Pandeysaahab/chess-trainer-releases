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
## What's new in 0.7.0
A redesign of most of the app: a shorter sidebar, the Puzzle path map, new charts, the opening tree, 20 new achievements and a suggestion box.
- New sounds, all made in the app: warm wooden knocks for moves, castling and promotions, a brighter crack for captures and a ringing knock for check. The opponent's moves have a drier knock of their own. Checkmate adds two deep knocks after the check.
- More sounds: a soft tick for buttons, a chime for a solved puzzle and a low thud for a wrong move, a rising run for a passed lesson and a falling one for a failed lesson, a bell for each achievement, level-up and new tier, a call for a win, loss or draw, and a ticking warning when your clock drops under 10 seconds, and a light tap when you queue a premove.
- The What's new window now ends with a Coming soon list of what is planned next. It is updated with every release.
- Checkmate now plays the check sound followed by the game-end sound, every time.
- An underpromotion now counts as a sacrifice, since you give up the queen you could have made. It can earn Brilliant when it is the best move, you were not already winning easily, and your position is still good afterwards.
- The full checkmate effect (the slow-motion final move, the king toppling and the confetti) plays only in game review on the Analysis page. In puzzles, lessons and games against the app, the board simply shows the mated king knocked over on a red square.
- Already know a lesson? Open it and choose "Already know this? Take a short test". Solve its three hardest puzzles cleanly and the lesson is marked done.
- The Legendary puzzles description no longer gives the wrong number of puzzles.
- New suggestion box. Click "Suggest an idea" under the sign-in button to send an idea, a bug or anything else. You need to be signed in. Only you and the developer can see what you send. Each suggestion shows its status (Received, Planned, Done or Not planned), and any reply appears under Your suggestions.
- Opening variations are now a tree. Each opening shows its main branches, and you open a branch to see the lines inside it. For example, Italian Game holds Two Knights Defense, Evans Gambit and Giuoco Piano. Evans Gambit opens to show Accepted, Declined and the other lines, and Declined opens again. Each branch shows how many variations it holds.
- 20 new achievements in four new groups:
  - Puzzles: Woodpecker, Woodpecker speed, Mate drills, Daily streak, Second chance (fixing puzzles you had missed), Blunder shield and Clean run.
  - Openings: Repertoire, Opening memory and Booked up (play the first moves of a game straight from your repertoire).
  - Explore: Converter, Endgame challenge, Board vision, Brain games, Historian and Analyst.
  - Style, from your Chess.com games: Comeback (win after being down a queen's worth of material), Underpromotion, Long castle and Sacrifice streak.
- New chart view in the Opening explorer: "Where the two judges put each move". Every legal move is a dot, placed by how Stockfish ranks it and by how often players at your chosen rating play it. Top right is where the engine and people agree. Bottom right shows strong moves people rarely play, often a good surprise weapon. With "My games" selected, the chart shows your score with each move instead. Click a dot to play the move. Switch between List and Chart next to the explorer settings.
- New Openings tab in Stats: a chart of every opening you have played at least 3 times, placed by how often you play it and how you score, with your best and weakest openings named and a table of won, drawn and lost games.
- Most of these count your past progress straight away. Second chance and Historian start counting from this version.
- The Puzzle path is now a map. The 20 levels of each tier wind up a hill as stepping stones, with your pawn on the current one. Finished levels get a tick, and levels 10 and 20 are marked. The map opens at your level.
- Finishing a level brings a celebration: the tier's element badge pops in with a burst of sparks, a "You completed level N!" message appears, and your pawn hops to the next stone. Finishing a whole tier gets its own message that welcomes you to the next metal.
- Reaching a new tier plays a short cinematic intro. The screen goes dark and letterbox bars slide in, the new element's tile flips in and its atomic number counts up from the last tier, and "Welcome to Iron" appears with a fact about the metal. You can skip it, and you can watch any tier's intro again by tapping that tier in the Puzzle path.
- New achievement, Metal path: reach Iron, Cobalt, Copper, Silver, Platinum and Gold on the Puzzle path.
- You can turn the celebration off in Settings, under Puzzles.
- The sidebar is shorter. It now has seven sections: Home, Play, Puzzles, Learn, Openings, Analysis and Profile. Related pages sit as tabs at the top of each section: Puzzles and Brain games; Lessons and Chess history; Analysis and Tools; Profile, Game history, Insights, Stats and Achievements.
- AI Coach only shows in the sidebar when the app runs inside Claude, where it works.
- Home is tidier. The big Play card, the Daily puzzle card and the Coming soon card are gone. The Play page and the Puzzles hub still have all of them.
- The credits line at the bottom of every page is gone. All credits are in Settings, under About and credits.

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
