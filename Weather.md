The weather is specific to each of 36 quadrants of the provinces, and changes every hour.

## Weather calculation

``` ruby
season <- getSeason() # March = Spring = 0
for i <- 0, 36
   climate <- climates[i]
   variant <- <40% for 2, 20% for 1 and 3, 10% for 0 or 4>
   weather[i] <- weatherTable[climate*20 + season*5 + variant]
```

`climates` is a 36 1-byte values `@4295E`

`weatherTable` is 140 1-byte values `@42990`

## Value mapping
```
0  clear
1  overcast, fog
2  rain
3  snow
4  snow overcast, fog
5  rain
6  same as 1?
7  snow overcast, if rnd()<16000 then fog (recalculate on each outside transition)
```

If rain and rnd()<24000, it is thunderstorm.

If fog and (day number & 8), it is heavy fog.

In terrain type `3` (different from `climate` above), there is raining instead of snow/snow overcast.

Rain in cities uses `W` tileset. Overcast and rain in the wilderness use `R` tileset.

When it is snowing or snow overcast, the following NPCs are missing from cities: fire-eater, prostitutes, and snake enchanter (_bugged in the original game_).

### Lightning

Lightning bolts and sky flashes can occur >6:01pm and <6:00am.

``` ruby
chance <- rnd()
if chance < 2000 then
   lightning <- chance mod 6
   angle <- rnd() mod 512
   x,y <- polar_to_xy(10000, angle)
   # this happens for next 3 frames
   paint_sky(flash_color[frame])
   X,Y <- project_to_screen(x,y)
   blit(lightnings[lightning],X,Y)
   # when done, do thunder
   play_sound(28, player_position)
endif
```

`flash_colors` is a 3-byte array `@43602`

`lightnings` is an image array of `lglit01.cfa`, `lglit02.cfa`, etc.

### Fog

