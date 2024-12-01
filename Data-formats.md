# Data formats
ARDF manager supports following formats. All files expect UTF-8 encoding. Parameters marked with * are voluntary.

## 1. Race import / export
### ARDF JSON
The main format ARDF Manager uses is the ARDF JSON. Because ARDF Manager operates as a single-race manager, it uses only the data in the race property. Please refer to the [specific page](https://github.com/kolskypavel/ARDF-Manager_mobile/wiki/ARDF-JSON) for more information.

## 2. Categories import / export
Categories with new names will be created, the ones with existing names will be overriden by import.
### CSV
**Category format**

`Name; Gender (0 = woman, 1 = man); Max age; *Length; *Climb; *Order in results ; *Race type (0 = classics, 1 = sprint, 2 = foxoring, 3 = orienteering); Time limit in minutes; Start source (0 = drawn, 1 = start control; 2 = first control); Finish source (0 = finish control, 1 = last control); Number of control points; Control points (see below)`

Control point format (separated by spaces)

`SI code[!/B] - ! for separator, B for beacon` - example `31 32 33B` or `31 32 33! 41 42 99B`

Example line:
`M20;1;40;4.3;30.0;0;0;120;;;5;31 32 33 34 35 99B`


## 3. Competitors import / export
### CSV
**Competitor data**

`SI number*; First name; Last name; Category*; Gender (0 = woman, 1 = man); Birth year*; Club*;  Relative start time in mm:ss (FROM START 00)* ; Start number; Index*`

Example line:
`200200; John; Test; M20; 1; 2000; AC Prague ; 35:00; 2; AAP0004`

**Competitor starts**

`Start number; Relative start time in mm:ss (FROM START 00); SI number*`

The competitors are matched by their start numbers. The SI number gets overriden when entered (if not duplicate).

Example line:
`2; 20:00; 200200`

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

Race band can be one of the following
 * M2
 * M80
 * COMBINED

#### Category header
`CH (category header); Category name; Limit; Band; Length; Climb; Control point string (see below)`

The control point string uses aliases if available, otherwise SI codes separated by spaces. Example: `1 2 3 4 5`

#### Result
`R (result header); Category name; Place; Result status; Last name; First name; Start number; Index; Club name; Run time; Number of control points found; Punches (see bellow)`

The run time format used is `MM:ss` (ex.`99:20` or `122:41`). 

Result status can be one of the following:
 * OK - valid
 * MP - misspunched (used in orienteering)
 * DNS - did not start
 * DNF - did not finish
 * NR - no ranking (less than 2 controls on classics)
 * OVT - overtime
 * UNF - unofficial (not counted into official results)

**Punches specification**

`Alias (or code), Split time, Punch status`

Punches include finish punch as a last punch, with an alias `F`. The split time format used is `MM:ss` (ex.`99:20` or `122:41`). Each punch sequence is separated by a hashtag (`#`).

Punch status can be one of the following:

 * OK - valid
 * MP - misspunch (used in orienteering / beacon was not last control point)
 * DP - duplicate punch
 * AD - additional punch (unknown SI code)
                         
Example string: `1,09:22,OK#3,04:21,OK#3,00:02,DP#B,4:44,OK#F,00:10,OK`

#### Results file example


## 5. Readout data export
In case the punching data will be further processed, the following CSV format is used. Last two fields are repeated for every control point:

`SI number; Check time; Start time; Finish time; Number of control points; SI code; Time in hh:mm:ss`

Example line: `12345; 10:25:23; 10:30:00; 10:55:22; 3; 31; 10:35:22 ;32; 10:43:19; 36; 10:49:59`
