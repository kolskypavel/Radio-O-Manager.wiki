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

`SI number*; Name; Surname; Category*; Gender (0 = woman, 1 = man); Birth year*; Club*;  Relative start time in mm:ss (FROM START 00)* ; Start number; Index / Callsign*`

Example line:
`200200; John; Test; M20; 1; 2000; AC Prague ; 35:00; 2; AAP0004`

**Competitor starts**

`Start number; Surname; Name; Category; Relative start time in mm:ss (FROM START 00) *; Real start time in hh:mm:ss*; Index; ;Club; SI number`

Either the relative start time or real start time must be entered, otherwise the line is invalid. The competitors are matched by their start numbers.

Example line (start 00 = 16:00):
`1; Test;John; M20; 20:00 ; 16:20; AAP0004;; AC Prague ; 200200`

## 4. Results export
//UNDER CONSTRUCTION 
### CSV
Each row is either a category header, or a competitor result. This is specified by the first column. The structure is following:

* Header Category 1
* Result in cat 1
* Result in cat 1
* Header Category 2
* Result in cat 2
* Result in cat 2

... and so on

#### Category header
`H [for header];Category name;Limit;Band;;`

#### Result
`R [Result];Category name;Place/Status if not OK;`

Example file:


## 5. Readout data export
In case the punching data will be further processed, the following CSV format is used. Last two fields are repeated for every control point:

`SI number; Check time; Start time; Finish time; Number of control points; SI code; Time in hh:mm:ss`

Example line: `12345; 10:25:23; 10:30:00; 10:55:22; 3; 31; 10:35:22 ;32; 10:43:19; 36; 10:49:59`
