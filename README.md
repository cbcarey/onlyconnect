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
- Light and dark themes, phone and desktop layouts, and reduced-motion support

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
- Puzzles play in number order. After the last one, the schedule starts over at the first.

To check a puzzle before it goes live, add `?game=` and its number to the address, for example
`https://cbcarey.github.io/onlyconnect/?game=12`. Previews do not count toward statistics.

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

To design a puzzle for “Only connect!”, test your ideas at [connectionsplus.io/create](https://connectionsplus.io/create). Create four groups of four that share something in common, then email your categories to craig.carey@usm.edu. We’d love to feature your puzzle in a future edition of “Only connect!”

## Note to Teachers

“Only connect!” is a fun game to play in the classroom. Students love puzzles, and puzzle design is a creative way to review any class material. It encourages students to find and create different connections across authors, books, periods, genres, concepts, and other literary categories. It’s also a great way to kickstart critical thinking.

*“Live in fragments no longer.”* — E.M. Forster

## Credits

Designed and developed by **Dr. Craig Carey**, Associate Professor of English at The University of Southern Mississippi. Built with Claude Code.

Playtested by members of [USM Game Studies](https://usmgamestudies.itch.io/), a student group sponsored by the [School of Humanities](https://www.usm.edu/humanities/index.php).

- itch.io: [usmgamestudies.itch.io](https://usmgamestudies.itch.io/)
- Instagram: [@usm.lit.games](https://www.instagram.com/usm.lit.games/)
- GitHub: [cbcarey](https://github.com/cbcarey)

## License

[![CC BY-NC 4.0](https://licensebuttons.net/l/by-nc/4.0/88x31.png)](https://creativecommons.org/licenses/by-nc/4.0/)

“Only connect!” is licensed under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt it for non-commercial purposes, as long as you give credit.
