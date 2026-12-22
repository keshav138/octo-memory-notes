import org.apache.spark.sql.SparkSession


val spark = SparkSession.builder().master("local[1]").appName("SparkExample").getOrCreate()

val df = spark.read.option("header", true).csv("C:/Users/ASUS/Desktop/Cluster Computing/u4/color.csv")
df.printSchema()
df.show()

df.createOrReplaceTempView("table")


spark.sql("select * from table").show()



----

import spark.implicits._
import org.apache.spark.sql.SparkSession

val spark = SparkSession.builder().master("local[1]").appName("SparkExample2").getOrCreate()

val rdd = spark.sparkContext.parallelize(Seq(("John", 30, "IT", 50000),("Alice", 35, "HR", 60000),("Bob", 40, "Finance", 70000)))

val df = rdd.toDF("Name", "Age", "Department", "Salary")
df.show()
df.createOrReplaceTempView("emp")

val avgAge = spark.sql("select avg(age) as  average_age from emp")
avgAge.show()

----


import org.apache.spark.sql.SparkSession
val spark = SparkSession.builder().master("local[1]").appName("SparkExample").getOrCreate()

val rdd = spark.sparkContext.parallelize(Seq)
val df = rdd.toDF("NAME", "AGE", "DEPARTMENT", "SALARY")
df.show()
df.createOrReplaceTempView("Emp")

spark.sql("").show()
