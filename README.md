# “Only connect!”

**A literature-themed puzzle and matching game inspired by the New York Times game Connections.**
Play it at **[cbcarey.github.io/onlyconnect](https://cbcarey.github.io/onlyconnect/)**

> “Only connect! … Live in fragments no longer.”
> — E. M. Forster, *Howards End* (1910)

![“Only connect!” banner](og-image.png)

Each puzzle hides four groups of four among sixteen books. A group might include writers from the same movement, characters from a single book, related literary terms, and other curious or concealed patterns. New puzzles arrive every **Monday, Wednesday, and Friday**.

## How to play

- Pick four books, then tap **Submit**. A red bookmark indicates each pick.
- Get it right and the group is bound together with its category.
- You can make **four mistakes** before the game ends.
- Stuck? Tap a manicule ☞ beside the board for a hint. Hints appear in a notebook below the board.
- Some books could fit more than one group. Work out which fits where!

## Features

- A new puzzle every Monday, Wednesday, and Friday, with a countdown to the next one
- Three hints per puzzle and “One away…” feedback
- Statistics and streaks, saved in each player’s own browser
- **Past Games** archive for catching up on missed puzzles
- **Share** button (or click the share card): copies the game number, a literary fact or quotation, the banner, and a link (opens the share menu on phones, where the link shows as a preview card)
- Link previews with a banner image when the address is posted on social media
- Email sign-up for new-puzzle announcements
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
| `games.csv` | The puzzles, hints, and facts |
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
| `Fact1`–`Fact3` | Literary facts or quotations; one is picked at random for the results screen and shared results |
| `Hint1`–`Hint3` | Hints for the first three groups, in row order |

Notes:

- Facts and hints are read from the **first row** of each puzzle, so they can simply be repeated on all four rows.
- Hint 1 goes with the group in row 1, Hint 2 with row 2, and Hint 3 with row 3. A hint disappears once its group is solved.
- Group colors follow row order: yellow, blue, green, then navy.
- Any puzzle without exactly four groups of four entries is skipped (a warning appears in the browser console).
- Puzzles play in number order. After the last one, the schedule starts over at the first. See [Choosing when a puzzle releases](#choosing-when-a-puzzle-releases).

To check a puzzle before it goes live, add `?game=` and its number to the address, for example
`https://cbcarey.github.io/onlyconnect/?game=12`. Previews do not count toward statistics.

## Adding a new puzzle

1. Open `games.csv` in Excel, Google Sheets, or Numbers.
2. Add **four rows** at the bottom, one per group, all with the same `Game` number. Use the next unused number (currently **86**) unless you want it to release sooner. See [Choosing when a puzzle releases](#choosing-when-a-puzzle-releases).
3. Fill in the category, four entries, difficulty, three facts or quotations, and three hints, as described above.
4. Save it as CSV, keeping the header row and the column order:
   - **Excel:** File → Save As → *CSV UTF-8*
   - **Google Sheets:** File → Download → *Comma-separated values (.csv)*
   - **Numbers:** File → Export To → CSV, with text encoding *Unicode (UTF-8)*
5. Upload the new `games.csv` to this repository (**Add file → Upload files**, then **Commit changes**). The site updates within a few minutes.
6. Check it at `https://cbcarey.github.io/onlyconnect/?game=86` (use your puzzle’s number). This preview works before the release date, and it doesn’t count toward statistics.

## Choosing when a puzzle releases

The schedule runs in each player’s browser. There is no server or timer to start or stop, so uploading files never pauses it. Three things decide what appears:

- **The release days:** Monday, Wednesday, and Friday (`releaseDays` in `index.html`).
- **The position of each puzzle** when the puzzles are sorted by their `Game` number. The first puzzle is Game #1, the second is Game #2, and so on. Slots follow position, not the number itself.
- **The player’s own date.** A new puzzle appears at midnight in each player’s time zone and stays until the next release day.

The [release calendar](#release-calendar) below shows the date for every slot.

### Put a puzzle in a specific upcoming slot (recommended)

Swap it in, so nothing else moves:

1. Find the slot you want in the release calendar, for example **Game #10**.
2. Give the puzzle now numbered **10** the next unused number at the end (for example **86**) on all four of its rows. It moves to the end of the queue.
3. Give your new puzzle the number **10** on all four of its rows.
4. Preview it with `?game=10`, then upload `games.csv`.

### Insert a puzzle and push the rest back

Give the new puzzle a decimal number, such as **10.5**, to place it between 10 and 11. Every later puzzle moves back one release date. Only do this when every puzzle after it is still unreleased.

### Add a puzzle to the end of the queue

Use the next unused number. It releases after all the others (Game #86 is Wednesday, July 7, 2027).

### Things to avoid once the game is live

- **Don’t insert, delete, or renumber puzzles at or before today’s game.** That changes today’s puzzle and the Past Games archive, and players’ saved progress on the shifted games starts over.
- **Don’t change the categories or entries of a released puzzle.** Players who already played it lose their saved progress for that game (their overall stats stay). Fixing a typo in a hint or fact is fine.
- **Don’t change `startDate` or `releaseDays`.** Either one renumbers every game.
- **Keep the queue full.** After the last puzzle, the schedule starts over at Game #1.

## Release calendar

Dates for each slot, with Game #1 launching Saturday, December 19, 2026, and new games every Monday, Wednesday, and Friday. Right now the `Game` numbers in `games.csv` run 1–85 with no gaps, so slot *N* is the puzzle numbered *N*.

<details>
<summary><b>Slots 1–85</b> (current puzzles, through July 5, 2027)</summary>

| Game # | Release date |
|---|---|
| 1 | Sat, Dec 19, 2026 (launch) |
| 2 | Wed, Dec 23, 2026 |
| 3 | Fri, Dec 25, 2026 |
| 4 | Mon, Dec 28, 2026 |
| 5 | Wed, Dec 30, 2026 |
| 6 | Fri, Jan 1, 2027 |
| 7 | Mon, Jan 4, 2027 |
| 8 | Wed, Jan 6, 2027 |
| 9 | Fri, Jan 8, 2027 |
| 10 | Mon, Jan 11, 2027 |
| 11 | Wed, Jan 13, 2027 |
| 12 | Fri, Jan 15, 2027 |
| 13 | Mon, Jan 18, 2027 |
| 14 | Wed, Jan 20, 2027 |
| 15 | Fri, Jan 22, 2027 |
| 16 | Mon, Jan 25, 2027 |
| 17 | Wed, Jan 27, 2027 |
| 18 | Fri, Jan 29, 2027 |
| 19 | Mon, Feb 1, 2027 |
| 20 | Wed, Feb 3, 2027 |
| 21 | Fri, Feb 5, 2027 |
| 22 | Mon, Feb 8, 2027 |
| 23 | Wed, Feb 10, 2027 |
| 24 | Fri, Feb 12, 2027 |
| 25 | Mon, Feb 15, 2027 |
| 26 | Wed, Feb 17, 2027 |
| 27 | Fri, Feb 19, 2027 |
| 28 | Mon, Feb 22, 2027 |
| 29 | Wed, Feb 24, 2027 |
| 30 | Fri, Feb 26, 2027 |
| 31 | Mon, Mar 1, 2027 |
| 32 | Wed, Mar 3, 2027 |
| 33 | Fri, Mar 5, 2027 |
| 34 | Mon, Mar 8, 2027 |
| 35 | Wed, Mar 10, 2027 |
| 36 | Fri, Mar 12, 2027 |
| 37 | Mon, Mar 15, 2027 |
| 38 | Wed, Mar 17, 2027 |
| 39 | Fri, Mar 19, 2027 |
| 40 | Mon, Mar 22, 2027 |
| 41 | Wed, Mar 24, 2027 |
| 42 | Fri, Mar 26, 2027 |
| 43 | Mon, Mar 29, 2027 |
| 44 | Wed, Mar 31, 2027 |
| 45 | Fri, Apr 2, 2027 |
| 46 | Mon, Apr 5, 2027 |
| 47 | Wed, Apr 7, 2027 |
| 48 | Fri, Apr 9, 2027 |
| 49 | Mon, Apr 12, 2027 |
| 50 | Wed, Apr 14, 2027 |
| 51 | Fri, Apr 16, 2027 |
| 52 | Mon, Apr 19, 2027 |
| 53 | Wed, Apr 21, 2027 |
| 54 | Fri, Apr 23, 2027 |
| 55 | Mon, Apr 26, 2027 |
| 56 | Wed, Apr 28, 2027 |
| 57 | Fri, Apr 30, 2027 |
| 58 | Mon, May 3, 2027 |
| 59 | Wed, May 5, 2027 |
| 60 | Fri, May 7, 2027 |
| 61 | Mon, May 10, 2027 |
| 62 | Wed, May 12, 2027 |
| 63 | Fri, May 14, 2027 |
| 64 | Mon, May 17, 2027 |
| 65 | Wed, May 19, 2027 |
| 66 | Fri, May 21, 2027 |
| 67 | Mon, May 24, 2027 |
| 68 | Wed, May 26, 2027 |
| 69 | Fri, May 28, 2027 |
| 70 | Mon, May 31, 2027 |
| 71 | Wed, Jun 2, 2027 |
| 72 | Fri, Jun 4, 2027 |
| 73 | Mon, Jun 7, 2027 |
| 74 | Wed, Jun 9, 2027 |
| 75 | Fri, Jun 11, 2027 |
| 76 | Mon, Jun 14, 2027 |
| 77 | Wed, Jun 16, 2027 |
| 78 | Fri, Jun 18, 2027 |
| 79 | Mon, Jun 21, 2027 |
| 80 | Wed, Jun 23, 2027 |
| 81 | Fri, Jun 25, 2027 |
| 82 | Mon, Jun 28, 2027 |
| 83 | Wed, Jun 30, 2027 |
| 84 | Fri, Jul 2, 2027 |
| 85 | Mon, Jul 5, 2027 |

</details>

<details>
<summary><b>Slots 86–130</b> (for new puzzles, through October 18, 2027)</summary>

| Game # | Release date |
|---|---|
| 86 | Wed, Jul 7, 2027 |
| 87 | Fri, Jul 9, 2027 |
| 88 | Mon, Jul 12, 2027 |
| 89 | Wed, Jul 14, 2027 |
| 90 | Fri, Jul 16, 2027 |
| 91 | Mon, Jul 19, 2027 |
| 92 | Wed, Jul 21, 2027 |
| 93 | Fri, Jul 23, 2027 |
| 94 | Mon, Jul 26, 2027 |
| 95 | Wed, Jul 28, 2027 |
| 96 | Fri, Jul 30, 2027 |
| 97 | Mon, Aug 2, 2027 |
| 98 | Wed, Aug 4, 2027 |
| 99 | Fri, Aug 6, 2027 |
| 100 | Mon, Aug 9, 2027 |
| 101 | Wed, Aug 11, 2027 |
| 102 | Fri, Aug 13, 2027 |
| 103 | Mon, Aug 16, 2027 |
| 104 | Wed, Aug 18, 2027 |
| 105 | Fri, Aug 20, 2027 |
| 106 | Mon, Aug 23, 2027 |
| 107 | Wed, Aug 25, 2027 |
| 108 | Fri, Aug 27, 2027 |
| 109 | Mon, Aug 30, 2027 |
| 110 | Wed, Sep 1, 2027 |
| 111 | Fri, Sep 3, 2027 |
| 112 | Mon, Sep 6, 2027 |
| 113 | Wed, Sep 8, 2027 |
| 114 | Fri, Sep 10, 2027 |
| 115 | Mon, Sep 13, 2027 |
| 116 | Wed, Sep 15, 2027 |
| 117 | Fri, Sep 17, 2027 |
| 118 | Mon, Sep 20, 2027 |
| 119 | Wed, Sep 22, 2027 |
| 120 | Fri, Sep 24, 2027 |
| 121 | Mon, Sep 27, 2027 |
| 122 | Wed, Sep 29, 2027 |
| 123 | Fri, Oct 1, 2027 |
| 124 | Mon, Oct 4, 2027 |
| 125 | Wed, Oct 6, 2027 |
| 126 | Fri, Oct 8, 2027 |
| 127 | Mon, Oct 11, 2027 |
| 128 | Wed, Oct 13, 2027 |
| 129 | Fri, Oct 15, 2027 |
| 130 | Mon, Oct 18, 2027 |

</details>

If you change `startDate` or `releaseDays`, these dates no longer apply.

## Settings

The settings are near the top of the script in `index.html`, under `CONFIG`:

| Setting | What it does |
|---|---|
| `startDate` | The day Game 1 goes live (`YYYY-MM-DD`) |
| `releaseDays` | Days new games appear: `0` = Sunday … `6` = Saturday (currently `[1, 3, 5]`) |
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

To design a puzzle for “Only connect!”, test your ideas at [connectionsplus.io/create](https://connectionsplus.io/create). Create four groups of four that share something in common, then email your categories to craig.carey@usm.edu. We’d love to feature your puzzle in a future release!

## A Note to Teachers

“Only connect!” is a great game to play in the classroom. Students love designing puzzles and it encourages them to create different connections across authors, books, periods, genres, terms, and other literary categories. It’s also a fun way to review class material and kickstart critical thinking.

*“Live in fragments no longer.”* — E. M. Forster

## Credits

Designed and developed by **Dr. Craig Carey**, Associate Professor of English at The University of Southern Mississippi. Built with Claude Code.

Playtested by members of [USM Game Studies](https://usmgamestudies.itch.io/), a student group sponsored by the [School of Humanities](https://www.usm.edu/humanities/index.php).

- itch.io: [usmgamestudies.itch.io](https://usmgamestudies.itch.io/)
- Instagram: [@usm.lit.games](https://www.instagram.com/usm.lit.games/)
- GitHub: [cbcarey](https://github.com/cbcarey)

## License

[![CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)

“Only connect!” is licensed under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt it for non-commercial purposes, as long as you give credit.