```C++
short CosineTable[641]; // @466A6

// Called from the fog function, as well as many other functions in the game 
void FUN_1000_937e(int angle, short &var1, short &var2) {
    short doubled_var1 = var1 * 2;
    short doubled_var2 = var2 * 2;

    int imul_res1 = doubled_var1 * CosineTable[angle + 128];
    short high_res1 = imul_res1 >> 16;

    short multiplier1 = CosineTable[angle];
    short neg_multiplier1 = -multiplier1;
    if (neg_multiplier1 >= 0) {
        neg_multiplier1--;
    }
    
    int imul_res2 = doubled_var2 * neg_multiplier1;
    short high_res2 = imul_res2 >> 16;

    var1 = high_res2 + high_res1;

    int imul_res3 = doubled_var1 * CosineTable[angle];
    short high_res3 = imul_res3 >> 16;

    int imul_res4 = doubled_var2 * CosineTable[angle + 128];
    short high_res4 = imul_res4 >> 16;

    var2 = high_res3 + high_res4;
}

short WORD_ARRAY_4b80_81d8[24]; // @439D8. Both read from and written to.

int DWORD_4b80_819a = 0;
int DWORD_4b80_819e = 0;
int DWORD_4b80_81a2 = 0;
int DWORD_4b80_81a6 = 0x6906904; // Constant value. @439A6.
int DWORD_4b80_81aa;

short WORD_4b80_81ae = 0;
short WORD_4b80_81b0 = 0;
short WORD_4b80_81b2 = 0;
short WORD_4b80_81b4 = 0;
short WORD_4b80_81b6 = 0;
short WORD_4b80_81b8 = 0;
short WORD_4b80_81c6 = 0;
short WORD_4b80_81c8 = 0;
short WORD_4b80_81ca = 0;
short WORD_4b80_81d4 = 0xFC00; // Constant value. @439D4.
short WORD_4b80_8208 = 0;

short WORD_4b80_a784 = 0x92; // Variable value, but might always be 0x92 when this function is called.
int DWORD_VALUE1;
int DWORD_VALUE2;
int DWORD_VALUE3;
int DWORD_VALUE4;
int DWORD_VALUE5;

short PlayerX;
short WORD_4b80_191b = 4; // Initially 0, it will be 4 by the first call of this function, and +4 every time after (every game update when there is fog).
short PlayerZ;
short WORD_4b80_191d = 4; // Initially 0, it will be 4 by the first call of this function, and +4 every time after (every game update when there is fog).
short PlayerAngle;

// Called once every game world update
void SampleFOGTXT()
{
    // First the file FOG.TXT is loaded into memory if it hasn't been already. Omitted here.
    int index;
    int loopCount = 4;
    index = 0;
    int FOGTXTSampleIndex = 45;

    do {
        AX = WORD_ARRAY_4b80_81d8[index];
        CX = WORD_ARRAY_4b80_81d8[index+2];
        DI = 511;
        DI -= PlayerAngle; // PlayerAngle is never greater than 511

        FUN_1000_937e(DI, AX, CX);

        BX = WORD_ARRAY_4b80_81d8[index+1];
        WORD_ARRAY_4b80_81d8[index+3] = AX;

        WORD_ARRAY_4b80_81d8[index+4] = BX;
        WORD_ARRAY_4b80_81d8[index+5] = CX;
        index += 6;
        loopCount--;
    } while (loopCount != 0);

    DWORD_4b80_819a = 0xD0300000; // Original game does a few calculations here to get the value, but it will always be this result
    DWORD_4b80_81aa = 0xDD5D5D5E; // Original game does a few calculations here to get the value, but it will always be this result
    WORD_4b80_8208 = 0;

    do {
        BP = WORD_4b80_a784; // Seems to always be 0092 when this function is called
        BP >>= 3;

        AX = WORD_ARRAY_4b80_81d8[15];
        AX -= WORD_ARRAY_4b80_81d8[3];

        int product = (int)AX * (int)WORD_4b80_8208;
        AX = (uint16_t)(product & 0xFFFF);      // low 16 bits
        DX = (int16_t)(product >> 16);          // high 16 bits

        int dividend = ((int)DX << 16) | (unsigned short)AX;
        short divisor = BP;

        AX = (short)(dividend / divisor);
        DX = (short)(dividend % divisor);

        AX += WORD_ARRAY_4b80_81d8[3];
        WORD_4b80_81b0 = AX;

        AX = WORD_ARRAY_4b80_81d8[16];
        AX -= WORD_ARRAY_4b80_81d8[4];

        product = (int)AX * (int)WORD_4b80_8208;
        AX = (uint16_t)(product & 0xFFFF);      // low 16 bits
        DX = (int16_t)(product >> 16);          // high 16 bits

        dividend = ((int)DX << 16) | (unsigned short)AX;
        divisor = BP;

        AX = (short)(dividend / divisor);
        DX = (short)(dividend % divisor);

        AX += WORD_ARRAY_4b80_81d8[4];
        WORD_4b80_81b4 = AX;

        AX = WORD_ARRAY_4b80_81d8[17];
        AX -= WORD_ARRAY_4b80_81d8[5];

        product = (int)AX * (int)WORD_4b80_8208;
        AX = (uint16_t)(product & 0xFFFF);      // low 16 bits
        DX = (int16_t)(product >> 16);          // high 16 bits

        dividend = ((int)DX << 16) | (unsigned short)AX;
        divisor = BP;

        AX = (short)(dividend / divisor);
        DX = (short)(dividend % divisor);

        AX += WORD_ARRAY_4b80_81d8[5];
        WORD_4b80_81b8 = AX;

        WORD_4b80_81ae = 0;
        WORD_4b80_81b2 = 0;
        WORD_4b80_81b6 = 0;

        AX = WORD_ARRAY_4b80_81d8[21];
        AX -= WORD_ARRAY_4b80_81d8[9];

        product = (int)AX * (int)WORD_4b80_8208;
        AX = (product & 0xFFFF);      // low 16 bits
        DX = (product >> 16);          // high 16 bits

        dividend = ((int)DX << 16) | (unsigned short)AX;
        divisor = BP;

        AX = (short)(dividend / divisor);
        DX = (short)(dividend % divisor);

        AX += WORD_ARRAY_4b80_81d8[9];
        WORD_4b80_81c6 = AX;

        AX = WORD_ARRAY_4b80_81d8[22];
        AX -= WORD_ARRAY_4b80_81d8[10];

        product = (int)AX * (int)WORD_4b80_8208;
        AX = (uint16_t)(product & 0xFFFF);      // low 16 bits
        DX = (int16_t)(product >> 16);          // high 16 bits

        dividend = ((int)DX << 16) | (unsigned short)AX;
        divisor = BP;

        AX = (short)(dividend / divisor);
        DX = (short)(dividend % divisor);

        AX += WORD_ARRAY_4b80_81d8[10];
        WORD_4b80_81c8 = AX;

        AX = WORD_ARRAY_4b80_81d8[23];
        AX -= WORD_ARRAY_4b80_81d8[11];

        product = (int)AX * (int)WORD_4b80_8208;
        AX = (uint16_t)(product & 0xFFFF);      // low 16 bits
        DX = (int16_t)(product >> 16);          // high 16 bits

        dividend = ((int)DX << 16) | (unsigned short)AX;
        divisor = BP;

        AX = (short)(dividend / divisor);
        DX = (short)(dividend % divisor);

        AX += WORD_ARRAY_4b80_81d8[11];
        WORD_4b80_81ca = AX;

        BP = 39;

        AX = WORD_4b80_81c6;
        AX -= WORD_4b80_81b0;
        EAX = AX << 16;

        int64_t dividend2 = (int64_t)(int32_t)EAX;
        int32_t divisor2 = (int32_t)BP;

        EAX = (int32_t)(dividend2 / divisor2);
        EDX = (int32_t)(dividend2 % divisor2);

        DWORD_VALUE3 = EAX;

        AX = WORD_4b80_81c8;
        AX -= WORD_4b80_81b4;
        EAX = AX << 16;

        dividend2 = (int64_t)(int32_t)EAX;
        divisor2 = (int32_t)BP;

        EAX = (int32_t)(dividend2 / divisor2);
        EDX = (int32_t)(dividend2 % divisor2);

        DWORD_VALUE4 = EAX;

        AX = WORD_4b80_81ca;
        AX -= WORD_4b80_81b8;
        EAX = AX << 16;

        dividend2 = (int64_t)(int32_t)EAX;
        divisor2 = (int32_t)BP;

        EAX = (int32_t)(dividend2 / divisor2);
        EDX = (int32_t)(dividend2 % divisor2);

        DWORD_VALUE5 = EAX;

        ECX = WORD_4b80_81b4 * WORD_4b80_81d4;
        DWORD_4b80_819e = ECX;

        EAX = WORD_4b80_81c8 * WORD_4b80_81d4;
        EAX -= ECX;

        int64_t product2 = (int64_t)EAX * (int64_t)DWORD_4b80_81a6;
        EAX = (uint32_t)(product2 & 0xFFFFFFFF);      // low 16 bits
        EDX = (int32_t)(product2 >> 32);          // high 16 bits

        DWORD_VALUE1 = EAX;
        DWORD_VALUE2 = EDX;
        DWORD_4b80_81a2 = 0;

        loopCount = 40;

        do {
            EAX = DWORD_4b80_819a;
            EBP = DWORD_4b80_819e;
            if (EBP != 0) {

                dividend2 = (int64_t)(int32_t)EAX;
                divisor2 = (int32_t)EBP;

                EAX = (int32_t)(dividend2 / divisor2);
                EDX = (int32_t)(dividend2 % divisor2);

                if (EAX < 0) {
                    product2 = (int64_t)EAX * (int64_t)DWORD_4b80_81aa;
                    EAX = (uint32_t)(product2 & 0xFFFFFFFF);      // low 16 bits
                    EDX = (int32_t)(product2 >> 32);          // high 16 bits
                    EAX = ((unsigned int)EAX >> 31) | (EDX << 1);
                }

                EBX = EAX;
                EBP = ((WORD_4b80_81ae & 0xFFFF) | ((WORD_4b80_81b0 & 0xFFFF) << 16));

                product2 = (int64_t)EAX * (int64_t)EBP;
                EAX = (uint32_t)(product2 & 0xFFFFFFFF);      // low 16 bits
                EDX = (int32_t)(product2 >> 32);          // high 16 bits

                EAX = ((unsigned int)EAX >> 24) | (EDX << 8);
                EAX += PlayerX + WORD_4b80_191b;
                EAX = EAX >> 6;
                std::swap(EAX, EBX);

                EBP = ((WORD_4b80_81b6 & 0xFFFF) | ((WORD_4b80_81b8 & 0xFFFF) << 16));

                product2 = (int64_t)EAX * (int64_t)EBP;
                EAX = (uint32_t)(product2 & 0xFFFFFFFF);      // low 16 bits
                EDX = (int32_t)(product2 >> 32);          // high 16 bits

                EAX = ((unsigned int)EAX >> 24) | (EDX << 8);
                EAX += PlayerZ + WORD_4b80_191b;
                EAX = EAX >> 6;

                BX = EBX;
                BX &= 0x7F;
                BX <<= 7;

                AX = EAX;
                AX &= 0x7F;

                BX += AX;

                AX = FOGTXT[BX];
            }
            else {
                AX = (EAX & 0x00FF) | 0x0C00;
            }

            // Write the value to the sample buffer FOGTXTSample, a short value array, at FOGTXTSampleIndex.
            FOGTXTSample[FOGTXTSampleIndex] = AX; // Write the calculated value
            FOGTXTSampleIndex++;

            // Next is, in assembly:
            // ADD dword[81a2], DWORD_VALUE1
            // ADC dword[819e], DWORD_VALUE2
            // ADD dword[81ae], DWORD_VALUE3
            // ADD dword[81b2], DWORD_VALUE4
            // ADD dword[81b6], DWORD_VALUE5

            // The ADC instruction adds any carry from the preceding ADD instruction, so we need to get the carry
            bool carry = false;
            uint32_t before = DWORD_4b80_81a2;
            DWORD_4b80_81a2 += DWORD_VALUE1;
            if (DWORD_4b80_81a2 < before) {
                carry = true; // overflow occurred
            }

            DWORD_4b80_819e += DWORD_VALUE2;
            if (carry) {
                DWORD_4b80_819e++;
            }

            int sum = (WORD_4b80_81ae & 0xFFFF | ((WORD_4b80_81b0 & 0xFFFF) << 16));
            sum += DWORD_VALUE3;
            WORD_4b80_81ae = sum;
            WORD_4b80_81b0 = sum >> 16;

            sum = (WORD_4b80_81b2 & 0xFFFF | ((WORD_4b80_81b4 & 0xFFFF) << 16));
            sum += DWORD_VALUE4;
            WORD_4b80_81b2 = sum;
            WORD_4b80_81b4 = sum >> 16;

            sum = (WORD_4b80_81b6 & 0xFFFF | ((WORD_4b80_81b8 & 0xFFFF) << 16));
            sum += DWORD_VALUE5;
            WORD_4b80_81b6 = sum;
            WORD_4b80_81b8 = sum >> 16;

            loopCount--;
        } while (loopCount != 0);

        WORD_4b80_8208++;
    } while (WORD_4b80_8208 != 25);
}
```

