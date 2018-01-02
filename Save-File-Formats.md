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
WORD ActiveEffects;
WORD ShieldValue;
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
BYTE junk[34];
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
MQDATA MainQuest; // 12 bytes
BYTE junk2[7];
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
...
```

(more structs to come)