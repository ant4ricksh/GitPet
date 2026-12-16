# GitPet — your virtual coding companion

**Play it live: https://ant4ricksh.github.io/GitPet/**

GitPet is a virtual pixel kitten that grows as you contribute code to
GitHub. Coding progress becomes a game: commit, earn XP, watch the cat
evolve.

## How it works

1. Enter a GitHub username (it starts on `ant4ricksh` — use **Switch profile**
   to change it). No password or account access needed.
2. GitPet fetches the public commit count from the GitHub REST API
   (`search/commits?q=author:<username>`).
3. Every commit earns **10 XP**. Every **100 XP** (10 commits) raises
   your pet's level.
4. The pet evolves as levels go up.

| Commits | Level | Evolution |
| --- | --- | --- |
| 0–9 | 1 | Tiny kitten |
| 10–19 | 2 | Curious kitten |
| 20–29 | 3 | Explorer cat with scarf |
| 30+ | 4+ | Royal cat with crown |

Levels keep increasing after level 4; there are currently four visual
stages.

### Example

25 public commits → 250 XP total → **level 3**, 50/100 XP into the
level, 5 commits to level 4. Five more commits and the cat gets its
crown.

## What you can do

- Rename your pet (click its name; saved per profile)
- Click the pet to make it jump
- Toggle sound effects
- Sync manually, or let it auto-sync every 10 minutes while the page
  is open and visible
- Download the source — the whole app is one `index.html`

Only GitHub commits raise the level. Clicking, refreshing and playing
give no XP, and repeated syncs never double-count: the level is
computed directly from the public commit count GitHub returns. If new
commits appeared since your last visit, GitPet tells you how much XP
they earned.

## Honest limits

- Public commits only. Private-repo and non-default-branch commits may
  not appear in GitHub's commit search, and search results can lag
  behind new pushes.
- Unauthenticated GitHub API use is rate-limited (search: 10
  requests/minute), so very frequent manual syncs can be refused for a
  bit. The app says so instead of failing silently.
- Profile name, pet name and last-seen commit count are saved in
  `localStorage`. Nothing else is stored or sent anywhere.

## Technology

| Technology | Purpose |
| --- | --- |
| HTML | Page structure |
| CSS | Design and responsive layout |
| JavaScript | Game logic and XP calculation |
| Canvas API | Pixel art and animation (hand-drawn sprite, drawn in code) |
| GitHub REST API | Fetching the public commit count |
| LocalStorage | Saving profile, pet name and last count |

## Run locally

Open `index.html` in a modern browser. No build step, no dependencies,
no API key.

## License

MIT — see [LICENSE](LICENSE).
