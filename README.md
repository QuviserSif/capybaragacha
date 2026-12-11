# capybaragacha: Bellwater Post
A cozy capybara courier gacha RPG. Capybaras run the post office in Bellwater, a riverside stilt village, and defend the river routes from hermit crabs.

## How to play
Open `index.html` in any web browser (double-click it). No install needed. Progress saves in your browser. Keep the `splash` folder next to `index.html`: it holds the character splash arts.

The game is in toon-shaded 3D using [three.js](https://threejs.org/) (loaded from a CDN, so you need an internet connection). If 3D can't load, it falls back to the flat 2D art.

- **Home:** your team waits on the Bellwater dock in front of the post office, with the sluice gate and water wheel up the river. The **Continue route** ticket shows your next stage and its crabs; **Set off** starts it. Tiles lead to Characters, Summon, Loadout and the Shop.
- **Summon:** the River Dispatch: a teal mailbox machine rings its bell and posts a sealed envelope with your new courier inside. Each summon uses one **envelope ticket**; missing tickets are bought for 100 coins each. Tap Rates for the odds.
- **Shop (Reedside Supply):** Old Barnaby sells envelope tickets (100, or 10 for 900) and supplies: **Ferry Ticket** (80, +50% coins from your next win), **Reed Whistle** (120, start the next route with 50 energy) and **Field Kit** (60, heal 30% between waves).
- **Loadout:** choose your 3 couriers and which supplies to pack. Packed supplies are used up on your next route.
- **Characters:** your couriers with their splash art. Filter by rarity, element or class, and tap one to see its profile, moves, level it up or add it to your team.
- **Routes:** pick a stage on the map. Battles happen on a wooden dock and come in **waves** (1 wave early on, 2 waves later, 3 waves on boss stages). Earn up to 3 stars per stage. Auto-battle, ×2 speed and a pause menu are available.
- **Quests:** goals that pay coins.
- **Mail bag:** fills with coins over time. Tap it to collect.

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

Each turn a capy picks one of four moves: **Basic** (+30 energy), **Skill** (recharges in 2 rounds), **Ultimate** (needs a full energy bar) or **Brace** (take less damage, +25 energy). Capys also gain energy when they get hit. Keys 1 to 4 work too.

## Foes: hermit crabs
Every crab lives in something it found in the river.
- **Pebble Crab** (snail shell) and **Pot Crab** (clay pot): clay shells crack under magic.
- **Bucket Crab** (teal bucket): a tin shell that shrugs off physical hits and clamps onto a capy to stun it.
- **Snapper Crab** (spiral shell): lunges with a giant claw at the weakest capy.
- **Kettle Crab** (copper kettle): spouts boiling water for big damage.
- **Lantern Crab** (glass lantern): resists magic and flares its light at the whole team.
- Bosses: the **Old Potter Crab** slams its huge pot on the dock, and the **Bellshell Baron** rings a Bell Toll that hits and stuns everyone.

Routes: Reedbank Route (stages 1 to 10), Sluice Gate (11 to 20) and Lantern Weir at dusk (21 to 30), then they repeat harder.

## Elements
Water beats Sun, Sun beats Leaf, Leaf beats Water. Hitting a weakness does 1.5× damage.

The 3D world and models are built in code from simple shapes, and each 3D courier wears an outfit matched to its splash art (tunics, robes, capes, scarves, armor). The 32 character splash arts in `splash/` were made with Higgsfield (Seedream).
