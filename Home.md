Programming Questions during Big Data Interview

**1.Word Count Program Using PySpark**
   spark=SparkSession.builder.master("local").appName("wordCount").getOrCreate()
   sc=spark.sparkContext
   text_file=sc.textFile("abc.txt")
   counts=textfile.flatMap(lamda line:line.split(" ")).map(lamda word:(word,1)).reduceByKey(lamda x,y:x+y)
   # Printing each word with its respective count
    output = counts.collect()
    for (word, count) in output:
        print("%s: %i" % (word, count)) 




