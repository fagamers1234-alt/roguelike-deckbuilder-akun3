# Deck of the Deep

![Bounty](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)
![Rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/fagamers1234-alt/roguelike-deckbuilder-akun3/rank.svg)
![Reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/fagamers1234-alt/roguelike-deckbuilder-akun3/reward.svg)

An original roguelike deckbuilder built for the [make.fun best roguelike deckbuilder game bounty](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600).

## How to play

Dive through 7 floors of a sunken map — battles, an elite, rest sites and a shrine — then defeat **The Drowned King** to win the run.

- **Map:** pick your path through branching rooms; the run ends at the boss on floor 7
- **Combat:** each turn gives you **3 Energy** and **5 cards** — click a card to play it; watch the enemy's **intent** to see exactly what it will do next
- **Deck:** after every victory, add **1 of 3 cards** to your deck; rest to heal 25 HP or sharpen a card (+3 damage / +3 Block)
- **Cards:** attacks, blocks, card draw, hexes and energy powers — 14 card types, upgrades included
- **Relics:** 5 named relics earned from elites — Coral Charm, Kraken's Eye, Anchor of the Deep, Pearl of Calm and Tidecaller's Charm — shown as chips in the HUD
- **Boss:** The Drowned King on floor 7, with a big health bar and a telegraphed heavy attack — watch his intent!
- **Score:** kills, cards played, turns fought, gold earned and final deck size on the end screen

## Run it

Static files only — no build step, no network:

```sh
# serve game/ with any static server, then open http://localhost:8080
node serve.mjs   # serves game/ on :8080 (dev helper in this repo)
```

Or open `game/index.html` through any static HTTP server. `?seed=<number>` in the URL plays a fixed map layout (handy for replays and screenshots). Keyboard: 1–9 plays a card, Space ends the turn.

## Layout

- `game/index.html` + `game/style.css` — page, HUD, map and card styling
- `game/game.js` — the whole game: seeded RNG, map generation, turn-based combat, rewards, rest, events, end screens
- `main.ts` — hand-in program: copies `game/` and `screenshots/` to `/output` and writes `dossier.json`
- `vendor/makefun-game.ts` — the kit's dossier library, unchanged

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Run it twice: both runs must write byte-identical output.
