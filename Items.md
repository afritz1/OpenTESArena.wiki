## General
* Item health for destructible items is `weight * 100`. For artifacts, it's `max(price, 50000)`.
* Each item has its sell price, which is set at 75% of the base one.
* Enchantment chances are stored in a 3-item byte array `@41724`. A random number 1..10 is tested against it. Elements mean: special material, enchantment, material + enchantment

### Material bonus
* Names: `szlist @41A6B` (8 elements)
* Bonus: signed byte array `@41AA4`
* Chances: byte array `@41AAC`
* Price multipliers: `WORD` array `@41CAE` (in 1/4s)

## Armor

There are 11 types of armor.

### Plate
* Names: `szlist @41ABA`
* Quality: byte array `@41B51` (the higher the value, the rarer is the item)
* Base price: byte array `@41920`
* Weight: `WORD` array `@41957` (in kg/256)
* Armor class: 45 + material bonus, except for shields: shieldAC[itemType-ARMOR_BUCKLER] + material bonus; `shieldAC` is a byte array `@47A89`.

### Chain
* Names: `szlist @41B5C`
* Quality:  `@41BF3` (huge values for shields prevent their generation)
* Base price: `@41915`
* Weight: `@41941`
* Armor class: 30, except for shields

### Leather
* Names: `szlist @41BFE`
* Quality: `@41CA3`
* Base price: `@4190A`
* Weight: `@4192B`
* Armor class: 15, except for shields

## Weapons

There are 18 types of weapons.

* Names: `szlist @41630`
* Quality: `@41712`
* Base price: `@41700`
* Weight: `@416DC`
* Damage: 36-element byte array at `@41727` (pairs of minimal/maximal damage); both increased by (material bonus/5)
* Handness: byte array `@416CA`
