## Project Background
OpenTESArena is an open-source engine re-implementation for "The Elder Scrolls: Arena" by Bethesda Softworks, being developed from scratch in modern C++. It requires a copy of the original game data available for free on [Steam](https://store.steampowered.com/app/1812290/The_Elder_Scrolls_Arena/), [GOG](https://www.gog.com/en/game/the_elder_scrolls_arena), or the [Bethesda website](https://elderscrolls.bethesda.net/en/arena) in order to play.

When work started in 2016, technical documentation about Arena was very hard to find, but thanks to the efforts of several contributors, this wiki now contains a valuable library of information regarding all aspects of the game, and continues to be revised from time to time.

Arena's manual is an excellent resource for understanding the game's rules and design. However, not all stated values are accurately reproduced in-game, and as such, the behavior of the executable is preferred for decision-making, and new quality-of-life changes are based off that as well.

This project is motivated by a desire to do good engine programming, avoid ancient APIs like OpenGL, and pursue unusual features like software rendering and ray tracing. The end goal is a complete experience for Arena that runs well on modern PCs.

## Progress
Last updated Aug 12 2026
- File formats: 95%
- World generation: 100%
- Collision detection: 85%
- Combat: 75%
- Items: 70%
- Spells: 10%
- NPC interaction: 75%
- Quests: 0%
- Cinematics: 10%
- Weather effects: 100%
- Save/load: 0%

## Roadmap

Features may come and go from here or be moved around depending on how the project is progressing. This list is not exhaustive.

### 0.19.0: Game saving, character class generation, and rowboats
- Loading/saving including classic save support
- Character class generation questions
- Item condition and repairing
- Prevent wandering citizens at night
- Automap notes and fog of war
- Store entrance messages
- Vehicle support (rowboats)

### 0.20.0: Spells and quests
- Spells
- Spellmaking
- Item enchantments
- Quests
- Main quest cinematics
- Artifact items
- Holidays
- Logbook
- Option for one visible enemy type like original game

### TBD/Wishlist
- Automap zoom-in/out
- Gamepad support
- Key rebinding
- Launcher application/better means of setting ArenaPaths in options (imgui?)
- Localization
- Occlusion culling to reduce draw calls (evolution of visibility quadtree)
- Save game versioning support
- UI scaling

## Project History

### Pre-0.12.0
- Support for all of the original game's major data formats
- City generation
- Wild generation
- Main quest dungeons

### 0.12.0 - Oct. 10, 2020
- Initial citizen spawning and color variation support
- Puddle reflections
- Voiced cinematic support (CD version only)
- Music library system (user-defined MIDI filenames in text file)
- City entrance jingle

### 0.13.0 - Mar. 28, 2021
- Chunk system to replace fixed-size game world ([#181](https://github.com/afritz1/OpenTESArena/issues/181))
- Texture system redesign to decouple SDL2 from texture management and allow future support for other image formats (PNG, etc.) ([#192](https://github.com/afritz1/OpenTESArena/pull/192))

### 0.14.0: Weather - Nov. 29, 2021
- Weather effects (rain, snow, thunderstorms), no screen-space fog
- Input system redesign (input listener registration, input action definitions, easier to add key rebinding later on) ([#219](https://github.com/afritz1/OpenTESArena/pull/219))
- UI system redesign (add UI texture handle allocation, UI building blocks like image texture functions, vector space geometry, anchoring, draw calls) ([#209](https://github.com/afritz1/OpenTESArena/pull/209), [#216](https://github.com/afritz1/OpenTESArena/pull/216), [#220](https://github.com/afritz1/OpenTESArena/pull/220))

### 0.15.0: Vanilla+ renderer - Aug. 5, 2024
- Classic 8-bit software renderer with modern enhancements (true 3D, custom scene graph, any screen resolutions, multi-threaded)

### 0.16.0: Minimum-playable starting dungeon - May 21, 2025
- Baseline combat functionality (basic stats, enemy death animations, no AI)
- Collision detection, jumping, swimming, climbing
- Baseline inventory functionality (open loot containers, pick up items)
- Door keys implementation (pick up key and open associated locked door)
- Movement sounds
- Citizen name generation

### 0.17.0: GPU renderer and geometry optimization - Sep. 30, 2025
- Vulkan renderer
- Mesh combining
- Tiled forward lighting to remove lights-per-mesh limit
- Classic heavy fog
- Puddle reflection performance fix

### 0.18.0: Combat, crime, and NPC services - Aug. 12, 2026
- Enemy combat AI
- Experience and leveling up
- Equip weapons and armor
- Thieving (pickpocketing and lockpicking)
- Enemy encounters
- Original loot generation
- Camping
- Merchant services (no spellmaking yet)
- NPC conversations
- Disease, paralysis, and intoxication
- UI system de-hardcoding