[Contents](Contents)

The file can be read or written by Excel or OpenOffice.

![](https://github.com/mike47j/cpbserver/blob/master/images/csv.jpg)

First few lines of information with keyword and data separated by coma:
  * Tournament Name
  * Number of Targets 1 to 90
  * Options, each separated by space
    * Medals - Gold, Silver or Bronze medals allocated by age, round
    * Junior - Junior Championship
    * Best - Best Archer
    * Handicap
    * Team
    * WorldArchery
    * Dozen - score entry by dozen scores
    * Total - score entry by totals
  * Tournament date
  * Venue
  * Judges
  * Lady Paramount
  * Gentleman Patron
  * Tournament Organiser
  * Time of assembly
  * Weather

The keyword ARCHERS: marks the start of the archer data which starts with a line of column headings.

Third line onwards, data according to the column headings
  * Target 2 digits + letter A-F
  * Name
  * Club
  * Team code
  * Bow type R = Recurve, C = Compound, L = Longbow, B = Bare Bow
  * Gender, 2 formats for juniors
    * M = Senior Male, F = Senior Female,
    * JBU18 = Junior Boy under 18, JGU14 = Junior Girl under 14, ...
    * M01/01/01 or F01/01/01 for junior date of birth dd/mm/yy
  * Round
  * Handicap
  * Running Total
  * Tie Break 1 - Hits or X/10
  * Tie Break 2 - Golds, 5s, X/10, X or 9s
  * State - Inuse, Free, DNS, Retired
  * Number of Arrows shot
  * String of Arrows - A = Miss, B = 1, ... J = 9, K = 10, L = X
  * Classification - GMB, MB, B, 1, 2, 3, JMB, JB, KCB (used by allocation)


