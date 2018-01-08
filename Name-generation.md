## Names

Before generating a name, the Arena PRNG should be initialized with the corresponding seed. The generation process is depending on the race and sex.

Names are composed from left to right by calculating `rnd() mod chunk[i].StringCount`; if a percentage is provided, you need to calculate `(rnd() mod 100) <= PERCENTAGE`.

**Chunk indices and name composition**
```
Race   Male                  Female                 Comment
------------------------------------------------------------
0      0+1+' '+4+5           2+3+' '+4+5            bretons   Theodore/Morganna Hawkwing
1      6+7+8+9{75%}          6+7+8+9{75%}+10        redguards Bab(an?)/i
2      11+12+' '+15+16+'sen' 13+14+' '+15+16+'sen'  nords     Erik/Helle Eriksen
3      17+18+' '+21+22       19+20+' '+21+22        dunmers   Shurik/Lolth R'is
4      23+24+' '+27+28       25+26+' '+27+28        altmers   Solinar/Korimia Gaeorin
5      29+30+' '+33+34       31+32+' '+33+34        bosmers   Elistan/Mingina Mosswood
6      35+36+' '+39+40       37+38+' '+39+40        khajiiti  Mojtaba/Fatima Jahan
7      41+42+' '+45+46       43+44+' '+45+46        argonians Tiberius/Tabia Caesar
(todo)
```

## Ruler names
