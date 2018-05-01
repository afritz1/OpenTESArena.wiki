## Character paperdoll

Armor class positions are stored in two 14-items WORD arrays in X, Y order.
* Male positions are `@45119`
* Female positions are `@45135`

### Color translation

To draw the helmet for a particular race, its colors are translated to match that race's skin color.

The list of 30 palette indices to translate is stored `@3B9E0`. The new value arrays are:
* Redguards `@3BA0E`
* Dark elves `@3BA2C`
* High elves `@3BA4A`

For Argonians, the `xLIZn.IMG` is drawn over the helmet instead. `x` is ether `M` or `F`, and `n` corresponds to the armor type (0 for plate, etc.)

## Listboxes

```
    Background  Struct    Description
1   POPUP3      4449C     Buying weapons
2   POPUP4      4449C     Buying armor
3   POPUP       443F2     Spellmaker menus
4   POPUP5      443F2     ?
5   LOADSAVE    443F2     ?
6   POPUP2      44546     Class selection
7   POPUP7      4449C     Buying magic items
8   POPUP8      443F2     Travel city selection
9   POPUP11     444F1     Dialogue
10  NEWPOP      44447     Room selection, cures
11  NEWPOP      443F2     Loot, selling, repair, etc.
```

## Overlays

The **portraits** are located at the points stored in a `WORD` array `@46F30` in X, Y format.

The **keys** are drawn vertically from (8,16) with 10 px increment.