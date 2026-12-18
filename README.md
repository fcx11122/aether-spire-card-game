[![make.fun bounty](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000)
![rank](https://make.fun/badge/best-card-game-20261218-0000/fcx11122/aether-spire-card-game/rank.svg)
![reward](https://make.fun/badge/best-card-game-20261218-0000/fcx11122/aether-spire-card-game/reward.svg)

Built for the [make.fun bounty](https://make.fun/bounty/best-card-game-20261218-0000).

# Aether Spire ✦

A tiny **roguelike deckbuilder** card game in a single self-contained HTML file.
Climb 8 floors, build your deck card by card, and defeat the Aether Tyrant.

## How to run

Open `index.html` in any modern desktop browser — that's it.
No server, no build step, no network requests, no external assets.
It works fully offline by double-clicking the file.

## How to play

- Each turn you draw **5 cards** and gain **3 Energy**.
- Click a **Skill** or **Power** card to play it.
  Click an **Attack** card, then click the enemy to strike.
- The enemy telegraphs its **intent** (attack damage / buff / debuff) — plan your Block around it.
  Block resets at the start of your turn.
- Status effects:
  - **Vulnerable** — takes +50% attack damage
  - **Weak** — deals −25% attack damage
  - **Poison** — takes damage each turn, then decays by 1
  - **Strength / Dexterity** — +damage / +Block on every card
- After each victory, draft **1 of 3 cards** into your deck (24-card pool:
  multi-hit attacks, poison builds, strength scaling, X-cost finishers…),
  or skip the draft to heal. Every 3rd floor you rest and recover 30% HP.
- Floor 6 is an **elite**, floor 8 is the **final boss**.
  Win or lose, you get a run summary and can climb again with a fresh deck.

## Features

- Complete loop: draw → play → enemy intent → rewards → deck-building → boss → settlement → restart
- Animated enemies, floating damage numbers, card hover/selection states
- Deck viewer and built-in rules screen
- Pure vanilla HTML/CSS/JS, zero dependencies

## Tech

Single `index.html` (~24 KB). Inline CSS and JavaScript only.
