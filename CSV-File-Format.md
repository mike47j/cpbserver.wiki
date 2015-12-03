[Contents](Contents) [Next](AGB-Data-Export)

The file "data.csv" is read when the server starts, and is written a few seconds after a change is made. It can be read or written by Excel or OpenOffice.

![](https://github.com/mike47j/cpbserver/blob/master/images/csv.jpg)

```
VER:,2,
HEADER:,"Test Competition 2015"
VENUE:,"Test Location"
TO:,"Tournament Organizer"
DATE:,"01/09/2015"
TIME:,"09:45am"
JUDGES:,"TBA"
PARAMOUNT:,"TBA"
PATRON:,""
WEATHER:,""
TARGETS:,20
OPTIONS:,Medals Junior Round 
ARCHERS:,
TARGET,FORENAME,SURNAME,CLUB,TEAM,BOW,GENDER,DATEOFBIRTH,ROUND,HANDICAP,TOTAL,TIEBREAK1,TIEBREAK2,STATE,ARROWCNT,ARROWS,CLASS,AGB,NOTES,
01A,Liam,Patel,CPB,D,Longbow,M,,York,56.0,31,11,0,Inuse,24,AAAAAADDBAAAHFBAAAFDBBBA,,124611,,
01B,Noah,Wilson,CPB,E,Longbow,M,,York,51.0,50,14,1,Inuse,24,FFDAAADDBAAAHFBBAAJDDBAA,,124624,,
01C,Jacob,Young,CPB,C,Bare Bow,M,,York,38.0,133,21,4,Inuse,24,JJHFFFJHHFAAJHFFFAHHFFFF,,124603,,
01D,Mason,Jones,CPB,D,Bare Bow,M,,York,45.0,88,22,1,Inuse,24,FDBBAAHFDDDBJHFDDBHHHFBB,,124618,,
02A,Ethan,James,CPB,B,Compound,M,U18,York,50.0,31,11,0,Inuse,24,AAAAAADDBAAAHFBAAAFDBBBA,,124594,,
02B,Benjamin,Walker,CPB,A,Recurve,M,,York,31.0,152,24,6,Inuse,24,JJHHFFJHFDDDJJJFFFHHHHFF,,124579,,
02C,James,Morris,CPB,C,Recurve,M,,York,46.0,88,20,1,Inuse,24,HHFFDBHFDBBAJHFDBAFFFDAA,,124604,,
02D,William,Thompson,CPB,E,Bare Bow,M,,York,40.0,118,24,0,Inuse,24,HHFFDDHHHDDBHHFFFBHFFFFD,,124632,,
03A,Michael,Brown,CPB,E,Compound,M,,York,48.0,88,20,1,Inuse,24,HHFFDBHFDBBAJHFDBAFFFDAA,,124621,,
03B,Daniel,Wright,CPB,B,Recurve,M,,York,37.0,133,21,4,Inuse,24,JJHFFFJHHFAAJHFFFAHHFFFF,,124586,,
03C,Jayden,Hall,CPB,C,Recurve,M,,York,48.0,71,21,0,Inuse,24,FFDDBADDDBAAHFDDBBFFFDDD,,124605,,
03D,,,,,,M,,York,100.0,0,0,0,Free,0,,,,,
```
The first line should be VER:,2,
The next few lines of information with keyword and data separated by coma, each line is optional and the lines can be in any order.

Keyword | data
:------:|:----:
VER: | 2 (must be the first line)
HEADER: | Tournament Name
TARGETS: | Number of Targets 1 to 90
OPTIONS: | Options, each separated by space
DATE: | Tournament date
VENUE: | Tournament location
JUDGES: | The names of all the judges
PARAMOUNT: | The Lady Paramount or
PATRON: | The name of the Gentleman Patron
TO: | The name and address of the Tournament Organiser
TIME: | Time of assembly
WEATHER: | Summary of the weather for the results list
ARCHERS: | must be the last line of this section

OPTIONS:
 * Round - Results by Round, Bow and Gender
 * Medals - Gold, Silver or Bronze medals allocated by age, round
 * Junior - Junior Championship
 * Best - Best Archer
 * Handicap - Handicap competition and results
 * Team - Team competition and results
 * Dozen - score entry by dozen scores
 * Total - score entry by totals

The keyword ARCHERS: marks the start of the archer data which starts with a line of column headings. The columns are optional and can be in any order. Columns with other headings such as ADDRESS or EMAIL are ignored.

Keyword | data
:------:|:----:
TARGET | 2 digits + letter A-F
FORENAME | Forename
SURNAME | Family name
NAME | First forename and Surname (separate columns are better)
CLUB | club name
TEAM | Team code for team competitions
BOW | R = Recurve, C = Compound, L = Longbow, B = Bare Bow
GENDER | M = Man, W or F = Woman,
DATEOFBIRTH | in one of 2 formats, U18 = Junior under 18 or dd/mm/yyyy for junior date of birth
ROUND | Round name
HANDICAP | for handicap competitions
TOTAL | Running Total
TIEBREAK1 | First Tie Break - Hits or X/10
TIEBREAK2 | Second Tie Break - Golds, 5s, X/10, X or 9s
STATE | Inuse, Free, DNS, Retired, DQ
ARROWCNT | Number of Arrows shot
ARROWS | String of Arrow scores - A = Miss, B = 1, ... J = 9, K = 10, L = X
CLASS | AGB Classification - GMB, MB, B, 1, 2, 3, JMB, JB, KCB (used by allocation)
NOTES | Anything affecting target allocation eg Wheelchair

