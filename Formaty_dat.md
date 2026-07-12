# Formáty dat
Radio-o Manager podporuje následující formáty. Všechny soubory očekávají kódování UTF-8. Parametry označené `*` jsou nepovinné. Ve skutečných souborech nejsou mezery za středníky – zde jsou použity pouze pro přehlednost dokumentace.

## 1. Import / export závodu
### ARDF JSON
Hlavní formát, který Radio-o Manager používá, je ARDF JSON. Protože Radio-o Manager funguje v rámci jednoho závodu, používá pouze data v poli `race`. Podrobnosti najdete na [specifické stránce](https://github.com/AROB-CR/radio-o-standards/tree/main/ardf-json).

## 2. Import / export kategorií
Kategorie s novými názvy budou vytvořeny, stávající budou při importu přepsány.

### CSV  
**Formát kategorie**

`Název; Pohlaví (0 = žena, 1 = muž); Max. věk; *Délka; *Převýšení ; Použít nastavení závodu (0 = ne, 1 = ano); *Typ závodu specifický pro kategorii ; *Časový limit kategorie v minutách; *Pásmo kategorie; Kontroly (viz níže)`

Pokud je „Použít nastavení závodu“ nastaveno na 1 (ano), pak se ignorují všechna specifická pole kategorie. Pokud je jakékoli pole prázdné, použije se hodnota z nastavení závodu.

Typ závodu může být jeden z následujících:
 * CLASSIC
 * SPRINT
 * FOXORING
 * LONG
 * ORIENTEERING

Pásmo závodu může být jedno z následujících:
 * M2
 * M80
 * COMBINED

**Formát kontrol bodů** (oddělené mezerami)

`SI kód[!/B]` – `!` znamená divácká kontrola, `B` znamená maják – např. `31 32 33B` nebo `31 32 33! 41 42 99B`

Zadávají se pouze SI kódy. Aliasy se spravují zvlášť v dialogu pro úpravu aliasů.

**Příklad souboru kategorií**
```
M20;1;39;9.3;30.0;1;;;;31 32 33 34 35 99B
W20;0;34;3.0;20.0;0;SPRINT;30;M80;31 32 36! 41 42 43 99B
```

## 3. Import / export závodníků
### CSV  
**Data závodníků**

`*SI čip; *Startovní číslo; Jméno; Příjmení; *Kategorie; Pohlaví (0 = žena, 1 = muž); *Rok narození; *Klub; *Index; *Relativní startovní čas; *Půjčení SI (0 = ne, 1 = ano)`

Formát relativního startovního času je `MM:ss` (např. `99:20` nebo `122:41`) od času 00.

**Příklad souboru závodníků**
```
200200;1;John;Test;M20;1;2000;AC Prague;AAP0004;35:00;0 
140201;2;Alice;Brown;W21;0;1995;Berlin Runners;BRR9555;40:00;1
220202;3;Mark;Smith;M35;1;1988;Helsinki Foxes;HLO8806;35:00;1
4003;4;Emily;Johnson;W18;0;2005;;;40:00;0
15504;5;Daniel;Lee;M45;1;1978;Helsinki Foxes;HLO7808;45:00;0
```

**Starty závodníků**

`Startovní číslo; Relativní startovní čas ve formátu mm:ss (OD STARTU 00); *SI číslo`

Závodníci jsou párováni podle startovního čísla. SI číslo se při zadání přepíše (pokud není duplicitní).

**Příklad souboru startů**
```
2;20:00;200200
3;30:00;123456
4;15:00;8888
```

## 4. Export výsledků

### CSV  
První řádek je hlavička závodu, každý následující je buď hlavička kategorie, nebo výsledek závodníka – určeno podle prvního sloupce. Struktura je následující:

* Hlavička závodu
* Hlavička Kategorie 1
* Výsledek v kategorii 1
* Výsledek v kategorii 1
* Hlavička Kategorie 2
* Výsledek v kategorii 2
* Výsledek v kategorii 2

... atd.

#### Hlavička závodu  
`RH (race header); Název závodu; Startovní čas 00; Typ závodu; Úroveň závodu; Pásmo závodu; Časový limit`

Startovní čas 00 je ve formátu [ISO 8601](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html), např. `2011-12-03T10:15:30`.

Typ závodu:
 * CLASSIC
 * SPRINT
 * FOXORING
 * LONG
 * ORIENTEERING

Úroveň závodu:
 * INTERNATIONAL
 * NATIONAL
 * REGIONAL
 * DISTRICT
 * PRACTICE
 * OTHER

Pásmo závodu:
 * M2
 * M80
 * COMBINED

#### Hlavička kategorie  
`CH (category header); Název kategorie; Typ závodu kategorie; Limit; Pásmo; Délka; Převýšení; Kontroly (viz níže)`

Kontroly používají aliasy, pokud jsou k dispozici, jinak SI kódy oddělené mezerami. Divácká se značí `!`, maják `B`. Pokud je `B` alias pro maják, výstup je `BB`.

Příklad: `1 2 3 4 5 MB`, `R1 R2 R3 R4 R5 BB` (aliasy) nebo `31 32 33 34! 41 42 99B` (SI kódy).

#### Výsledek
`R (result header); Název kategorie; Umístění; Status výsledku; Příjmení; Jméno; Startovní číslo; Index; Název klubu; Čas běhu; Počet nalezených kontrol; Ražení (viz níže)`

Formát času běhu: `MM:ss` (např. `99:20`).

Stav výsledku:
 * OK – validní
 * MP – chybné ražení (pro OB)
 * DNS – nestartoval
 * DNF – nedokončil
 * DSQ – diskvalifikován
 * NR – bez hodnocení (méně než 2 kontroly u klasiky)
 * OVT – překročení limitu
 * UNF – neoficiální (nezapočítává se do oficiálních výsledků)

**Specifikace ražení**

`Alias (nebo kód), Mezičas, Stav ražení`

Ražení obsahuje i cíl jako poslední bod – alias `F`. Formát mezičasu: `MM:ss`. Každé ražení je odděleno znakem `#`.

Stav ražení:
 * OK – platné
 * MP – chyba ražení (např. maják nebyl poslední)
 * DP – duplicitní ražení
 * AD – neznámé ražení (neznámý SI kód)

Příklad: `1,09:22,OK#3,04:21,OK#3,00:02,DP#B,4:44,OK#F,00:10,OK`

#### Příklad souboru výsledků
```
RH;City Marathon;2024-12-01T08:30:00;CLASSIC;NATIONAL;M2;240
CH;Men's Elite;ORIENTEERING;120;M2;10.5;500;1 2 3 4 5 6 7 8
R;Men's Elite;1;OK;Novák;Petr;101;CZE123;Running Club;55:20;9;1,05:30,OK#2,10:40,OK#3,15:00,OK#4,20:15,OK#5,25:40,OK#6,30:50,OK#7,40:10,OK#8,50:20,OK#F,55:20,OK
R;Men's Elite;2;MP;Dvořák;Jan;102;CZE124;Fast Track;58:10;8;1,05:40,OK#2,11:00,OK#3,15:50,OK#4,21:10,OK#5,26:40,OK#8,32:00,MP#7,41:30,MP#8,51:50,OK#F,58:10,OK
CH;Women's Elite;CLASSIC;120;M2;10.5km;500m;1 2 3 4 5 6 7 BB
R;Women's Elite;1;OK;Krejčí;Anna;201;CZE223;Trail Runners;60:50;9;1,06:20,OK#2,12:30,OK#3,17:10,OK#4,23:20,OK#5,29:40,OK#6,35:50,OK#7,45:10,OK#8,56:20,OK#F,60:50,OK 
```

## 5. Export surových čipových dat
Pokud budou data z ražení dále zpracovávána, použije se následující CSV formát. Poslední dvě pole se opakují pro každou kontrolu:

`SI čip; Čas kontroly; Startovní čas; Čas cíle; Počet kontrol; SI kód; Čas ve formátu hh:mm:ss`

Příklad souboru:
```
12345;10:25:23;10:30:00;10:55:22;3;31;10:35:22;32;10:43:19;36;10:49:59
8888;13:12:11;13:15:00;15:11:09;4;41;13:41:33;42;14:21:33;45;14:51:33;99;15:09:53
```