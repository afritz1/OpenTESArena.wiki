# Arena Random Generator
This generator controls most of procedural world generation in Arena.

```
seed <- 123456  # (unsigned 32-bit)

srand(X) <-
   seed <- X

rnd() <-
   seed = seed * 7143469
   return (seed>>16)&0xFFFF
```

# City Templates
There are 7 templates for each type of city, 5 for land-locked cities and two for coastal ones.

```
templateCount <- cityid in coastalCities ? (isCity(cityid) ? 3 : 2) : 5
templateId <- cityId mod templateCount
templateName <- format("%s%d.MIF", baseName, templateId + 1)
```

`baseName` is one of `city, cityw, town, townw, village, villagw`

Each of 7 template ids is associated with a _reserved block list:_ 1 => (15,20), 2 => (12,14,15,17), 5 (water1) => (29,33,34,35), 6 => (33,34,35), 7 (`cityw3`) => (4,5,11,17). Other lists are empty.

# City Plans
Cities are constructed from a square array of blocks, numered right-to-left, top-bottom. The cities are 6\*6, Towns 5\*5, and Villages 4\*4

```
# block types

EMPTY=0
RESERVED=1
EQUIPMENT=2
MAGEGUILD=3
NOBLEHOUSE=4
TEMPLE=5
TAVERN=6
SPACER=7
HOUSES=8

# helper functions

placeBlock(blockType) <-
   do
      pos <- rnd() mod SIZE
   while plan[pos] != EMPTY
   plan[pos] <- blockType

SIZE <- N*N
plan <- [EMPTY]*SIZE

citySeed <- (cityX << 16) + cityY
srand(citySeed)

for block in reservedBlocks
   plan[block] <- RESERVED

placeBlock(EQUIPMENT)
placeBlock(MAGEGUILD)
placeBlock(NOBLEHOUSE)
placeBlock(TEMPLE)
placeBlock(TAVERN)
placeBlock(SPACER)

remainder <- countof EMPTY in plan
while remainder > 0
   random <- rnd()
   if random <= 0x7333 then placeBlock(HOUSES)
   elseif random <= 0xA666 then placeBlock(TAVERN)
   elseif random <= 0xCCCC then placeBlock(EQUIPMENT)
   elseif random <= 0xE666 then placeBlock(TEMPLE)
   else placeBlock(NOBLEHOUSE)
   remainder <- remainder - 1
```

# Building a City
Each city template has its unique point where the layout begins.

It is important to preserve the random number generator state after generating the plan.

```
X <- startX
Y <- startY

for block in plan
   if block = RESERVED then continue
   blockCode <- ("eq","mg","nb","tp","tv","ts","bs")[block-2]
   variationCount <- (13,11,10,12,15,11,20)[block-2]
   rotation <- ("a","b","c","d")[rnd() mod 4]
   variation <- rnd() mod variationCount
   if variation = 0 then variation <- variation + 1
   blockName <- format("%sBD%d%s.MIF", blockCode, variation, rotation)
   load blockName and merge it with the template at (X, Y)
   X <- X + 20
   if row ended
      X <- startX
      Y <- Y + 20
```

# TODO
* Address of the coastal city list
* Other addresses
* Layouts' reserved block list and starting point addresses