## Looking at a lock & lockpick formula

```C
void LookAtLock(unsigned short lockDifficulty)
{
  if (TopOfScreenTextCounter == 0 || TopOfScreenText != "Failure...")
  {
    unsigned short lockpickingChance;
    AttemptLockpick(lockDifficulty, lockpickingChance);
    lockpickingChance /= 5;
    int index = lockpickingChance - 6;
    if (lockpickingChance < 6)
    {
      index = 0;
    }
    if (index >= 12)
    {
      index = 12;
    }
    
    char[] displayString;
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
bool AttemptLockpick(unsigned short lockpickDifficulty, unsigned short& lockPickingChance)
{
  unsigned char playerSkill = Convert255ValueTo100Value(PlayerCurrentIntelligence + PlayerCurrentAgility);
  int chanceOfSuccess = ((playerSkill / LockpickingDivisors[PlayerClass & ID_Mask] * (PlayerLevel + 1)) * 100) / (lockpickingDifficulty * 100);
  int random = rand() % 100;
  if (chanceOfSuccess < 0)
  {
    chanceOfSuccess = 0;
  }
  if (chanceOfSuccess > 100)
  {
    chanceOfSuccess = 100;
  }
  if (chanceOfSuccess < random)
  {
    return true; // Lockpick failed
  }
  return false; // Lockpick succeeded
}
```

Lockpicking messages `@3B304`. 