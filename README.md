# vj-system-assets

VJ visual assets (standalone HTML files) consumed via iframe by the bento VJ players.

## Used by

| Player | Repo | Mount point |
|---|---|---|
| Noriben | [okaki5959/vj-system](https://github.com/okaki5959/vj-system) | `./assets/` |
| Makunouchi | [okaki5959/vj-system-makunouchi](https://github.com/okaki5959/vj-system-makunouchi) | `./assets/` |
| Katsuju (planned) | — | `./assets/` |

Each player adds this repo as a git submodule at `./assets/`. Vercel performs the recursive clone at build time.

## Adding a new visual

1. Drop the new HTML file into the root of this repo.
2. Commit and push.
3. In each player repo: `git submodule update --remote assets && git add assets && git commit -m "bump assets"`
4. Add the filename to that player's `VJ_FILES` array (with `?scene=N` if it has multiple scenes).

## Structure

Flat layout — every visual lives at the repo root. No subfolders. Visuals are self-contained HTML (Three.js / p5.js / canvas) with no external dependencies.

## Commercial swap

For a sale-ready build, point the player's submodule to a different assets repo (e.g. `vj-system-assets-commercial`) containing only licensable visuals.