Immediately after the FOG.TXT sampling function, the following function is called which uses the gathered data. The data from FOG.LGT is also used here without alterations, so it needs to have been loaded into memory first.

```C++
short WORD_4b80_a76a = 0x533C; // This is variable, but in testing it was 0x533C, which matched the location (533C:0000) put in ES and represented here as  "ESArray". It might always be that when this function is called.
short WORD_4b80_a784 = 0x92; // Variable, but might always be 0x92 when fog functions called
short FOGTXTSample[]; // The data that was gotten in SampleFOGTXT().
char FOGLGT[1663]; // Actual size unknown, but this would cover all of FOG.LGT
short ESArray[23360]; // For 320 columns x 146 rows of screen pixels

#define ApplyNewData \
    do { \
        BX += DX; \
        CX = (CX & 0xFF) | ((BX & 0xFF) << 8); \
        BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF); \
        AX = (AX & 0xFF00) | FOGLGT[BX]; \
        BX = (CX & 0xFF00) >> 8; \
        DX += BP; \
        BX += DX; \
        CX = (CX & 0xFF) | ((BX & 0xFF) << 8); \
        BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF00) >> 8; \
        AX = (AX & 0xFF) | (FOGLGT[BX] << 8); \
        ESArray[DI / 2] = AX; \
        DI += 2; \
        BX = (CX & 0xFF00) >> 8;\
        DX += BP; \
    } while(0)

#define IterateOverData \
    do { \
        ApplyNewData; \
        ApplyNewData; \
        ApplyNewData; \
        ApplyNewData; \
        SI++; \
        SI++; \
        DX = FOGTXTSample[SI / 2]; \
        BP = FOGTXTSample[(SI + 2) / 2]; \
        BP -= DX; \
        BP >>= 3; \
        FOGTXTSample[SI / 2] = DX + FOGTXTSample[(SI - 90) / 2]; \
    } while(0)

void ApplySampledFogData()
{
    for (int i = 0; i < 40; i++) {
        FOGTXTSample[405 + i] = 0;
    }

    FOGTXTSample[43] = WORD_4b80_a76a;
    FOGTXTSample[40] = (WORD_4b80_a784 + 7) >> 3;
    FOGTXTSample[41] = 170;
    FOGTXTSample[42] = 0;

    do {
        for (int i = 0; i < 40; i++) {
            FOGTXTSample[0 + i] = (FOGTXTSample[85 + i] - FOGTXTSample[45 + i]) >> 3;
        }

        DI = FOGTXTSample[42];
        ES = FOGTXTSample[43]; // 0x533C in testing, used for location of ESArray
        CX = 8;

        if (FOGTXTSample[40] == 1) {
            CX -= 6;
        }

        int8_t CL;

        do {
            SI = FOGTXTSample[41] - 80;
            BX = 0;
            DX = FOGTXTSample[SI / 2];
            BP = (FOGTXTSample[(SI + 2) / 2] - DX) >> 3;
            FOGTXTSample[SI / 2] = DX + FOGTXTSample[0];

            for (int i = 0; i < 39; i++) {
                BX += DX;
                CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
                BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF);
                AX = (AX & 0xFF00) | FOGLGT[BX];
                BX = (CX & 0xFF00) >> 8;
                DX += BP;
                BX += DX;
                CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
                BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF00) >> 8;
                AX = (AX & 0xFF) | (FOGLGT[BX] << 8);
                ESArray[DI / 2] = AX;
                DI += 2;
                BX = (CX & 0xFF00) >> 8;
                DX += BP;

                BX += DX;
                CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
                BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF);
                AX = (AX & 0xFF00) | FOGLGT[BX];
                BX = (CX & 0xFF00) >> 8;
                DX += BP;
                BX += DX;
                CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
                BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF00) >> 8;
                AX = (AX & 0xFF) | (FOGLGT[BX] << 8);
                ESArray[DI / 2] = AX;
                DI += 2;
                BX = (CX & 0xFF00) >> 8;
                DX += BP;

                BX += DX;
                CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
                BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF);
                AX = (AX & 0xFF00) | FOGLGT[BX];
                BX = (CX & 0xFF00) >> 8;
                DX += BP;
                BX += DX;
                CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
                BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF00) >> 8;
                AX = (AX & 0xFF) | (FOGLGT[BX] << 8);
                ESArray[DI / 2] = AX;
                DI += 2;
                BX = (CX & 0xFF00) >> 8;
                DX += BP;

                BX += DX;
                CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
                BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF);
                AX = (AX & 0xFF00) | FOGLGT[BX];
                BX = (CX & 0xFF00) >> 8;
                DX += BP;
                BX += DX;
                CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
                BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF00) >> 8;
                AX = (AX & 0xFF) | (FOGLGT[BX] << 8);
                ESArray[DI / 2] = AX;
                DI += 2;
                BX = (CX & 0xFF00) >> 8;
                DX += BP;

                SI++;
                SI++;
                DX = FOGTXTSample[SI / 2];
                BP = FOGTXTSample[(SI + 2) / 2];
                BP -= DX;
                BP >>= 3;
                FOGTXTSample[SI / 2] = DX + FOGTXTSample[(SI - 90) / 2];
            }

            BX += DX;
            CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
            BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF);
            AX = (AX & 0xFF00) | FOGLGT[BX];
            BX = (CX & 0xFF00) >> 8;
            DX += BP;
            BX += DX;
            CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
            BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF00) >> 8;
            AX = (AX & 0xFF) | (FOGLGT[BX] << 8);
            ESArray[DI / 2] = AX;
            DI += 2;
            BX = (CX & 0xFF00) >> 8;
            DX += BP;

            BX += DX;
            CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
            BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF);
            AX = (AX & 0xFF00) | FOGLGT[BX];
            BX = (CX & 0xFF00) >> 8;
            DX += BP;
            BX += DX;
            CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
            BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF00) >> 8;
            AX = (AX & 0xFF) | (FOGLGT[BX] << 8);
            ESArray[DI / 2] = AX;
            DI += 2;
            BX = (CX & 0xFF00) >> 8;
            DX += BP;

            BX += DX;
            CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
            BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF);
            AX = (AX & 0xFF00) | FOGLGT[BX];
            BX = (CX & 0xFF00) >> 8;
            DX += BP;
            BX += DX;
            CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
            BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF00) >> 8;
            AX = (AX & 0xFF) | (FOGLGT[BX] << 8);
            ESArray[DI / 2] = AX;
            DI += 2;
            BX = (CX & 0xFF00) >> 8;
            DX += BP;

            BX += DX;
            CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
            BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF);
            AX = (AX & 0xFF00) | FOGLGT[BX];
            BX = (CX & 0xFF00) >> 8;
            DX += BP;
            BX += DX;
            CX = (CX & 0xFF) | ((BX & 0xFF) << 8);
            BX = (BX & 0xFF00) | (ESArray[DI / 2] & 0xFF00) >> 8;
            AX = (AX & 0xFF) | (FOGLGT[BX] << 8);
            ESArray[DI / 2] = AX;
            DI += 2;
            BX = (CX & 0xFF00) >> 8;
            DX += BP;

            SI++;
            SI++;

            CL = (CX & 0xFF);
            CL--;
            CX = (CX & 0xFF00) | CL;
        } while (CL != 0);

        FOGTXTSample[42] = DI;
        FOGTXTSample[40]--;
    } while (FOGTXTSample[40] != 0);
}
```