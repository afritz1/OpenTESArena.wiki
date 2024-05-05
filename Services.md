The `venueSeed` below is a 4-byte value formed as `XX YY mm nn`, where `X` and `Y` are the door block coordinates, and `m` and `n` are the indices of the name components. (TODO: example)

## Tavern services

### Drinks
Each drink bought increases a counter by 1. If the counter becomes greater than the character's alcohol tolerance (calculated based on their current endurance), the character becomes drunk. The counter probably was supposed to decrease by 1 every hour, but the function that handles incorrectly lowers the counter by 1 every minute (it appears to be a leftover from when the game had four playable characters, as it tries to iterate over 4 sets of counters. The data in the released game doesn't match this and it ends up decreasing the player's drink count while trying to decrease the "remaining minutes until removing the next drink" counter for character 2). The strength of the effect on the player's attributes is also bugged. It is probably supposed to depend on the drink price, but the drink ID is fetched incorrectly because instead of using the player's selection from the list, the alcohol tolerance value is used.

Additionally, there may be another mistake. The alcohol tolerance is calculated as Current Endurance / 25 (12 for Bretons), but whoever wrote the code may have forgotten or not known that the endurance value is not the one shown in the character sheet (0 to 100), but the internal one (0 to 256). According to the Arena manual a value of 50 for an attribute is supposed to be that of an average person, and with 50 endurance on the 100-based scale it would take 3 drinks for non-Bretons to get drunk (tolerance = 50 / 25 = 2), which is more realistic than the 256-based version, in which it takes 6 drinks (tolerance = 128 / 25 = 5).

``` ruby
srand(venueSeed)
list <- []
entries <- []
for i <- 0, 9
   do
      r <- rnd(16) # 0..15, apparently another bug and 0x15 was meant
   while r in list
   list.append(r)
   name <- drinks[r]
   price <- adjustHoliday(drinkPrice[r], 1) # service
   listEntry <- sprintf(priceFmt, price, name)
   entries.append(listEntry)
```

```
if pc.race == BRETON then X <- 12 else X <- 25
limit <- pc.stat[END]/X
if drinksConsumed > limit then
   applyDrunkenness(pc, drinkPrice[id])
   pc.recalcStats()
endif

applyDrunkenness(npc, magn) <-
   magnitude <- magn * 5
   if npc.race == BRETON then duration <- 120 else duration <- 60
   npc.addEffect(<DRUNK with +magnitude to STR, WIL, END, LUC and -magnitude to INT, AGI, SPD, PER>)
```

`drinks` is a `szlist @4153E`. `drinkPrice` is a byte array `@41614`. `priceFmt` is a string `@46797`, `"\t200%u gp\n%s"`

## Temple services

### Blessing
``` ruby
cost <- adjustHoliday((pc.level + 1) * 5, 4)
if donate >= pc.gold then
   pc.gold <- pc.gold - donate
   magnitude <- donate / cost
   globalBlessing <- globalBlessing + hexPercent(magnitude)
endif
```
`globalBlessing` is set to 0 each new week.

### Healing
``` ruby
if pc.curHP == pc.maxHP then
   response <- sprintf(healNoNeed, pc.name)
   return
endif
price <- adjustHoliday((pc.level + 1) * 15, 1)
templeConfirmation <- sprinf(templeConf, price)
if askYesNo(templeConfirmation) then
   # remove price gold etc
   response <- sprintf(healOK, pc.name)
   showMessage(response)
   pc.curHP <- pc.maxHP
endif
```

`templeConf` is a string `@46A2D`. `healOK` is `@46942`. `healNoNeed` is `@46959`.