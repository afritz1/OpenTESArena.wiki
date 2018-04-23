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