# “Only connect!”

**A literature-themed puzzle and matching game inspired by the New York Times game Connections.**
Play it at **[cbcarey.github.io/onlyconnect](https://cbcarey.github.io/onlyconnect/)**

> “Only connect! … Live in fragments no longer.”
> — E. M. Forster, *Howards End* (1910)

![“Only connect!” banner](og-image.png)

Each puzzle hides four groups of four among sixteen books. A group might include writers from the same movement, characters from a single book, related literary terms, and other literary patterns. New puzzles arrive every weekday, **Monday through Friday**.

## How to play

- Pick four books, then tap **Submit**. A red bookmark indicates each pick.
- Get it right and the group is bound together with its category.
- You can make **four mistakes** before the game ends.
- Stuck? Tap a manicule ☞ beside the board for a hint. Hints appear in a notebook beside or below the board.
- Don’t know a title or a name? **Ask the Librarian** to open the card catalogue, where three of the puzzle’s cards have a short, neutral note. Visit as often as you like; it never costs a mistake.
- Some books could fit more than one group. Work out which fits where!

## Features

- A new puzzle every Monday through Friday, with a countdown to the next one
- Three hints per puzzle and “One away…” feedback
- **Ask the Librarian** for players who don’t know the works: a card catalogue with short notes on three of the puzzle’s cards
- All three literary facts appear under the finished shelves; the share card shows one of them, chosen at random
- Statistics and streaks, saved in each player’s own browser
- **Past Games** archive for catching up on missed puzzles
- **Share** button (or click the share card): copies the game number, a row of books (📕 for each group found, ❌ for each mistake) with a sentence that says the same, their streak, a literary fact as a “Did you know that…?” question, the banner, and a link (opens the share menu on phones, where the link shows as a preview card)
- Link previews with a banner image when the address is posted on social media
- Email sign-up for a Monday list of the week’s new puzzles, offered in the results window until the player signs up
- Links to the School of Humanities, the English Program, and USM Game Studies after each game
- Seven looks to choose from (the **Aa** button), with Bookcloth as the default
- Phone and desktop layouts, and reduced-motion support

## Themes

Players can change how the game looks with the **Aa** button in the header. Their choice is saved in their own browser.

| Theme | Look |
|---|---|
| **Bookcloth** (default) | Navy cloth covers, gilt rules and a red ribbon; follows the device’s dark mode |
| **Annotation** | A well-read page with pencil notes in the margins |
| **Paperback** | Mid-century paperback covers on a duck-egg shelf |
| **Cyanotype** | A blue-and-white sun print |
| **Tristram Shandy** | Sterne’s black page, his dashes and a wandering line through your picks |
| **Playbill** | A Victorian wood-type theatre poster |
| **De Stijl** | Mondrian’s black grid; picks fill in red, yellow, blue, then black |

Each theme is one `<style data-theme="…">` block near the top of `index.html`; only the chosen one is switched on. The list of themes, their fonts and their browser-bar colors are in `OC_THEMES` just below those blocks, and the wording that changes with the theme (the game number and the How to Play line about picks) is in the theme section at the end of the script.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game: layout, styles, and code |
| `games.csv` | The puzzles, hints, facts, and card catalogue notes |
| `favicon.png` | Browser tab icon |
| `apple-touch-icon.png` | Home-screen icon |
| `og-image.png` | 1200×630 banner shown in link previews and with shared results |

There is no build step. The site is plain HTML served by GitHub Pages.

## Adding or editing puzzles

Puzzles live in `games.csv`, which you can edit in Excel, Google Sheets, or Numbers and save (or download) as CSV. Each puzzle takes **four rows**, one per group:

| Column | What goes in it |
|---|---|
| `Game` | Puzzle number (the same on all four rows) |
| `Category` | The group’s name, shown when it is solved |
| `Entry1`–`Entry4` | The four books, authors, or terms in the group |
| `Difficulty` | Easy, Moderate, or Difficult |
| `Fact1`–`Fact3` | Literary facts or quotations. All three appear under the finished shelves; one is picked at random for the results screen and shared results, where it becomes a “Did you know that…?” question. Quotations written as “…” — Speaker appear only under the shelves |
| `Hint1`–`Hint3` | Hints for the first three groups, in row order |
| `Card1`, `Note1` … `Card3`, `Note3` | The card catalogue: three entries from the puzzle, each with a short note |

Notes:

- Facts, hints, and card catalogue notes are read from the **first row** of each puzzle, so they can simply be repeated on all four rows.
- Hint 1 goes with the group in row 1, Hint 2 with row 2, and Hint 3 with row 3. A hint disappears once its group is solved.
- Spell each `Card` exactly as it appears in the puzzle’s entries, or its note won’t show. Use no more than two cards from one group, and keep notes under about 75 characters. If a puzzle has no notes, the Ask the Librarian button doesn’t appear.
- Group colors follow row order: yellow, blue, green, then navy.
- Any puzzle without exactly four groups of four entries is skipped (a warning appears in the browser console).
- Puzzles play in number order. After the last one, the schedule starts over at the first. See [Choosing when a puzzle releases](#choosing-when-a-puzzle-releases).

To check a puzzle before it goes live, add `?game=` and its number to the address, for example
`https://cbcarey.github.io/onlyconnect/?game=12`. Previews do not count toward statistics.

## Adding a new puzzle

1. Open `games.csv` in Excel, Google Sheets, or Numbers.
2. Add **four rows** at the bottom, one per group, all with the same `Game` number. Use the next unused number (currently **261**) unless you want it to release sooner. See [Choosing when a puzzle releases](#choosing-when-a-puzzle-releases).
3. Fill in the category, four entries, difficulty, three facts or quotations, three hints, and three card catalogue notes, as described above.
4. Save it as CSV, keeping the header row and the column order:
   - **Excel:** File → Save As → *CSV UTF-8*
   - **Google Sheets:** File → Download → *Comma-separated values (.csv)*
   - **Numbers:** File → Export To → CSV, with text encoding *Unicode (UTF-8)*
5. Upload the new `games.csv` to this repository (**Add file → Upload files**, then **Commit changes**). The site updates within a few minutes.
6. Check it at `https://cbcarey.github.io/onlyconnect/?game=261` (use your puzzle’s number). This preview works before the release date, and it doesn’t count toward statistics.

## Choosing when a puzzle releases

The schedule runs in each player’s browser. There is no server or timer to start or stop, so uploading files never pauses it. Three things decide what appears:

- **The release days:** Monday through Friday (`releaseDays` in `index.html`).
- **The position of each puzzle** when the puzzles are sorted by their `Game` number. The first puzzle is Game #1, the second is Game #2, and so on. Slots follow position, not the number itself.
- **The player’s own date.** A new puzzle appears at midnight in each player’s time zone and stays until the next release day.

The [release calendar](#release-calendar) below shows the week and day for every slot.

### Put a puzzle in a specific upcoming slot (recommended)

Swap it in, so nothing else moves:

1. Find the slot you want in the release calendar, for example **Game #10**.
2. Give the puzzle now numbered **10** the next unused number at the end (for example **261**) on all four of its rows. It moves to the end of the queue.
3. Give your new puzzle the number **10** on all four of its rows.
4. Preview it with `?game=10`, then upload `games.csv`.

### Insert a puzzle and push the rest back

Give the new puzzle a decimal number, such as **10.5**, to place it between 10 and 11. Every later puzzle moves back one release date. Only do this when every puzzle after it is still unreleased.

### Add a puzzle to the end of the queue

Use the next unused number. It releases after all the others (Game #261 is the Monday of week 53).

### Things to avoid once the game is live

- **Don’t insert, delete, or renumber puzzles at or before today’s game.** That changes today’s puzzle and the Past Games archive, and players’ saved progress on the shifted games starts over.
- **Don’t change the categories or entries of a released puzzle.** Players who already played it lose their saved progress for that game (their overall stats stay). Fixing a typo in a hint, fact, or note is fine.
- **Don’t change `startDate` or `releaseDays` mid-cycle.** Either one renumbers every game and clears every player’s saved games and statistics. To restart on purpose, see [Starting a new cycle](#starting-a-new-cycle).
- **Keep the queue full.** After the last puzzle, the schedule starts over at Game #1.

## Release calendar

Week 1 begins on `startDate`, which should be a Monday. The 260 puzzles fill 52 weeks, and Friday’s puzzle stays up through the weekend. Right now the `Game` numbers in `games.csv` run 1–260 with no gaps, so slot *N* is the puzzle numbered *N*.

<details>
<summary><b>Weeks 1–52</b> (Games #1–#260)</summary>

| Week | Mon | Tue | Wed | Thu | Fri |
|---|---|---|---|---|---|
| 1 | #1 | #2 | #3 | #4 | #5 |
| 2 | #6 | #7 | #8 | #9 | #10 |
| 3 | #11 | #12 | #13 | #14 | #15 |
| 4 | #16 | #17 | #18 | #19 | #20 |
| 5 | #21 | #22 | #23 | #24 | #25 |
| 6 | #26 | #27 | #28 | #29 | #30 |
| 7 | #31 | #32 | #33 | #34 | #35 |
| 8 | #36 | #37 | #38 | #39 | #40 |
| 9 | #41 | #42 | #43 | #44 | #45 |
| 10 | #46 | #47 | #48 | #49 | #50 |
| 11 | #51 | #52 | #53 | #54 | #55 |
| 12 | #56 | #57 | #58 | #59 | #60 |
| 13 | #61 | #62 | #63 | #64 | #65 |
| 14 | #66 | #67 | #68 | #69 | #70 |
| 15 | #71 | #72 | #73 | #74 | #75 |
| 16 | #76 | #77 | #78 | #79 | #80 |
| 17 | #81 | #82 | #83 | #84 | #85 |
| 18 | #86 | #87 | #88 | #89 | #90 |
| 19 | #91 | #92 | #93 | #94 | #95 |
| 20 | #96 | #97 | #98 | #99 | #100 |
| 21 | #101 | #102 | #103 | #104 | #105 |
| 22 | #106 | #107 | #108 | #109 | #110 |
| 23 | #111 | #112 | #113 | #114 | #115 |
| 24 | #116 | #117 | #118 | #119 | #120 |
| 25 | #121 | #122 | #123 | #124 | #125 |
| 26 | #126 | #127 | #128 | #129 | #130 |
| 27 | #131 | #132 | #133 | #134 | #135 |
| 28 | #136 | #137 | #138 | #139 | #140 |
| 29 | #141 | #142 | #143 | #144 | #145 |
| 30 | #146 | #147 | #148 | #149 | #150 |
| 31 | #151 | #152 | #153 | #154 | #155 |
| 32 | #156 | #157 | #158 | #159 | #160 |
| 33 | #161 | #162 | #163 | #164 | #165 |
| 34 | #166 | #167 | #168 | #169 | #170 |
| 35 | #171 | #172 | #173 | #174 | #175 |
| 36 | #176 | #177 | #178 | #179 | #180 |
| 37 | #181 | #182 | #183 | #184 | #185 |
| 38 | #186 | #187 | #188 | #189 | #190 |
| 39 | #191 | #192 | #193 | #194 | #195 |
| 40 | #196 | #197 | #198 | #199 | #200 |
| 41 | #201 | #202 | #203 | #204 | #205 |
| 42 | #206 | #207 | #208 | #209 | #210 |
| 43 | #211 | #212 | #213 | #214 | #215 |
| 44 | #216 | #217 | #218 | #219 | #220 |
| 45 | #221 | #222 | #223 | #224 | #225 |
| 46 | #226 | #227 | #228 | #229 | #230 |
| 47 | #231 | #232 | #233 | #234 | #235 |
| 48 | #236 | #237 | #238 | #239 | #240 |
| 49 | #241 | #242 | #243 | #244 | #245 |
| 50 | #246 | #247 | #248 | #249 | #250 |
| 51 | #251 | #252 | #253 | #254 | #255 |
| 52 | #256 | #257 | #258 | #259 | #260 |

</details>

Week 53 starts over at Game #1 unless you add puzzles (the next one, Game #261, would be that Monday).

## Starting a new cycle

1. Set `startDate` in `index.html` to the Monday you want Game #1 to appear.
2. Set `START_DATE` in the newsletter script to the same date, then save it in Apps Script.
3. Upload `index.html`.

The first time each returning player visits after `startDate` or `releaseDays` changes, the game clears their saved games and statistics so they begin again with everyone else. Their chosen theme is kept. Before `startDate` arrives, visitors see a “Game #1 arrives…” page with a countdown and email sign-up. It takes its date from `startDate` and gives way to Game #1 by itself at midnight in each visitor’s time zone. `?game=` previews still work before launch.

## Settings

The settings are near the top of the script in `index.html`, under `CONFIG`:

| Setting | What it does |
|---|---|
| `startDate` | The Monday Game 1 goes live (`YYYY-MM-DD`). Changing it starts a new cycle |
| `releaseDays` | Days new games appear: `0` = Sunday … `6` = Saturday (currently `[1, 2, 3, 4, 5]`) |
| `maxMistakes` | Mistakes allowed per game |
| `siteUrl` | The game’s public address, used in shared results |
| `shareImage` | Banner shown with results and in copied results. If you replace `og-image.png`, raise the `?v=` number here and in the `og:image` tag so apps load the new banner |
| `social` | Links for the icons in the footer |
| `subscribeUrl` | Google Apps Script web app that collects email sign-ups |

## Testing locally

Browsers block the puzzle file when `index.html` is opened directly from your computer, so use a small local server. From the project folder:

```
python3 -m http.server
```

Then open <http://localhost:8000>.

## Publishing with GitHub Pages

1. Put all files at the top level of this repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, then select **main** and **/ (root)**.
3. The site appears at `https://cbcarey.github.io/onlyconnect/` within a few minutes.

## Invitation

To design a puzzle for “Only connect!”, test your ideas at [connectionsplus.io/create](https://connectionsplus.io/create). Create four groups of four that share something in common related to literature, then email your categories to craig.carey@usm.edu. We’d love to feature your puzzle in a future release!

## A Note to Teachers

“Only connect!” is a fun and engaging game to play in the English classroom. Students love designing puzzles and it encourages them to create different connections across authors, books, periods, genres, terms, and other literary categories. It’s also a fun way to review class material and kickstart critical thinking. Challenge your students to design a puzzle and submit it.

*“Live in fragments no longer.”* — E. M. Forster

## Credits

Designed and developed by **Dr. Craig Carey**, Associate Professor of English at The University of Southern Mississippi. Built with Claude Code.

Playtested by members of [USM Game Studies](https://usmgamestudies.itch.io/), a student group sponsored by the [School of Humanities](https://www.usm.edu/humanities/index.php).

- itch.io: [usmgamestudies.itch.io](https://usmgamestudies.itch.io/)
- Instagram: [@usm.lit.games](https://www.instagram.com/usm.lit.games/)
- GitHub: [cbcarey](https://github.com/cbcarey)

## License

[![CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)

“Only connect!” © 2027 by Craig Carey is licensed under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt it for non-commercial purposes, as long as you give credit.
