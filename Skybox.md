## Mountains and clouds
``` ruby
placeSkyboxStatics(num, template, pos, var, randomht) <-
   for i <- 0, num
      x <- rnd() mod var
      if x==0 then x<-var
      < format x as 2 decimal digits and insert them into template at pos >
      <load image>
      if randomht then
         yPos <- rnd() mod 64
         < set Y image parameter to yPos >
      endif
      angle <- rnd() mod 512 # Arena angle units
      < place the image at angle >

if currentCity.tileset==TEMPERATE then
   template <- "temp00.img"
   pos <- 4
   var <- 10
else if currentCity.tileset==DESERT then
   template <- "desert0.img"
   pos <- 6
   var <- 4
else # MOUNTAIN
   template <- "mount000.img"
   pos <- 6
   var <- 11
endif
seed <- currentCity.seed
srand(seed)
nMount <- (rnd() mod 4) + 2
placeSkyboxStatics(nMount, template, pos, var, false)

if weather==0 then # clear
   seed <- getRandomSeed() + (currentDay mod 32)
   srand(seed)
   placeSkyboxStatics(7, "cloud00.img", 5, 17, true)
endif
```

## Morrowind

In Morrowind, the skybox contain the volcano image. It is positioned as if it was located at 132, 52 in the province coordinates. The filename is chosen from the list located `@46f59`, if the ArenaDistance between the settlement and the volcano is less than 150, the second element is used, otherwise third. Probably, the first element was intended to be used when the distance is less than 80, but it doesn't, probably due to the bug.