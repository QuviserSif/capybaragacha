# capybaragacha
A cozy capybara-themed gacha RPG.

## How to play
Open `index.html` in any web browser (double-click it). No install needed. Progress saves in your browser.

The game is in toon-shaded 3D using [three.js](https://threejs.org/) (loaded from a CDN, so you need an internet connection). If 3D can't load, it falls back to the flat 2D art.

- **Home:** your team hangs out in a 3D hot-spring village. Tap a capy to see it. A big Play button starts your next stage, and tiles lead to Summon, Capys, Quests and the hot spring. A dock at the bottom switches screens.
- **Summon:** spend yuzu on ×1 (100) or ×10 (1,000) summons. A yuzu drops into the hot spring and the cards flip over.
- **Capys:** see your collection, filter by rarity, element or class, and tap a capy to see its moves, level it up or add it to your team.
- **Adventure:** pick a stage on the map and lead a team of 3 into a full-screen battle against pelicans and jaguars. Earn up to 3 stars per stage. Every 5th stage is a boss. Auto-battle and ×2 speed are available.
- **Quests:** goals that pay out yuzu when you finish them.
- **Hot spring:** the button at the top fills with free yuzu over time. Tap it to collect.

## Rarities and rates
| Rarity | Rate | Capybaras |
|---|---|---|
| Common | 60% | Classic, Sleepy, Muddy, Yuzu, Snacky, Mochi, Toasty, Bubble, Shelly |
| Rare | 25% | Baby, Bath, Ducky, Blossom, Froggy, Berry, Archer, Nurse |
| Epic | 10% | Ninja, Wizard, Knight, Chef, Viking, Pirate, Samurai |
| Legendary | 4% | King, Astro, Dragon, Sakura, Frost |
| Mythic | 1% | Watermelon (rate up), Cosmic, Sunbeam |

- A 10-pull always includes at least one Rare or better.
- Lucky meter: every 60 summons without a Legendary or Mythic guarantees one.
- Extra copies raise a capy's **bond**: +10% stats and +5 level cap each.

## Classes and moves
Every capy stands on two legs, holds its own item (the Viking has a big sword, the Watermelon Capy carries a whole watermelon) and has a class:

| Class | Strength | Skill | Ultimate |
|---|---|---|---|
| Tank | 1.5× HP | Taunt and shield the team (40% less damage this round) | Leap and slam every foe, then a 70% team shield and taunt |
| Physical | 1.15× attack | Jump attack for 2.2× damage | Three-hit combo for 4.5× damage |
| Magic | 1.2× attack | Blast every foe for 1.1× | Meteors on every foe for 2.3× |
| Healer | Support | Heal the team 25% | Heal 50%, revive knocked-out capys and clear stuns |

Each turn a capy picks one of four moves: **Basic** (+30 energy), **Skill** (recharges in 2 rounds), **Ultimate** (needs a full energy bar) or **Guard** (take less damage, +25 energy). Capys also gain energy when they get hit. Keys 1 to 4 work too.

## Foes
- **Sunny Beach:** pelicans. They take extra damage from magic. The Admiral Pelican boss uses Wing Gust on the whole team.
- **Jungle River:** jaguars. They shrug off physical hits. Jaguars pounce on the weakest capy, Shadow Jaguars resist magic and cast area bolts, and the Jaguar King roars to hit and stun everyone.
- **Stormy Cove:** a mix of both.

## Elements
Water beats Sun, Sun beats Leaf, Leaf beats Water. Hitting a weakness does 1.5× damage.

All art is built in code: 3D models from simple shapes, with 2D SVG art as a fallback.
