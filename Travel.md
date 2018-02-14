## Arena Distance Metric
Arena uses the following approximation of the linear distance between two points:
``` ruby
dx <- abs( x1 - x2 )
dy <- abs( y1 - y2 )
dist <- max(dx, dy) + min(dx, dy) / 4
```

## Local and Global coordinates
Each destination has its global coordinates, which point to the corresponding pixel on the world map.
``` ruby
local2global(x, y, rect) <-
   gX <- (x*((rect.width*100)/320))/100+rect.left
   gY <- (y*((rect.height*100)/200))/100+rect.top
   return gX, gY
```
`rect` is taken from the province header in `CITYDATA.0x`.

## Intercity travel
Travel distance shown is arenaDist(start, destination) * 20 km.

``` ruby
function getQuarter(x,y) <-
   for province in Provinces
      if (x,y) in province.Rectangle then
         localx, localy <- global2local( x, y, province.Rectangle)
         quarter <- province.id * 4
         if localx >= 160 then quarter <- quarter + 1
         if localy >= 100 then quarter <- quarter + 2
         return quarter 

x1, y1 <- local2global( startCity.XY )
x2, y2 <- local2global( destinationCity.XY )
points <- getBresenhamLine( x1, y1, x2, y2 )
totalTime <- 0
foreach x, y in points
   month <- GameMonth()
   month <- ( month + totalTime / 3000 ) mod 12
   quarter <- getQuarter(x, y)
   weather <- Weather[quarter]
   terrain <- getTerrain(x, y)
   speed <- speedTable[month][terrain]*weatherMod[month][weather]
   time <- 2000 / speed
   totalTime <- totalTime + time
travelDays <- totalTime / 10
if travelDays < 1 then travelDays <- 1
if travelDays > 2000 then travelDays <- 2000

if travelDays > 20 then
   travelDays <- travelDays + rnd(10) - 5
```

Ranger PCs adjust the calculated travel time according to their level.

## Tables
`speedTable @428c6` 7 arrays of 12 bytes, for each climate.

`weatherMod @4291a` 5 arrays of 12 bytes, for each weather. The value of 0 represents 100.