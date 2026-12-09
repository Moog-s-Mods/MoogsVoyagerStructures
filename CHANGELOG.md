# Changelog

---

## [5.2.1]

### Added
- Now works on Minecraft 26.4

---

## [5.2.0]

### Added
- Chests can hold maps that lead to the rarest Voyager structures
  - The Cartographer Tower's map chests can hold maps to the Cathedral, the Crystal, the Jungle Tower, the Red Tower and the Floating Islands
  - Book chests in houses can hold a map to the Cartographer Tower
  - Rich houses can hold a map to the Crystal, pillager chests one to the Red Tower, ponds one to the Ocean Tower, the Ocean Tower's treasure one to the Jungle Tower, and the Cathedral's rare chests one to the Large Floating Island
- The Cartographer Tower's map chest now always holds a blank map
- The railway station now has track running out from both ends, standing on wooden pillars where it crosses water
- Added advancements for finding Voyager Structures landmarks, from the Cartographer's Tower and the Cathedral to the Ocean Tower and the floating islands

### Fixed
- Chests on Minecraft 26.3 now give full stacks and enchanted items, the same as on older versions
- Most structures now generate on Forge for Minecraft 1.21 and on early Forge builds for 1.21.1
- Paths and small decorations now follow the ground instead of hanging off cliffs
- The crimson enchanting table now looks the same on every version
- Rocks, wells, ponds, lanterns and other small open structures no longer erase parts of structures they overlap
- Large buildings and ruins no longer hang out over rivers and lakes
- The bamboo cart no longer generates on water
- Chests that couldn't be opened because of a block above them now open
- The large warped tower no longer generates on steep hillsides

### Changed
- Now requires Moog's Structure Lib 4.1.0 or newer
- The floating island, the large warped tower and the benches now have themed loot
- Warped houses are a little more common
- Prismarine houses now generate on any land, not only beaches

---

## [5.1.3] - 2026-09-25

### Fixed
- Structures no longer cluster right around world spawn
- Villagers now pick up food, so they can restock and breed
- Chests and barrels roll fresh loot in every world instead of the same items each time
- A few chests in the cathedral that always spawned empty now have loot

---

## [5.1.2] - 2026-09-17

### Added
- Minecraft 26.3 support

---

## [5.1.1] - 2026-09-02

### Fixed
- The Ocean Tower no longer crashes the game as it generates

### Changed
- The Ocean Tower now turns up in any ocean rather than only the deep ocean, and guardians defend it

---

## [5.1.0] - 2026-08-31

### Added
- Proper loot for the Ocean Tower and the Red Tower
- Golden apples, enchanted golden apples and iron blocks to rare chests
- Loot to the small oak pond
- More mobs across various structures
- Preview buttons for every structure in the Moog's Structure Library config screen

### Fixed
- The small ship now generates on water as it should
- The lil house, the second medium igloo and one cathedral corridor now generate
- Spruce dead trees, desert wells and snowy wells now generate
- Villagers are back in the barn, and every cart now carries a wandering trader
- Bees now stay at the bee dome instead of flying off the moment it generates
- Chests and barrels that were handing out the same fixed items now roll random loot again
- The Red Tower is far easier to find
- Books in lecterns are readable again, and mobs no longer throw errors
- The barn's lightning rod now looks right on older versions
- The pack now loads on Minecraft 26.1.2 and newer

### Changed
- Mobs are placed by the jigsaw system now, so they vary from structure to structure instead of being identical every time.
  - Villagers and wandering traders will always have fresh trades
  - Mobs with variants will spawn as a random variant for example, foxes, dogs, sheep etc
- Spawners fill themselves in when a structure generates, making them easily customisable through datapacks and more reliable across mc versions
- Rare chests hand out at most two diamond tools or armour pieces instead of loads
- The Ocean Tower is mostly prismarine now, with diamond blocks left as the rare highlight
- The Ocean Tower now sits partially buried instead of on top of terrain.
- Now requires Moog's Structure Library 3.0.0 or newer
- Grass blocks under structures swapped for structure voids so they blend into any biome
- Both cherry trees are built from natural blocks only
- Every structure has been rebuilt for each Minecraft version it supports, fixing a range of small visual and loading problems

---

## [5.0.14] - 2026-06-21

### Changed
- mc 26.2 support
- Removed mineshaft as it has been moved to MMR, [link](https://www.curseforge.com/minecraft/mc-mods/mmr-moogs-mineshafts-reimagined)
- Removed end scraps and end wells as they have been moved to MES, [link](https://www.curseforge.com/minecraft/mc-mods/moogs-end-structures)
- Removed grass blocks and dirt from lots of structures so they blend more in with various biomes

### Added
- Added houses: 
  - diorite_and_deepslate_house
  - diorite_tower
  - mud_brick_house_1
  - prismarine_house_1
  - prismarine_house_2

---

## [5.0.12] - 2026-05-22

_Pending. Update this header date and replace this line with the actual changes before tagging._

---

## [5.0.11] - 2026-05-22

### Changed
- Versioned structures now have a defined path for Minecraft 26.1–26.1.2, so the game stops logging "no version mapping matched" warnings and no longer falls back to an older structure template.

---

## [5.0.10] - 2026-05-11

### Changed
removed spawn overrides from mineshaft structure

---

## [5.0.9] - 2026-05-01

### Fixed
- `minecraft:iron_chain` replaced with `minecraft:chain` in pre-1.21.9 structure variants for azelea house, large floating island, large warped tower, big oak tree, small ship, and nether well

### Changed
- All empty and hardcoded containers now have loot tables assigned
- Added new `pond` and `end_scraps` loot tables

---

## [5.0.8] - 2026-04-20

### Fixed
- Cherry, crimson, mangrove, and dark oak biome tags now resolve correctly on 1.21.3-1.21.4

---

## [5.0.7] - 2026-04-20

### Fixed
- Mineshaft now generates properly

### Changed
- Mineshaft is now half as rare

---

## [5.0.6] - 2026-04-20

### Fixed
- Fixed chain renamed issues for 1.21.9+
- Fixed template pool elements using wrong type field (element_type)
- Repaired a few cathedral NBTs
- Repaired various structures
- Fixed mod icon not displaying in Mod Menu

### Changed
- Added description and links to mod metadata

---
