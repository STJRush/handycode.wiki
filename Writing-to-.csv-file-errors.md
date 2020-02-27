## Spaces between each line when writing to a csv file

eg.


    `1,2,3`
                        
    `4,3,4`         

    `4,2,3`

instead of 

    `1,2,3`                        
    `4,3,4`         
    `4,2,3`

This problem is caused by a problem in this line:

f = open(path, "w", newline = '')

You are most likely missing **newline = ''**


## IndexError: list index out of range

This happens because python is trying to edit a column 3 of your .csv file when you file only has a column 1 and 2.

OR

This happens because your .csv file is empty or missing a column that was supposed to be there.


Either way, you need to open your .csv file and check how many columns there are. Remember to start counting at zero. The first column is column 0, the second is column 1, the third is 2 etc. 


## FileNotFoundError: [Errno 2] No such file or directory: 'whatever.csv'

It's exactly as it says. Either

1) You forgot to put your python code (.py file) into the same folder as the .csv file.

2) You have changed the name of your .csv file and have forgotten to update the code replacing the old with the new file name.