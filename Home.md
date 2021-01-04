## What is OpenTESArena?
OpenTESArena is an open-source engine re-implementation for "The Elder Scrolls: Arena" by Bethesda Softworks, being developed from scratch in modern C++. It requires a copy of the original game data from either the floppy disk version (available on the official website [here](https://elderscrolls.bethesda.net/en/arena)) or the CD version in order to play.

Early on, documentation about Arena's technical details was either hard to find or non-existent, but thanks to the efforts of several contributors, this wiki now contains a large collection of information regarding all aspects of the game, and continues to be revised from time to time.

The Arena manual is also an excellent resource for understanding the game's rules and design. However, not all of the stated values are accurately reproduced in-game. Therefore, the behavior of the original executable is preferred for tie-breaking and new quality-of-life changes are based off of it as well.

## Scope

This is a rough list of features acting as the long-term roadmap. Features may be added, removed, or iterated on as time goes by, so they might come and go from here depending on how the project is progressing. Of course the higher priority items like the renderer, data formats, level data, etc. are to be done first, and the more gameplay-focused items like NPC interaction and spells are to be done afterwards.

#### Renderer
- [x] Walls
- [x] Floors and ceilings
- [x] Raised platforms
- [x] Diagonal walls
- [x] Edges
- [x] Chasms
- [x] Doors (swinging, raising, sliding)
- [x] Transparent walls
- [x] Fading walls
- [x] Sprites
- [x] Transparent sprites
- [x] Lights
- [x] Night light textures
- [x] Distant sky (mountains, sun, clouds, stars)
- [x] Water and lava
- [x] Y-shearing

#### Renderer optimizations
- [ ] Back-to-front transparent voxel rendering
- [ ] Loop unrolling
- [ ] Nearest-neighbor mipmapping
- [x] Occlusion buffer
- [ ] Projected vertex reuse
- [ ] SSE2
- [ ] Struct of arrays format
- [ ] Wall texture rotation

#### Data formats
- [x] CEL (character question sky animations)
- [x] CFA (entity and spell animations)
- [x] CIF (various textures)
- [x] COL (palettes)
- [x] DAT (font files)
- [x] DFA (static entity animations)
- [x] EXE unpacking
- [x] FLC (cinematics)
- [x] IMG (various textures)
- [x] INF (map info)
- [x] MIF (map data)
- [x] RCI (water/lava)
- [x] RMD (wilderness map data)
- [x] SET (wall textures)
- [x] VOC (sound)
- [x] XMI/XFM (music)

#### Level data
- [x] Voxel data
- [x] Sprite data
- [x] Sound/text triggers
- [ ] Miscellaneous (locked doors, spawn locations, loot locations, ...)
- [x] Main quest locations
- [x] Interior locations
- [x] Interior <-> interior transitions
- [x] Interior <-> exterior transitions
- [x] Exterior <-> wilderness transitions
- [x] Premade cities
- [x] City generation
- [x] Dungeon generation
- [x] Wilderness generation
- [x] City building names
- [x] Wilderness building names

#### Gameplay
- [x] Automap
- [ ] Automap notes
- [ ] Character creation
- [x] Character classes
- [ ] Character stats/traits/specials
- [ ] Cinematics
- [x] Cinematic voice (CD version only)
- [x] Clicking in game world
- [ ] Collision detection
- [ ] Jumping
- [ ] Swimming
- [ ] Chasm climbing
- [ ] Inventory
- [ ] Items (equipment, potions, quest items, ...)
- [ ] Journal
- [ ] Hostile NPCs
- [x] Wandering NPCs
- [x] Periodic creature sounds
- [ ] NPC name generation
- [ ] NPC conversations
- [ ] NPC services (bartender, blacksmith, priest, wizard)
- [ ] NPC color variation
- [ ] Crime (lockpicking, pickpocketing, guards)
- [x] Melee weapon animations
- [x] Ranged weapon animation
- [ ] Main quest
- [ ] Random quests
- [ ] Holidays
- [ ] Camping
- [x] World map locations
- [x] Province map searching
- [x] Fast traveling
- [x] City entrance jingle
- [ ] Spells
- [ ] Weather (rain, snow)
- [ ] Saving/loading

#### Other
- [x] Modern interface mode
- [x] Options menu
- [x] 3D sound
- [x] Floppy version support
- [x] CD version support
- [ ] Original save support
- [ ] Key bindings
- [ ] Localization