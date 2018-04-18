## Camera height
* Normal: 60
* Levitating: (to do)
* In a chasm: -80
* Swimming, interior: -25
* Swimming, interior, boat: -10
* Swimming, cities: -50
* Swimming, wilderness: -10
* Swimming, wilderness, boat: -1

## Falling and climbing
* Fall speed: `2^(2+(frame/2))`, player is attracted to the block center by 16 units/frame.
* Climbing speed: 6

## Speed
* Base speed: `(((pc.attr[SPEED]*20)/256)*(256-pc.encumbranceMod))/256 + 20`
* Speed: `baseSpeed`
* Turn speed: `baseSpeed/2 + 13`
* NPC speed: `baseSpeed` calculated w/o `encumbranceMod`

## Movement
**Forward/backward/left/right**
``` ruby
dist <- speed
if backward then dist <- dist / 2
if pc.swimming and not pc.inBoat then
if pc.race == ARGONIAN then dist <- dist / 2 else dist <- dist / 4
pc.move(<corresponding angle>, dist * speedMod)
endif
```
`speedMod` is a proportion of the click location to the movement screen zone.

TODO: speedMod from the keyboard movement

**Turning**
``` ruby
if pc.paralyzed then return
delta <- turnSpeed
if pc.swimming and not pc.race == ARGONIAN then delta <- delta / 2
pc.angle <- pc.angle ± delta * speedMod
```
