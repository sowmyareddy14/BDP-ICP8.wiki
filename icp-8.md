## ICP 8

## This ICP is about spark and word count written in scala.

## (1) Word Count implementation 

### Code uses map and flatMap functions as shown in the code. First the input file is split into words and then the words are collected using count() and key-value is generated as output which is word and wordcount.

## Code 

![](https://github.com/sowmyareddy14/BDP-ICP8/blob/master/Documentation/word-count-scala.PNG)

## Outputs for word count program

![](https://github.com/sowmyareddy14/BDP-ICP8/blob/master/Documentation/word-c-1.PNG)

![](https://github.com/sowmyareddy14/BDP-ICP8/blob/master/Documentation/word-c-2.PNG)

## (2) Secondary Sorting in Map Reduce

### First the data set( input data) is split by ',' and frame it with map function. Using groupByKey and map values with temperature then converting it into array and sorted it. Used HashPartitioner for partitioning.

## Code 

![](https://github.com/sowmyareddy14/BDP-ICP8/blob/master/Documentation/task-2-scala.PNG)

## Outputs for secondary sorting

![](https://github.com/sowmyareddy14/BDP-ICP8/blob/master/Documentation/task-2-out-1.PNG)

![](https://github.com/sowmyareddy14/BDP-ICP8/blob/master/Documentation/task-2-out-2.PNG)
