### Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.

### Present your use case in map reduce paradigm as shown below (for word count)

### Usecase:

This program takes text data as input processes it and generates an output containing the word count of all the words in the input file with alphabets sorted in ascending order.

### Program:

This the spark program that reads the input file, counts the number of words in the text file using Spark Transformation like **map, flatMap, sortByKey** and Spark Actions like **forEach(), collect(), count()** and creates an output file and stores the result in the output file.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-2/Documentation/Screenshots/Program.png]]

### Input:

This is the input file which is processed to get the word count

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-2/Documentation/Screenshots/Input.png]]

### Output:

This is the output file containing count of words with alphabets sorted in ascending order.

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-2/Documentation/Screenshots/Output.png]]

### MapReduce Diagram:

This is the MapReduce diagram of the Usecase

[[https://github.com/ManasaReddyThipparthi/BigData-Spring2017/blob/master/LabAssignment-2/Documentation/Screenshots/MapReduce.PNG]] 