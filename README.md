# 11AA Football Playoff Watch

**Live site:** [11aafootballplayoffwatch.vercel.app](https://11aafootballplayoffwatch.vercel.app)

An interactive playoff tracker for South Dakota Class 11AA high school football. It reproduces the official seed-point standings, rates every team from game margins, and simulates the rest of the season thousands of times to estimate each team's chances of making the playoffs, hosting a first-round game, and winning the state title. Visitors can pick game winners or enter hypothetical scores and watch the standings, ratings and odds update instantly.

It tracked the 2026 season with weekly score updates through the end of the regular season and the final eight-team bracket.

## Features

- **Live standings** using the official SDHSAA seed-point formula, including the undefeated bonus and the full tiebreaker sequence.
- **Playoff odds** for every team (make the playoffs, host, reach the final, win the title), plus each team's range of likely seeds.
- **"What if" scenarios.** Click a team to pick a winner, or add a final score. The ratings refit from that score, so every other game's odds shift with it. Any scenario can be shared as a link.
- **Team pages:** remaining schedule with the seed points each result is worth, a seed-distribution chart, and a "who to root for" list ranking which other games matter most to that team.
- **Big games:** the remaining games that would change the playoff field the most.
- **Projected bracket** with win probabilities and projected margins for each quarterfinal.
- **Results entry for the editor:** type scores or upload the weekly spreadsheet, preview the effect before publishing, then publish an update.
- Works on phones and supports dark mode.

## How it works

### Seed points
Each game earns points based on the opponent's winning percentage (50/47/44/41 for a win, 39/36/33/30 for a loss, by opponent tier). A team's seed-point average is its total divided by games played, and undefeated teams earn +1 per game. The top 8 make the playoffs and the top 4 host. Ties are broken by head-to-head, undefeated record, games played, wins, losses, common opponents, and opponents' seed points, as in the official rules.

### Team ratings
Each team gets a power rating, solved iteratively from every scoring margin in the data:

- Home field is worth 3 points, and margins are capped at 42 so blowouts don't dominate.
- A light prior keeps ratings stable early in the season.
- Teams from other classes start from half their average scoring margin plus a class adjustment. This anchors 11AA teams' games against out-of-class opponents.
- Ratings are recalculated in the browser every time a score changes.

### Simulation
- **Win probabilities:** each unplayed game's win probability comes from the rating gap plus home field, passed through a normal distribution (σ = 15 points).
- **Season simulation:** the rest of the season is simulated 4,000 times with a seeded random number generator, so results are reproducible. Each run recomputes the full standings with tiebreakers and plays out the 1-8, 4-5, 3-6, 2-7 bracket.
- **Big games:** a game's importance is its uncertainty × how much its outcome swings playoff chances.

## Technical highlights

- **No dependencies, no build step:** a single self-contained HTML/CSS/JavaScript file that runs entirely in the browser. The only external code is a spreadsheet parser, loaded on demand when a file is uploaded.
- **Updates as you type:** the rating fit, standings and 4,000 season simulations rerun in the browser after every pick or score, with no server.
- **Self-publishing page:** the page carries a template of its own source, so publishing an update rebuilds the page with the new results embedded.
- **Shareable state:** picks and hypothetical scores are encoded into a compact URL fragment, so scenario links need no server.
- **Data pipeline:** weekly results come from an Excel workbook (scores plus standings for out-of-class opponents). A Python script and the in-page importer apply them the same way, including reconciling out-of-class records with games already on the schedule.
- **Deployment:** Git and GitHub, deployed automatically to Vercel on every push.

## Project structure

```
index.html                               The entire app: markup, styles, logic, and embedded season data
2026-27_Football_Schedules_fixed.xlsx    Source schedules, scores and out-of-class standings
.gitattributes                           Keeps the page byte-for-byte so its embedded template stays valid
```

## Running locally

Open `index.html` in a browser. To save picks between visits, serve it over HTTP instead (browsers block saved data on pages opened as local files):

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.
