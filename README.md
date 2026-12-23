<div align="center">

# 🕹️ Daniel's Arcade

**All of Daniel's games in one place — with coins you earn by playing, a shop, skins, abilities, titles, codes, quests, accounts and a lotto.**

<a href="https://github.com/danielzhao80-maker/daniels-arcade/archive/refs/heads/main.zip"><img src="https://img.shields.io/badge/Download-ZIP-2ea44f?style=for-the-badge&logo=github&logoColor=white" alt="Download" height="44"></a>
&nbsp;
<a href="https://danielzhao80-maker.github.io/daniels-arcade/"><img src="https://img.shields.io/badge/Play-Online-e74c3c?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Play online" height="44"></a>

</div>

## Summary

- **8 games** to launch from one page: Monster Attack!, REBUILD, Buckshot Roulette, Track Run, Learn English, Island Clash, Summoner Battles and Sketch Strike
- 🪙 Earn coins just by playing, then spend them in the 🛒 shop on themes, avatars, titles, skins and ⚡ abilities
- 🏅 Achievements and secret titles in every game, 🔐 quests, 🎁 codes and a 🎟️ lotto
- 🎉 Six events: 🎃 Halloween, 🎄 Christmas, 💘 Valentine's, 🌸 Spring Fling, ☀️ Summer Solstice and 🍂 Autumn Harvest

## Play it on your computer

1. Press **Download** above (or the green **Code** button → **Download ZIP**).
2. Unzip it.
3. Open **`index.html`** in Chrome.

