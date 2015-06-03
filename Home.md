

###**First Task**
###Data :
We are going to use the data under data/pagecounts
You can download [here](http://d12yw77jruda6f.cloudfront.net/training-downloads.zip)
`val file=sc.textFile("hdfs://localhost:8020/mnt/omega/pagecounts/")`
####1. Count number of entries in the file?
>//load data file from hdfs
>val file=sc.textFile("hdfs://localhost:8020/mnt/omega/pagecounts/")
>//slip the file content by "\n"
>val entries=file.flatMap(line=>line.split("\n"))
>//get the count of no of lines present in the file
>entries.count

####2. Create histogram of pages per language (the 2nd column), i.e. how many pages in each language there is?
>//from step 1.
>//split lines by space count language(2 column) 
>val count = entries.map(line=>(line.split(" ").(1),1)).reduceByKey((w,c)=>w+c)
>//print with foreach
>count.foreach(println)

###3. Create sorted RDD of the top 100 languages with their page count.
> //from step 2
> //sortByKey and take first 100 items
>val orderByKeyCount=count.sortByKey(true).take(100).foreach(println)
>//sort key by using sortBy
>val sortbyKeyCount = count.sortBy(c => c._1, false).take(100). foreach(println)
>//sort value by using sortBy
>val sortbyValueCount = count.sortBy(c => c._2, true). take(100).foreach(println)

###Questions:

####What is a RDD? What is it used for?
RDD is resilient(recoverable) Distributed data-set "RDD is fault tolerant and parallel data structure, it allows your to  stored it In-Memory, allow to make data partitioning, placement, manipulation  with lots of rich operations "
####What are the differences between Spark transformations and Spark actions?
Spark transformations are lazy evaluations, it will just remember the transformation applied to the given data-set. it computes only when actions are performed.

Spark actions: where actually process  or computation is going to happen and it will return result to driver program or external storage's. 