[Contents](Contents)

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

The keyword ARCHERS: marks the start of the archer data which starts with a line of column headings. The headings can be in any order and columns with other headings are ignored.

Third line onwards, data according to the column headings
  * TARGET: 2 digits + letter A-F
  * NAME:
  * Club
  * Team code
  * Bow type R = Recurve, C = Compound, L = Longbow, B = Bare Bow
  * GENDER:
    * M = Man, W or F = Woman,
  * DATEOFBIRTH: in one of 2 formats
    * U18 = Junior under 18, U14 = Junior under 14, ...
    * 01/01/2001 for junior date of birth dd/mm/yyyy
  * Round
  * Handicap
  * Running Total
  * Tie Break 1 - Hits or X/10
  * Tie Break 2 - Golds, 5s, X/10, X or 9s
  * State - Inuse, Free, DNS, Retired
  * Number of Arrows shot
  * String of Arrows - A = Miss, B = 1, ... J = 9, K = 10, L = X
  * Classification - GMB, MB, B, 1, 2, 3, JMB, JB, KCB (used by allocation)


