## SAVEGAME.0x
``` c
BYTE ScreenBuffer[64000];
BYTE Palette[768];
GAMESTATE GameState; // 3559 bytes
WORD GameLevel[0xC000];
```

## SAVEENGN.0x

### Scrambling
The first 2 structures in `SAVEENGN` are scrambled in one pass.

``` ruby
scramble(data, length) <-
   buffer <- length
   i <- 0
   while i < length
      key <- ( ror16(buffer, buffer&0xF) & 0xFF
      data[i] <- data[i] xor key
      i <- i + 1
      buffer <- buffer - 1
```

### File structure

``` c
NPCDATA Player; // 1054 bytes
PLAYERDATA PlayerData; // 2609 bytes
// End of the scrambled part
NPCDATA Enemies[8];
LOOTITEM Loot[200]; // 28 bytes
INTERNALSTATE GameState2; // 288 bytes
```

**NPCDATA**
``` c
DWORD RandomSeed;
BYTE Race;
BYTE Class;
BYTE Level;
BYTE IsFemale;
BYTE HomeCityId;
union {
   char Name[32];
   CREATUREDATA CrData; // 32 bytes
}
BYTE CurrentAttrs[8];
BYTE BaseAttrs[8];
WORD ActorValues[16];
WORD HP, MaxHP, Stamina;
BYTE misc[7];
WORD Mana, MaxMana;
BYTE misc2[4];
INVENTORYITEM Inventory[40];
BYTE KnownSpellCount;
BYTE KnownSpellIDs[160];
WORD Gold;
DWORD Experience; // NPC only
WORD StatusFlags;
BYTE StatusCounters[10];
BYTE EncumbranceMod;
WORD ActiveEffects;
WORD ShieldValue;
```
NPC attributes are stored in the internal format, where 255 corresponds to a displayed value of 100. `ActorValues` are internally multiplied by 5.

**Actor values**
```
0  Damage bonus
1  Carry limit
5  Magic defense
7  Defense bonus
8  Attack bonus
9  Bonus AC
11 Bonus health
13 Bonus healing
14 Charisma
15 Bonus luck
```
(to be continued)

**PLAYERDATA**
``` c
DWORD PCGold;
DWORD PCExperience;
WORD Blessing;
WORD Flags2;
WORD GameOptions;
DWORD GameTime;
WORD DateTime[5]; // YMDHm
DWORD junk;
WORD MovementAngle;
WORD Flags6;
BYTE junk;
BYTE JumpPhase;
BYTE Flags7; // 1 if in the starting dungeon
BYTE junk[23];
DWORD RandomDungeonSeed;
WORD WildernessX, WildernessY;
BYTE WildernessBlocks[4];
WORD WildernessBlockX, WildernessBlockY;
WORD someCoord[4];
WORD PCAngle;
DWORD WildernessSeed;
BYTE junk[8];
TRIGGER DynamicTriggers[6]; // 4 bytes
BYTE Keyring[14];
BUFF PlayerBuffs[16]; // 60 bytes
BYTE junk[2];
CITYGENDATA CurrentCity; // 38 bytes
BYTE Weather[36];
BYTE junk[53];
NPCSPRITE NPCs[15];
NPCSPRITE Enemies[8]; // 28 bytes
BYTE junk[93];
BASEQUEST CityQuests[4]; // 41 bytes
EXTQUEST PalaceQuests[4]; // 52 bytes
EXTQUEST RumorsBuffer;
DWORD unk1;
MQDATA MainQuest; // 11 bytes
BYTE junk2[8];
WORD PickedLocks[32];
BYTE junk3[6];
WORD WorldX, WorldY;
WORD junk4;
BYTE Portrait[9];
AQDATA ArtifactQuest; // 19 bytes
BYTE junk1[5];
```
(to be contunued)

**LOOTITEM**
``` c
WORD unknown1;
WORD ContainerPosition;
BYTE Floor;
WORD GoldValue;
WORD unknown2;
INVENTORYITEM Item; // 19 bytes
```

**INVENTORYITEM**
``` c
BYTE SlotID;
WORD Weight;
BYTE Hands;
BYTE Param1;
BYTE Param2;
WORD Health;
WORD MaxHealth;
DWORD Price;
BYTE Flags;
BYTE X;
BYTE Material;
BYTE Y;
BYTE Attribute;
```

Interpretation of `SlotID, Param1, Param2, Flags, X` and `Y` depends on the item type.

