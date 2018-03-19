## Dialog variables
```
%a    ???
%adj  NPC name adjective (same structure as the prefix)
%adn  ???
%adv  NPC name adverb (same structure as the prefix)
%amn  ???
%an   ???
%at   ???
%art  current artifact name
%apr  artifact province name
%arc  ???
%ba   ???
%ccs  current MQ city
%ccl  current MQ dungeon
%cn   ???
%cn2  ???
%cp   current MQ province
%ct   current city type
%da   ???
%de   ???
%des  NPC description (same structure as the prefix)
%di   direction to dlgPoint
%dit  ???
%doc  ???
%ds   ???
%du   ???
%dnl  first word of %nc value
%ef   ???
%en   ???
%fq   ???
%fn   ???
%g    he/she/it depending on dlgGender
%g2   him/her/it depending on dlgGender
%g3   his/her/its depending on dlgGender
%hp   ???
%hc   player's home city
%hod  nearest holiday string: random normalized #169+holidayId
%jok  joke: random normalized #363
%lp   current province
%mi   ???
%mn   ???
%mpr  province where the artifact map is
%mqt  ???
%mt   ???
%n    ???
%nap  artifact price
%nc   ???
%ncl  ???
%ne   ???
%nh   nearest holiday name
%nhd  nearest holiday date, without the year
%nr   (same as %ne)
%nt   ???
%o    ???
%oap  ???
%oc   ???
%omq  ???
%opp  ???
%oth  oath: random line from oaths[prov]. prov is the current province or random if imp. city
%pcn  PC full name. Sets dlgGender
%pcf  PC first name. Sets dlgGender
%pre  NPC name prefix (from a special data structure)
%qc   ???
%qt   ???
%qf   ???
%qmn  ???
%r    ???
%ra   PC race
%rcn  random city-state name in the current province
%rf   ruler first name, or "Uriel Septim" if Imp. city
%rpn  random province name
%sn   ???
%st   "war/peace" based on algorithm
%suf  NPC name suffix (same structure as the prefix)
%t    ruler title
%tan  $dlgDungeonName
%tc   ???
%tem  ???
%tg   ???
%ti   (same as %du)
%tl   ???
%tq   ???
%tt   ???
```

_Random string_ is a random &-delimited piece of the dialog string with the given id. _Normalized_ means that all whitespace (including line breaks) is collapsed to single spaces.

TODO: document algorithms and npc/quest variables

### War/Peace
```
loc <- currentCity.quarter
seed1 <- currentCity.seed
seed2 <- (seed1 & 0xFF) + (weather[loc] & 7)
seed <- (seed1 & 0xFFFFFF00) | (seed2 & 0xFF)
srand(seed)
return state[rnd() & 1]
```
Those strings are stored in `szlist @3D63C`.

### Descriptions
Description strings for NPCs are stored in the following structure:
```
BYTE x, y;
szlist strings;
```
The `strings` array has x + 2y elements. The first `x` elements are gender-neutral, followed by `y` male and `y` female strings.
