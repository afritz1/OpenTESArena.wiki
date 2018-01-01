## SAVEGAME.0x
``` c
BYTE ScreenBuffer[64000];
BYTE Palette[768];
GAMESTATE GameState; // 3559 bytes
WORD GameLevel[0xC000];
```

## SAVEENGN.0x

### Scrambling
(todo)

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
WORD DamageBonus;
...
INVENTORYITEM Inventory[40];
BYTE KnownSpellCount;
BYTE KnownSpellIDs[160];
...
```
(to be continued)

**PLAYERDATA**
``` c
DWORD PCExperience;
WORD Blessing;
WORD Flags2;
WORD GameOptions;
DWORD GameTime;
WORD DateTime[5]; // YMDHm
...
NPCSPRITE NPCs[15];
NPCSPRITE Enemies[8]; // 28 bytes
...
BASEQUEST CityQuests[4]; // 41 bytes
EXTQUEST PalaceQuests[4]; // 52 bytes
EXTQUEST RumorsBuffer;
DWORD unk1;
MQDATA MainQuest; // 12 bytes
...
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

(more structs to come)