Flag byte: `evttccnm`

* `e` Equipped
* `v` This item record is in use
* `t` Subtype
* `c` Class
* `n` Not identified
* `m` Magic item (trinket, potion, artifact, or enchanted armor/weapon)

```
c               t                  X            Y       Param1  Param2    Weight
0   Armor       Plt/Chn/Lthr       Enchantment  Spell   AC      -         Weight
1   Weapon      -                  Enchantment  Spell   MinDmg  MaxDmg    Weight
2   Trinket     Spell/AttrBonus/AC (see below)
3   Potion      -                  -            Spell   -       -         Stack size
```
For spell-casting trinkets, 'Material' shows its classification: offensive, defensive or misc, and 'Hands' stores the charges left.

For attribute-enchancing trinkets, `Y` contains the decimal bonus value.

**CITYGENDATA**
``` c
char CityName[20];
char MIFName[13];
BYTE CitySize; // 4..6
WORD BlockOffset;
BYTE Province;
BYTE CityType;
WORD LocalX, LocalY;
BYTE CityID;
BYTE unk1;
WORD AbsLatitude;
BYTE TerrainType;
BYTE Quarter;
DWORD RulerSeed;
DWORD CitySeed;
```

**BASEQUEST**
``` c
DWORD QuestSeed;
WORD Location1;
WORD Item1;
DWORD StartDate;
DWORD DueDate;
DWORD TavernData;
DWORD DestinationData;
DWORD Reward;
WORD Portrait;
DWORD QuestGiverSeed;
WORD OpponentFaction;
BYTE DestCityID;
BYTE QuestCityID;
BYTE unk1;
BYTE Relationship;
BYTE EscorteeIsFemale;
```

**EXTQUEST**
``` c
BASEQUEST q;
BYTE unk1[5];
BYTE Faction;
BYTE NPCRace;
BYTE MonsterRace;
BYTE LocationName;
BYTE LocNameTmpl;
```

**AQDATA**
``` c
BYTE CurrentArtifact;
DWORD TavernLocation;
BYTE MapDungeonId;
BYTE MapProvince;
BYTE ArtifactDungeonId;
BYTE ArtifactProvince;
BYTE ArtifactQuestFlags;
WORD ArtifactBitmask;
DWORD ArtifactQuestStarted;
BYTE ArtifactDays;
WORD ArtPriceOrOffset;
```

**MQDATA**
``` c
BYTE CanHaveVision;
BYTE NextStep;
BYTE DungeonLocationKnown;
BYTE AcceptedKeyQuest;
BYTE HadVision;
BYTE TalkedToRuler;
BYTE StepDone;
BYTE HasKeyItem;
BYTE HasStaffPiece;
BYTE ShowKey;
```

(more structs to come)

## STATES.0x
State of locks and triggers for the MQ dungeons only.
``` c
struct {
   BYTE TriggerCount;
   TRIGGER Triggers[64]; // 4 bytes
   BYTE LockCount;
   LOCK Locks[64];
} LevelHashTable[64];
```
`id <- (Province*2 + DungeonID)*4 + Level`

## SPELLS.0x and SPELLSG.0x
``` c
SPELLDATA Spells[N]; // 85 bytes
```
`N` = 32 for `SPELLS` (custom spells) and 128 for `SPELLSG` (standard spells).

Indices of custom spells have the highest bit set.

**SPELLDATA**
``` c
WORD Param0[3];
WORD Param1[3];
WORD Param2[3];
WORD Param3[3];
WORD Param4[3];
WORD Param5[3];
BYTE TargetType;
BYTE unk;
BYTE Element;
WORD Flags;
BYTE Effects[3]; // e.g. 'Fortify'; 0xFF = no effect
BYTE SubEffects[3]; // e.g. 'Attribute:'
BYTE AffectedAttr[3]; // e.g. 'Strength'
WORD Cost;
char Name[33];
```

## INn.0x
Inn room reservation.
``` c
WORD HoursLeft;
DWORD TimeLimit;
```

## AUTOMAP.0x
FoW caches.
``` c
struct {
   DWORD lvlhash;
   struct {
      WORD x, y;
      char text[60];
   } notes[64];
   BYTE bitmap[4096]; // 2 bits per block
} cache[16];
```
(to do)

## LOG.0x

The log file consists of records terminated by `" *"`. Each record starts with a header, which starts with `&` and ends with `\r\n`.