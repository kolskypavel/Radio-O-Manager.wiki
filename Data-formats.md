# Data formats
ARDF manager supports following formats. All files expect UTF-8 encoding. Parameters marked with * are voluntary. There are no spaces after semicolons in the files, it is used here only for better readability of this documentation.

## 1. Race import / export
### ARDF JSON
The main format ARDF Manager uses is the ARDF JSON. Because ARDF Manager operates as a single-race manager, it uses only the data in the race property. Please refer to the [specific page](https://github.com/kolskypavel/ARDF-Manager_mobile/wiki/ARDF-JSON) for more information.

## 2. Categories import / export
Categories with new names will be created, the ones with existing names will be overriden by import.
### CSV
**Category format**

`Name; Gender (0 = woman, 1 = man); Max age; *Length; *Climb; *Order in results ; Follow race presets (0 = false, 1 = true); * Category race type ; *Category time limit in minutes; *Category band; *Category start time source; *Category finish time source ; Number of control points; Control points (see below)`

If follow race presets is set to 1 (true), than any of the category specific fields is ignored. If any of the fields is left blank, the preset of the race is used instead.

Race type can be one of the following:
 * CLASSIC
 * SPRINT
 * FOXORING
 * LONG
 * ORIENTEERING

Start time source can be one of the following:
 * DRAWN_TIME - time from the start list
 * START_CONTROL - time from the start SI control
 * FIRST_CONTROL - time from the first control point

Finish time source can be one of the following:
 * FINISH_CONTROL - time from the finish SI control
 * LAST_CONTROL - time from the last control point

**Control point format** (separated by spaces)

`SI code[!/B] - ! for separator, B for beacon` - example `31 32 33B` or `31 32 33! 41 42 99B`

Only the SI codes are entered. The aliases are managed separately in the alias edit dialog.

**Category file example**
```
M20;1;39;9.3;30.0;0;1;;;;;6;31 32 33 34 35 99B
W20;0;34;3.0;20.0;1;0;SPRINT;30;DRAWN_TIME;FINISH_CONTROL;7;31 32 36! 41 42 43 99B
```

## 3. Competitors import / export
### CSV
**Competitor data**

`*SI number; Start number; First name; Last name; *Category; Gender (0 = woman, 1 = man); *Birth year; *Club; *Index; *Relative start time `

The relative start time format used is `MM:ss` (ex.`99:20` or `122:41`) from start 00.

**Example competitor file**
```
200200;1;John;Test;M20;1;2000;AC Prague;AAP0004;35:00 
140201;2;Alice;Brown;W21;0;1995;Berlin Runners;BRR9555;40:00
220202;3;Mark;Smith;M35;1;1988;Helsinki Foxes;HLO8806;35:00
4003;4;Emily;Johnson;W18;0;2005;AC Prague;AAP0557;40:00
15504;5;Daniel;Lee;M45;1;1978;Helsinki Foxes;HLO7808;45:00
```

**Competitor starts**

`Start number; Relative start time in mm:ss (FROM START 00); SI number*`

The competitors are matched by their start numbers. The SI number gets overriden when entered (if not duplicate).

**Example competitor starts file**
```
2;20:00;200200
3;30:00;123456
4;15:00;8888
```

## 4. Results export

### CSV
First row is race header, then each next row is either a category header, or a competitor result - specified by the first column. The structure is following:

* Race header
* Header Category 1
* Result in cat 1
* Result in cat 1
* Header Category 2
* Result in cat 2
* Result in cat 2

... and so on

#### Race header
`RH (race header); Race name; Start datetime 00; Race type; Race level; Race band; Race time limit `

The start time 00 is in the [ISO 8601](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html) Localdate time format (ex. 2011-12-03T10:15:30).

Race type can be one of the following:
 * CLASSIC
 * SPRINT
 * FOXORING
 * LONG
 * ORIENTEERING

Race level can be one of the following:
 * INTERNATIONAL
 * NATIONAL
 * REGIONAL
 * DISTRICT
 * PRACTICE
 * OTHER

Race band can be one of the following:
 * M2
 * M80
 * COMBINED

#### Category header
`CH (category header); Category name; Category race type; Limit; Band; Length; Climb; Control point string (see below)`

The control point string uses aliases if available, otherwise SI codes separated by spaces. Spectator control is marked with `!`, beacon with `B`. If B is used as a beacon alias, the output is `BB`. 

Example: `1 2 3 4 5 MB`, `R1 R2 R3 R4 R5 BB` (aliases) or `31 32 33 34! 41 42 99B` (SI codes).

#### Result
`R (result header); Category name; Place; Result status; Last name; First name; Start number; Index; Club name; Run time; Number of control points found; Punches (see bellow)`

The run time format used is `MM:ss` (ex.`99:20` or `122:41`). 

Result status can be one of the following:
 * OK - valid
 * MP - misspunched (used in orienteering)
 * DNS - did not start
 * DNF - did not finish
 * DSQ - disqualified
 * NR - no ranking (less than 2 controls on classics)
 * OVT - overtime
 * UNF - unofficial (not counted into official results)

**Punches specification**

`Alias (or code), Split time, Punch status`

Punches include finish punch as a last punch, with an alias `F`. The split time format used is `MM:ss` (ex.`99:20` or `122:41`). Each punch sequence is separated by a hashtag `#`.

Punch status can be one of the following:

 * OK - valid
 * MP - misspunch (used in orienteering / beacon was not last control point)
 * DP - duplicate punch
 * AD - additional punch (unknown SI code)
                         
Example string: `1,09:22,OK#3,04:21,OK#3,00:02,DP#B,4:44,OK#F,00:10,OK`

#### Results file example
``` 
RH;City Marathon;2024-12-01T08:30:00;CLASSIC;NATIONAL;M2;240
CH;Men's Elite;ORIENTEERING;120;M2;10.5;500;1 2 3 4 5 6 7 8
R;Men's Elite;1;OK;Novák;Petr;101;CZE123;Running Club;55:20;9;1,05:30,OK#2,10:40,OK#3,15:00,OK#4,20:15,OK#5,25:40,OK#6,30:50,OK#7,40:10,OK#8,50:20,OK#F,55:20,OK
R;Men's Elite;2;MP;Dvořák;Jan;102;CZE124;Fast Track;58:10;8;1,05:40,OK#2,11:00,OK#3,15:50,OK#4,21:10,OK#5,26:40,OK#8,32:00,MP#7,41:30,MP#8,51:50,OK#F,58:10,OK
CH;Women's Elite;CLASSIC;120;M2;10.5km;500m;1 2 3 4 5 6 7 BB
R;Women's Elite;1;OK;Krejčí;Anna;201;CZE223;Trail Runners;60:50;9;1,06:20,OK#2,12:30,OK#3,17:10,OK#4,23:20,OK#5,29:40,OK#6,35:50,OK#7,45:10,OK#8,56:20,OK#F,60:50,OK 

```

## 5. Readout data export
In case the punching data will be further processed, the following CSV format is used. Last two fields are repeated for every control point:

`SI number; Check time; Start time; Finish time; Number of control points; SI code; Time in hh:mm:ss`

Example readout file
```
12345;10:25:23;10:30:00;10:55:22;3;31;10:35:22;32;10:43:19;36;10:49:59
8888;13:12:11;13:15:00;15:11:09;4;41;13:41:33;42;14:21:33;45;14:51:33;99;15:09:53
```
