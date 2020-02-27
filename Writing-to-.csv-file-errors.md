**Spaces between each line when writing to a csv file**

eg.

THIS :(        Instead of this
1,2,3          1,2,3
               4,3,4
4,3,4          4,2,3

4,2,3

This problem is caused by a problem in this line:

f = open(path, "w", newline = '')

You are most likely missing **newline = ''**