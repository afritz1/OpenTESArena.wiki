## Dungeon loot

### Loot zones
```
0  Generic
1  Palace (not available)
2  Nobles' houses
3  Dungeons
4  Towers and Crypts
5  Wilderness (unused?)
```
Each zone type corresponds to a `DWORD` array `@44150`. Those are chances for generating a particular class of loot.

### Loot generation
The maximum number of loot heaps is `max(len(level.targets), 1)`.

Generating a particular heap (same algorithm for preplaced heaps in the MQ dungeons, mutatis mutandis):
``` ruby
chance <- chances[zoneType]
classes <- []
for i <- 0, 3
   if rnd() < <i-th byte in chance> then classes.append(True) else classes.append(False)
do
   id <- rnd() mod len(level.targets)
while id in seen
seen.append(id)
coord <- level.targets[id].pos
if classes[0] then lootitem <- generateGold()
addLootItem(currentFloor, coord, lootitem)
if classes[1] then lootitem <- generateMagicPotion()
addLootItem(currentFloor, coord, lootitem)
if classes[2] then lootitem <- generateArmorWeapon()
addLootItem(currentFloor, coord, lootitem)
if classes[3] then lootitem <- generateMagicArmorWeapon()
addLootItem(currentFloor, coord, lootitem)
```

Loot items are a combination of an inventory item, an amount of gold, associated with a certain floor and coordinates.

### Loot flat selection
```
if classes[0] and not (classes[1] or classes[2] or classes[3]) then
   it <- 3
else
   it <- rnd(4, 7)
endif
```

## Creature loot

## Magic item generation