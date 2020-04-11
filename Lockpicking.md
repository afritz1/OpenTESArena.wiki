## Looking at a lock & lockpick formula

```
void LookAtLock(ushort lockDifficulty)
{
  if (TopOfScreenTextCounter == 0 || TopOfScreenText != "Failure...")
  {
    ushort lockpickingChance;
    GetLockpickingChance(lockDifficulty, &lockpickingChance);
    lockpickingChance /= 5;
    uint index = lockpickingChance - 6;
    if (lockpickingChance < 6)
    {
      index = 0;
    }
    if (index >= 12)
    {
      index = 12;
    }
    
    string displayString;
    if (lockDifficulty >= 20)
    {
      displayString = "This is a magically held lock...";
    }
    else
    {
      displayString = lockMessages[index];
    }
    TopOfScreenTextCounter = 15;
    TopOfScreenText = displayString;
  }
  return;
}

// The same function is used both to get the chance of success for showing the lockpicking message and for actual attempts.
bool AttemptLockpick(ushort lockpickDifficulty, ushort& lockPickingChance)
{
  uint uVar1;
  uint uVar2;
  
  Startup_CallLoad0xaea0WithAX(DAT_4b80_0ffa);
  Startup_CallLoadaea2WithAX(DAT_4b80_1002);
  byte playerSkill = Convert255ValueTo100Value(PlayerCurrentIntelligence + PlayerCurrentAgility);
  int chanceOfSuccess = ((playerSkill / LockpickingDivisors[PlayerClass & ID_Mask] * (PlayerLevel + 1)) * 100) / (lockpickingDifficulty * 100);
  uint random = Random() % 100;
  if (chanceOfSuccess < 0)
  {
    chanceOfSuccess = 0;
  }
  if (chanceOfSuccess > 100)
  {
    chanceOfSuccess = 100;
  }
  if (chanceOfSuccess < random) {
    return true; // Lockpick failed
  }
  return false; // Lockpick succeeded
}
```

Lockpicking messages `@3B304`. 