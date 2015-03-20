The Tournament Organiser keeps his record of entries in Excel, he uses columns A to U for data. To covert this to data for scoring takes several steps.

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
    