Part of [🕹️ Daniel's Arcade](https://danielzhao80-maker.github.io/daniels-arcade/).

---

One place for all of Daniel's games — **Monster Attack!**, **REBUILD**, **Buckshot Roulette**,
**Track Run**, **Learn English**, **Island Clash**, **Summoner Battles** and **Sketch Strike** — with play-time coins, a shop, skins, abilities, codes,
quests and accounts.

## Open it

Double-click **`Open Arcade.command`** — or go to **http://localhost:4173/games/arcade/**.

The arcade runs through **Nullp** (the `Nullp-AI` folder next to this one). Nullp starts by
itself when you log in to the Mac, so the link just works. Opening `index.html` as a plain file
also works, but then Nullp, accounts and some saving features are off.

## Coins 🪙

- **1 play coin for every 15 minutes** of play inside the arcade.
- Time only counts while a game is open, the window is in front, and you aren't idle
  (5 minutes with no input pauses it).
- Up to **24 play-time coins a day**. Codes give coins too. The wallet has no limit.

## 🛒 Shop

| Tab | What's in it |
|---|---|
| Themes, Avatars, Titles | how the arcade looks, and your name badge |
| ⚡ Abilities | small boosts for each game, levels 1–5 — switch up to **3 on per game** in the ⚡ bar on the left of a game |
| Gun / Ability Skins, Backgrounds | 20 each; they show up in Monster Attack!, Buckshot and REBUILD (gun skins colour the gun itself) |
| Game money (inside a game) | trade coins for 🍖 flesh, 🔷 Core Shards, 🎁 bonus items or ❤️ extra lives — up to **20 coins a day per game** |
| 🎁 Codes (arcade only) | 30 codes; finding all of them unlocks the 🕵️ Secret Agent pack |

## 🏅 Special titles

| Title | How to get it |
|---|---|
| 🏆 Champion | win Buckshot 10 times in a row, then wear the **Shadow** gun skin |
| ⚡ Fast Comebacker | win a REBUILD battle after your base dropped to **1 HP** |
| ⚔️ Revenge | die to the ☠️ **Reaper** in Monster Attack!, then beat it in your **very next** match |

## 🔐 Quests → 🛠️ Admin Panel

The quests are hidden: open **Shop → 🎁 Codes** and click the invisible **bottom-left corner**.

1. **Hard Quest** — play time, codes, abilities, shopping and reporting a 🐞 bug.
2. **Medium Quests** — first find the hidden secret near spawn in Monster Attack!'s 🔮
   **Astral Temple**. Reward: 15 coins, 🔮 Astral Seeker and 🔮 Astral Oracle.
3. **Easy Quest** — unlock the three special titles above.
4. **🛠️ Admin Panel** — coins, items, abilities, Free Shop, Super Mode, Infinite Coins, codes,
   bug reports. Owners can skip the quests.

## 👤 Accounts

**Log in** in the top bar. While logged in, everything — arcade progress and the games' progress —
saves to your account automatically. Accounts live on this Mac in `~/.daniels-arcade/`
(never on GitHub). Don't reuse a password from another website.

## 🐞 Bugs

**🐞 Bug** in the top bar sends a report. Crashes inside a game are caught automatically. Reports
show up in the Admin Panel.

## For developers

- `index.html` — the arcade page. `arcade-shop.js` — the shared shop; Monster Attack!,
  Buckshot, REBUILD, Island Clash, Summoner Battles and Sketch Strike each carry a **copy**. After editing it run:
  `for d in monster-city shooting-game/public rebuild island-clash summon-battlers sketch-strike; do cp arcade-shop.js ../$d/; done`
- Tests: `npm install && node tools/test-arcade-page.js` here in `arcade/` (the hub page + shop),
  `node tools/test-arcade.js` in `rebuild/` and `shooting-game/`, and the `tools/*.js` tests in
  `monster-city/`.
- Accounts: `Nullp-AI/arcade-accounts.js`. Nullp auto-start: `~/Library/LaunchAgents/com.daniel.nullp.plist`.

## Play online (GitHub Pages)

| Version | Link |
|---|---|
| 🕹️ Normal (events follow the calendar) | https://danielzhao80-maker.github.io/daniels-arcade/normal/ |
| 🎃 Halloween (always on) | https://danielzhao80-maker.github.io/daniels-arcade/halloween/ |
| 🎄 Christmas (always on) | https://danielzhao80-maker.github.io/daniels-arcade/christmas/ |
| 💘 Valentine's (always on) | https://danielzhao80-maker.github.io/daniels-arcade/valentine/ |
| 🌸 Spring Fling (always on) | https://danielzhao80-maker.github.io/daniels-arcade/spring/ |
| ☀️ Summer Solstice (always on) | https://danielzhao80-maker.github.io/daniels-arcade/summer/ |
| 🍂 Autumn Harvest (always on) | https://danielzhao80-maker.github.io/daniels-arcade/harvest/ |

The arcade remembers the version you opened last (Monster Attack! uses the same switch). Online there
is no Nullp server, so accounts, the bug inbox and Nullp's AI answers only work on the home computer.
On this Mac, the `Arcade 1 - Normal`, `Arcade 2 - Halloween`, `Arcade 3 - Christmas`, `Arcade 4 - Valentine's`,
`Arcade 5 - Spring Fling`, `Arcade 6 - Summer Solstice` and `Arcade 7 - Autumn Harvest` shortcuts open
this computer's arcade first (each with its own save), then the home Wi-Fi, then the online site.

## 🎉 Events by date

🎃 Halloween 1 Oct – 7 Nov · 🎄 Christmas 1 Dec – 7 Jan · 💘 Valentine's 1 – 21 Feb · 🌸 Spring Fling 20 Mar – 30 Apr ·
☀️ Summer Solstice 20 Jun – 31 Jul · 🍂 Autumn Harvest 22 Sep – 7 Nov. In October Halloween and Autumn Harvest are both on:
a 🔄 button on the event box (and in Monster Attack!'s event menu) switches between them in every game
(`monster_attack_event_pick`). `monster_attack_event_force` still forces one event, or `off`.

## 🏝️ Island Clash (in `island/`)

Build up your island — Town Hall, gold mines, lumber mills, quarries, storage, barracks, archer towers, cannons,
wizard towers and walls — upgrade everything (up to Town Hall 8) and train an army (warriors, archers, giants, mages).
Raid computer islands offline, or tap **Fight online** and share the 5-letter code: you and a friend attack each
other's real islands at the same time and whoever destroys more wins. Online: https://danielzhao80-maker.github.io/daniels-arcade/island/
Codes (the 🎁 bar at the top, each once per island): ISLAND, COCONUT, ROCKSOLID, TREASURE, PIRATE, ARCHERS, KRAKEN, DANIEL, SHARK,
PALMTREE, VOLCANO, MERMAID, CAPTAIN, GOLDRUSH, LUMBERJACK, STONEAGE, TSUNAMI, ARMADA, WIZARDS, TITANS.
Tests: `node tools/test-island.js`.
