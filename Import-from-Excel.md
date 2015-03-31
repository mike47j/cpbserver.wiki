The Tournament Organiser keeps his record of entries in Excel, he uses columns A to U for data. To covert this to data for scoring takes several steps. Since everyone will have their own format for the data this is just some ideas on converting to the data needed by this scoring system.

1. Create a basic data.csv file by running the server and entering some information, name of tournament, date, judges etc. Then exit the server.
2. Open the Excel spreadsheet and data.csv in Excel or OpenOffice, I use openOffice which uses ; instead of , to separate arguments to functions.
3. Copy the 2nd line from data.csv into some unused columns of the TO's spreadsheet.
4. Write some expressions to convert the TO's data to that needed by the scoring server.
5. Copy the columns back to the data.csv file using paste special

TARGET: Assuming TARGET is column V, the first cell in the column V2 should be 01A, the next cell V3:
    
    =IF(RIGHT(V2;1)<>"D";CONCATENATE(LEFT(V2;2);CHAR(CODE(RIGHT(V2;1))+1));RIGHT(CONCATENATE("0";VALUE(LEFT(V2;2))+1;"A");3))
    
This can then be copied all the way down the column.

NAME: column W, in this case the name is held in 2 columns, surname in column A, first name in column B, so W2 is:
    
    =CONCATENATE(B2;" ";A2)
    
CLUB: Column X, if this is unknown and left blank, it will be converted to a 0, so X2 is:
     
    =IF(C2=0;"";C2)
    
TEAM: This is not a team competition, so leave it blank.

BOW: Only the first character of the data in column E is needed so cell Z2 is =LEFT(E2;1)

GENDER: The TO has the gender M or F in column G and the date of birth for a junior in column H. Excel converts a date to a number, so it needs converting back to dd/mm/yy format in cell AA2
    
    =IF(H2=0;G2;CONCATENATE(G2;RIGHT(CONCATENATE("0";DAY(H2));2);"/";RIGHT(CONCATENATE("0";MONTH(H2));2);"/";RIGHT(YEAR(H2);2)))
    
ROUND: The TO puts an x in a column J to P for each round so they can be totalled using =COUNTIF(J2:J154;"x"). He also deletes the x if they withdraw. So AB2 is a little complex since K and L are the same round with different name.
     
    =IF(J2="x";J$1;IF(K2="x";"Hereford / Bristol 1";IF(L2="x";"Hereford / Bristol 1";IF(M2="x";M$1;IF(N2="x";N$1;IF(O2="x";O$1;IF(P2="x";P$1;"")))))))
    
STATE: column AG should be "Inuse" except where the archer has withdrawn. So AG2 is =IF(AB2="";"Free";"Inuse")

