`SPELLDATA` record is defined in the [save file formats](https://github.com/afritz1/OpenTESArena/wiki/Save-File-Formats#spells0x-and-spellsg0x).

The parameters `Param0-5` each contain three entries, each of which is relative to one of the three possible effects a spell can have (specified in `Effects`).

Values for `TargetType`:
```
0x00 Self
0x01 Touch
0x02 Target
```
Values for `Element`:
```
0x00 Fire
0x01 Ice
0x02 Poison
0x03 Shock
0x04 Magic
0x05 None
```
Values for `Effects`/`Subeffects`:
```
0x00 Cause 
       0 Disease
       1 Poison
       2 Paralysis
       3 Curse
       4 Death
0x01 Continuous Damage
       0 Health
       1 Fatigue
       2 Spell points
0x02 Create 
       0 Shield
       1 Wall
       2 Floor
0x03 Cure 
       0 Disease
       1 Poison
       2 Paralysis
       3 Curse
0x04 Damage
       0 Health
       1 Fatigue
       2 Spell points
0x05 Designate as non-target
0x06 Destroy
       0 Wall
       1 Floor
       2 (not implemented)
0x07 Disintegrate
0x08 (not implemented)
0x09 Drain
       0 ???
       1 ???
0x0A Elemental resistance
0x0B Fortify attribute
0x0C Heal
       0 Stamina
       1 Health
       2 Spell points
       3 Attribute
0x0D Transfer Attribute
       0 Attribute
       1 Health/Stamina/SP
0x0E (unimplemented)
0x0F Invisibility
0x10 Levitate
0x11 Light
0x12 Lock	
0x13 Open
0x14 Regenerate
0x15 Silence
0x16 Spell Absorption
0x17 Spell Reflection
0x18 Spell Resistance
```
Different spell effects use different parameters:
```
Cause
    param0 chance to inflict {disease/poison/curse/paralysis}, deterioration is
    param3 pts of ?? every round + param1% every param4 levels. duration is
    param5 rounds per level

Continuous damage {health/fatigue/spell points}
    param0 to param1 pts of damage every param4 rnds. duration is param5 rnds.
    damage is param2 to param3 pts every param4 levels.

Create Shield
    param0 hit pts shield created, +param1 pts every param4 levels

Create Wall/Floor
    param0 walls/floors created

Cure 
    param0% chance to cure {disease/poison/para/curse} of equal level to the
    caster. + param1% every param4 levels

Damage {health/fatigue/spell points}	
    param0 to param1 pts damage +param2 to param3 pts per param4 levels

Designate as non-target
    param0% chance caster is ignored + param1% per param4 levels
    param5 rounds per param2 levels. (you may cast other spells: check flags)s

Destroy wall/floor
    param0 walls permanently negated

Disintegrate
    param0% chance to disintegrate +param1% every param4 levels	

Dispel
    param0% chance + param1% every param4 level. Area is param5 meter radius

Drain Attribute
    param0 pts of attribute drained for param5 rounds per level. Target recover
    attribute at param1 pts per param4 rounds

Elemental resistance
    resistance to element +param0% for param5 rounds per param2 levels of caster
    +param1% per param4 levels

Fortify attribute
    +param0 pts of attribute for param5 rnds per level. attribute loss of param1
    pts per param4 rounds.

Heal attribute
    param0 to param1 pts to attribute +param2 to param3 per param4 levels

Transfer attribute
    Transfers param0 pts of attribute from target to caster

Imprison
    param0 hit pts cage created, + param1 pts per param4 levels

Invisibility
    param0 rounds + param1 rounds per param4 levels

Levitate
    param0 rounds + param1 rounds per param4 levels

Light
    param5 rounds per level

Lock
    param0 chance of locking. duration is param5 rounds per param2 levels
    lock strength + param1 % per param4 levels

Open
    param0 chance of unlocking, + param1% per param4 levels

Regenerate
    param0 health every param1 rounds for param4 rounds per level

Silence
    param0 chance of silencing for param5 rounds per param2 levels, + param1 % 
    per param4 levels

Spell Absorption
    param0 chance to absorb + param1 % per param4 levels. duration is param5 
    rounds per param2 levels

Spell reflection
    param0 chance to reflect + param1 % per param4 levels. duration is param5 
    rounds per param2 levels

Spell resistance
    param0 chance to resist + param1 % per param4 levels. duration is param5 
    rounds per param2 levels
```

### Attributes
```
0 Strength
1 Intelligence
2 Willpower
3 Agility
4 Speed
5 Endurance
6 Personality
7 Luck
```

## SPELLMKR.TXT
### Record indices
(to do)

### Variables
```
a  int     duration
b  string  "not" if (flag & 0x80)
c  string  attribute
e  string  "caster"
f  string  "is a projectile" if (flag & 0x80) else "follows the caster"
#  int     spell parameter
%  string  "%"
```