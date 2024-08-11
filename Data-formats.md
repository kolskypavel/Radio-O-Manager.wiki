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

Control point format (separated by commas)

`SI code # Alias # Type (0 = standard, 1 = beacon, 2 = separator) # *Order # *Points (automatically 1)`

Example line:
`M20;1;40;4.3;30.0;0;0;120;;;5;31#F1#0#1#1,32#F2#0#2#1,33#F3#0#3#1,34#F4#0#4#1,35#F5#0#5#1`

### JSON 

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

### JSON

## 4. Results export
### CSV
### JSON

## 5. Readout data export
In case the punching data will be further processed, the following CSV format is used. Last two fields are repeated for every control point:

`SI number; Check time; Start time; Finish time; Number of control points; SI code; Time in hh:mm:ss`

Example line: `12345; 10:25:23; 10:30:00; 10:55:22; 3; 31; 10:35:22 ;32; 10:43:19; 36; 10:49:59`
