# capybaragacha
A cozy capybara-themed gacha RPG.

## How to play
Open `index.html` in any web browser (double-click it). No install needed. Progress saves in your browser.

The game is in toon-shaded 3D using [three.js](https://threejs.org/) (loaded from a CDN, so you need an internet connection). If 3D can't load, it falls back to the flat 2D art.

- **Summon:** spend yuzu on ×1 (100) or ×10 (1,000) summons. A yuzu drops into the hot spring and the cards flip over.
- **Capys:** see your collection, filter by rarity or element, and tap a capy to level it up or add it to your team.
- **Adventure:** pick a stage on the map and lead a team of 3 in turn-based battles against pelicans. Each capy can Attack, use its Skill (recharges in 3 rounds), or Guard. Earn up to 3 stars per stage. Every 5th stage is a boss. Auto-battle is available.
- **Quests:** goals that pay out yuzu when you finish them.
- **Hot spring:** the button at the top fills with free yuzu over time. Tap it to collect.

## Rarities and rates
| Rarity | Rate | Capybaras |
|---|---|---|
| Common | 60% | Classic, Sleepy, Muddy, Yuzu, Snacky, Mochi, Toasty, Bubble |
| Rare | 25% | Baby, Bath, Ducky, Blossom, Froggy, Berry |
| Epic | 10% | Ninja, Wizard, Knight, Chef, Viking, Pirate |
| Legendary | 4% | King, Astro, Dragon, Sakura |
| Mythic | 1% | Watermelon (rate up), Cosmic, Sunbeam |

- A 10-pull always includes at least one Rare or better.
- Lucky meter: every 60 summons without a Legendary or Mythic guarantees one.
- Extra copies raise a capy's **bond**: +10% stats and +5 level cap each.

## Elements
Water beats Sun, Sun beats Leaf, Leaf beats Water. Hitting a weakness does 1.5× damage.

All art is built in code: 3D models from simple shapes, with 2D SVG art as a fallback.
