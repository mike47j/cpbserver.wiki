[Contents](Contents) [Next](Set-Up)

With a wifi connection to the network, anyone can get the leader board by connecting to the network and  entering the server address eg: http://192.168.1.64. For a scrolling large screen display then  http://192.168.1.64/scroll

The normal display is separate lists by round, gender and bow type, juniors are in the same list with a J after their name.

In our tournament Medals are given for shooting the round for your age (or longer). For Juniors as Gold, Silver and Bronze medals are given. For Seniors only Gold for 1 to 3 archers completing the round (DNS or retired not counting), Gold and Silver for 4 to 6 archers, Gold, Silver and Bronze for 7 or more archers. Since juniors are in the same result list as seniors the medals may not be the top 3 places in a list.

![](https://github.com/mike47j/cpbserver/blob/master/images/leader1.jpg)!

The junior championship was needed because we have trophies. Junior championship points are calculated as scores are entered. The archers score is divided by the score for that round that someone with a Bowmen classification in the same age group would be expected to get and multiplying by 2000. The score for the round is calculated using David Lane's equations from the Bowman handicap level. eg. After 24 arrows Nathan has 152, the Gents Recurve U12 Junior Bowmen average score (handicap 69) is 765.068 so 152 / 765.068 x 2000 = 397.350 points. The fraction is not shown but used to tie break. 

Bow | Female | Girl U18 | Girl U16 | Girl U14 | Girl U12 | Male | Boy U18 | Boy U16 | Boy U14 | Boy U12
:-------:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:|:----:
Compound | 29 | 38 | 49 | 55 | 63 | 23 | 32 | 38 | 48 | 56
Recurve  | 41 | 48 | 58 | 64 | 70 | 36 | 39 | 48 | 58 | 69
Bare Bow | 57 | 59 | 65 | 72 | 78 | 49 | 57 | 60 | 67 | 75
Longbow  | 65 | 64 | 70 | 77 | 83 | 60 | 62 | 65 | 72 | 81

![](https://github.com/mike47j/cpbserver/blob/master/images/leaderj.jpg)

The handicap leader board is calculated from the archers score + 1440 -
the handicap score for the number of arrows and distance shot so far. So before an arrow is shot, everyone will have an adjusted score of 1440, and those shooting above their handicap will see this increase as the round progresses. If you want to include a VI round in the handicap tournament then you can use David Lane's algorithm to produce handicap tables for their rounds. http://www.crystalpalacebowmen.org.uk/handicap.shtml

![](https://github.com/mike47j/cpbserver/blob/master/images/leaderh.jpg)

![](https://github.com/mike47j/cpbserver/blob/master/images/leadert.jpg)
