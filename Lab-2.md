# Lab Assignment 2:
# Question:
Write a spark program with an interesting use case using text data as the input and program should have at least Two Spark Transformations and Two Spark Actions.  
#Program:
import org.apache.spark.{SparkConf, SparkContext}

object lab2 {

  def main(args: Array[String]): Unit = {

    val sparkConf = new SparkConf().setAppName("Spark").setMaster("local[2]")
    val sc = new SparkContext(sparkConf)
    val string=sc.textFile("input")
    println("Enter the word you want to search:")
    val word=readLine()
    val line=string.flatMap(x=>(x.split("\n"))).filter(line=>(line.contains(" "+word+" ")))
    val pattern=string.flatMap(x=>x.split(" ")).filter(line=>line.contains(word)).map(temp=>(temp,1)).reduceByKey(_+_).sortBy(_._2,false)
    println("The lines which contains the word you entered:")
    line.foreach(println)
    line.saveAsTextFile("lines_output")
    println(("Count of words which contains the word you entered:"))
    pattern.foreach(println)
    pattern.saveAsTextFile("word count_output")

  }

}
# Screen shot:
# Input:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-2/documentation/search.png)
# Output:
## Lines which contains the words entered:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-2/documentation/lines.png)
## Count of words which contains the word you entered:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-2/documentation/words.png)
# Map-Reduce Program:
## Lines which contains the words entered:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-2/documentation/1.png)
## Count of words which contains the word you entered:
![](https://github.com/bharathkumarna/Big-Data-Analytics-and-Apps/blob/master/Lab-2/documentation/2.png)