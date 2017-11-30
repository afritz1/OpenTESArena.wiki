# Arena Random Generator
This generator controls most of procedural world generation in Arena.

```
seed <- 123456  # (unsigned 32-bit)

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

Each of 7 template ids is associated with a _reserved block list:_ 1 => (15,20), 2 => (12,14,15,17), 5 (water1) => (29,33,34,35), 6 => (33,34,35), 7 (`cityw3`) => (4,5,11,17)

