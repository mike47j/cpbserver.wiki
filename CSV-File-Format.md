[Contents](Contents) [Next](AGB-Data-Export)

The file can be read or written by Excel or OpenOffice.

![](https://github.com/mike47j/cpbserver/blob/master/images/csv.jpg)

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
 * Medals - Gold, Silver or Bronze medals allocated by age, round
 * Junior - Junior Championship
 * Best - Best Archer
 * Handicap
 * Team
 * WorldArchery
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

