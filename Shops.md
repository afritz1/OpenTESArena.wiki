## Shop inventories

``` ruby
# TODO: getShopQuality(), getVendorPersonality()

seed <- max((Y<<8)+X, 1)
srand(seed)

quality <- getShopQuality()
personality, personality2 <- getVendorPersonality()

generateStandardInventory(quality)
if quality >= 7 then
   seen <- []
   for i <- (0, quality)
      if rnd() & 1 then generateMagicWeapon(quality) else generateMagicArmor(quality)
endif

generateStandardInventory(quality) <-
   for at <- (0, 3)
      for slot <- (0, 11)
         item <- generateArmor(quality, slot=slot, type=at)
         if item then shop.Armor.add(item)
   for slot <- (0, 18)
      item <- generateWeapon(quality, slot=slot)
      if item then shop.Weapons.add(item)
```

See [Loot#loot-generation] for functions not described here.

### Armor

(to do)

### Weapons

``` ruby
generateMagicWeapon(q) <-
   for try <- (0, 200)
      do
         slot <- rnd(18)
         item <- generateWeapon(q, slot)
      while not item
      item.hash <- 10 + slot
      v <- rnd(1,11)
      for i <- 0, 3
         if enchChance[i] > v then break
      if i == 0 then addWeapMaterial(item)
      else if i == 1 then addItemEnchantment(item, q)
      else addWeapMatEnch(item, q)
      if item.hash in seen then
         item <- none
         continue
      endif
      if not player.canEquip(item) then
         item <- none
         continue
      endif
   return item
```

### Magic items

### Spells and potions

## Buying

(to do)

## Selling

For weapons and armor, the base selling price is `(item.price * item.curHealth) / item.maxHealth`.

If a magical weapon/armor was sold, it is added to the shop inventory until player leaves the shop.

(to do)

## Haggling

(to do)