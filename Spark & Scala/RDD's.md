# **Apache Spark RDDs — Coding Questions with Answers**

I’ve structured these around your **RDD1.pdf notes**, but I’ve changed the datasets and examples. Instead of asking one question for every individual operation, several questions combine multiple transformations and actions so you practise writing complete Spark programs.

The examples use **Scala with Spark RDDs**. Assume `sc` is your `SparkContext` and `spark` is your `SparkSession`.

## **Level 1 — RDD creation and basic transformations**

### **Q1. Create an RDD of employee salaries. Filter employees earning more than ₹40,000, increase their salaries by 10%, and display the results.**

**Answer:**

```
val salaries = sc.parallelize(Seq(
  ("Aman", 35000),
  ("Riya", 50000),
  ("Kabir", 45000),
  ("Neha", 30000),
  ("Arjun", 60000)
))

val result = salaries
  .filter(x => x._2 > 40000)
  .map(x => (x._1, x._2 * 1.10))

result.collect().foreach(println)
```

**What this covers:**

- `parallelize()` — creates an RDD from a collection.
    
- `filter()` — keeps records satisfying a condition.
    
- `map()` — transforms each record.
    
- `collect()` — brings results to the driver.
    
- `foreach()` — prints each result.
    

### **Q2. Create an RDD containing sentences. Extract all individual words, convert them to lowercase, remove empty strings, and count the total number of words.**

**Answer:**

```
val sentences = sc.parallelize(Seq(
  "Spark makes Big Data processing easier",
  "RDD supports distributed processing",
  "Spark is powerful"
))

val words = sentences
  .flatMap(_.split(" "))
  .map(_.toLowerCase)
  .filter(_.nonEmpty)

words.collect().foreach(println)

println("Total words: " + words.count())
```

**What this covers:**

- `flatMap()` — converts each sentence into multiple words.
    
- `map()` — converts words to lowercase.
    
- `filter()` — removes empty values.
    
- `count()` — returns the number of elements.
    

**Remember the difference:**

```
map()      // One input produces one output
flatMap()  // One input can produce multiple outputs
```

### **Q3. You have two RDDs containing product IDs. Combine them, remove duplicates, find their common elements, and display the final results.**

**Answer:**

```
val storeA = sc.parallelize(Seq(101, 102, 103, 104, 105))
val storeB = sc.parallelize(Seq(104, 105, 106, 107, 108))

// Combine both RDDs
val combined = storeA.union(storeB)

// Remove duplicates
val uniqueProducts = combined.distinct()

// Find common products
val commonProducts = storeA.intersection(storeB)

println("Combined:")
combined.collect().foreach(println)

println("Unique:")
uniqueProducts.collect().foreach(println)

println("Common:")
commonProducts.collect().foreach(println)
```

**What this covers:**

|Operation|Purpose|
|---|---|
|`union()`|Combines two RDDs, retaining duplicates|
|`distinct()`|Removes duplicate elements|
|`intersection()`|Returns elements common to both RDDs|

For example, `union()` retains both occurrences of `104`, while `distinct()` keeps only one.

## **Level 2 — Pair RDDs and grouping**

### **Q4. You have student names and their department codes. Group all students belonging to the same department.**

**Answer:**

```
val students = sc.parallelize(Seq(
  ("CS", "Aman"),
  ("IT", "Riya"),
  ("CS", "Kabir"),
  ("ECE", "Neha"),
  ("IT", "Arjun"),
  ("CS", "Meera")
))

val grouped = students.groupByKey()

grouped.collect().foreach(println)
```

**Possible output:**

```
(CS, CompactBuffer(Aman, Kabir, Meera))
(IT, CompactBuffer(Riya, Arjun))
(ECE, CompactBuffer(Neha))
```

**What this covers:**

- Pair RDDs — RDDs containing key-value pairs.
    
- `groupByKey()` — groups values having the same key.
    

The order of the groups and values is not guaranteed.

### **Q5. Given a list of transactions containing customer IDs and purchase amounts, calculate the total purchase amount for every customer.**

**Answer:**

```
val transactions = sc.parallelize(Seq(
  (101, 500),
  (102, 300),
  (101, 700),
  (103, 200),
  (102, 400),
  (101, 300)
))

val grouped = transactions.groupByKey()

val totals = grouped.map(x =>
  (x._1, x._2.sum)
)

totals.collect().foreach(println)
```

**Output:**

```
(101, 1500)
(102, 700)
(103, 200)
```

**What this covers:**

- `groupByKey()`
    
- `map()`
    
- Tuple access using `_1` and `_2`
    
- Aggregation using `sum`
    

### **Q6. You have two RDDs: one containing employee IDs and names, and another containing employee IDs and departments. Join them to display each employee's name and department.**

**Answer:**

```
val employees = sc.parallelize(Seq(
  (101, "Aman"),
  (102, "Riya"),
  (103, "Kabir"),
  (104, "Neha")
))

val departments = sc.parallelize(Seq(
  (101, "Finance"),
  (102, "IT"),
  (103, "HR"),
  (105, "Marketing")
))

val result = employees.join(departments)

result.collect().foreach(println)
```

**Output:**

```
(101, (Aman, Finance))
(102, (Riya, IT))
(103, (Kabir, HR))
```

**What this covers:**

- `join()` — combines two pair RDDs using common keys.
    
- Records without matching keys are excluded.
    
- This is an inner join.
    

Notice that employee `104` and department record `105` do not appear.

### **Q7. Given an RDD of product names and prices, sort the products by their names and display them in sorted order.**

**Answer:**

```
val products = sc.parallelize(Seq(
  ("Laptop", 55000),
  ("Keyboard", 1500),
  ("Monitor", 12000),
  ("Mouse", 800),
  ("Headphones", 2500)
))

val sorted = products.sortByKey()

sorted.collect().foreach(println)
```

**Output:**

```
(Headphones, 2500)
(Keyboard, 1500)
(Laptop, 55000)
(Monitor, 12000)
(Mouse, 800)
```

**What this covers:**

- Pair RDDs.
    
- `sortByKey()` — sorts records according to their keys.
    
- `collect()` — retrieves the sorted results.
    

### **Q8. Given a list of numbers, group them into even and odd categories using** `groupBy()`**. Then display the count of numbers in each category.**

**Answer:**

```
val numbers = sc.parallelize(1 to 20)

val grouped = numbers.groupBy(x =>
  if (x % 2 == 0) "Even" else "Odd"
)

val result = grouped.map(x =>
  (x._1, x._2.size)
)

result.collect().foreach(println)
```

**Output:**

```
(Even, 10)
(Odd, 10)
```

**What this covers:**

- `groupBy()` — groups normal RDD elements based on a function.
    
- `map()` — transforms grouped results.
    
- `size` — gets the number of elements in each group.
    

**Important distinction:**

|`groupBy()`|`groupByKey()`|
|---|---|
|Works on normal RDD elements|Works on pair RDDs|
|Groups using a function|Groups values using existing keys|

## **Level 3 — File handling, DataFrames and partitions**

### **Q9. Read a text file containing product reviews. Convert the contents into lowercase words, remove empty words, and count how many words are present.**

**Answer:**

```
val reviews = sc.textFile("D:/reviews.txt")

val words = reviews
  .flatMap(_.split(" "))
  .map(_.toLowerCase)
  .filter(_.nonEmpty)

println("Total words: " + words.count())

words.collect().foreach(println)
```

**What this covers:**

- `textFile()` — reads a text file into an RDD.
    
- Each line becomes an RDD element.
    
- `flatMap()` — extracts individual words.
    
- `map()` — transforms each word.
    
- `filter()` — removes empty strings.
    
- `count()` — counts elements.
    

### **Q10. Create a DataFrame containing city names and temperatures. Convert it into an RDD and extract only temperatures above 30°C.**

**Answer:**

```
import spark.implicits._

val df = Seq(
  ("Delhi", 38),
  ("Mumbai", 29),
  ("Jaipur", 35),
  ("Shimla", 22),
  ("Chennai", 34)
).toDF("city", "temperature")

val rdd = df.rdd

val result = rdd.filter(row =>
  row.getInt(1) > 30
)

result.collect().foreach(println)
```

**What this covers:**

- Creating a DataFrame.
    
- `.rdd` — converting a DataFrame into an RDD.
    
- RDD elements are `Row` objects.
    
- `getInt(1)` — accesses the temperature column by index.
    
- `filter()` — selects matching records.
    

The resulting RDD has the type:

```
RDD[org.apache.spark.sql.Row]
```

### **Q11. Create an RDD with four partitions. Reduce the number of partitions to two using** `coalesce()`**, and display the partition count before and after.**

**Answer:**

```
val data = sc.parallelize(
  Seq("Apple", "Mango", "Orange", "Banana",
      "Grapes", "Peach", "Guava", "Papaya"),
  4
)

println("Before: " + data.getNumPartitions)

val reduced = data.coalesce(2)

println("After: " + reduced.getNumPartitions)

reduced.collect().foreach(println)
```

**Output:**

```
Before: 4
After: 2
```

**What this covers:**

- `parallelize()` with a specified number of partitions.
    
- `getNumPartitions()` — checks partition count.
    
- `coalesce()` — reduces the number of partitions.
    
- `collect()` — retrieves the data.
    

Remember: `coalesce()` changes the partition count, not the actual data.

## **Level 4 — Combining multiple transformations**

### **Q12. You are given an RDD of examination marks containing student names and marks. Remove students scoring below 40, assign grades to the remaining students, and display the results.**

**Answer:**

```
val marks = sc.parallelize(Seq(
  ("Aman", 85),
  ("Riya", 32),
  ("Kabir", 72),
  ("Neha", 91),
  ("Arjun", 45),
  ("Meera", 28)
))

val result = marks
  .filter(x => x._2 >= 40)
  .map(x => {
    val grade =
      if (x._2 >= 80) "A"
      else if (x._2 >= 60) "B"
      else "C"

    (x._1, x._2, grade)
  })

result.collect().foreach(println)
```

**Output:**

```
(Aman, 85, A)
(Kabir, 72, B)
(Neha, 91, A)
(Arjun, 45, C)
```

**What this covers:**

- `filter()`
    
- `map()`
    
- Conditional statements inside transformations.
    
- Creating tuples with three values.
    

### **Q13. You are given a list of words. Find the frequency of every word and display the result in alphabetical order.**

**Answer:**

```
val sentences = sc.parallelize(Seq(
  "apple mango apple",
  "banana mango",
  "apple banana orange",
  "orange mango"
))

val wordCounts = sentences
  .flatMap(_.split(" "))
  .map(word => (word, 1))
  .reduceByKey(_ + _)
  .sortByKey()

wordCounts.collect().foreach(println)
```

**Output:**

```
(apple, 3)
(banana, 2)
(mango, 3)
(orange, 2)
```

**What this covers:**

- `flatMap()` — extracts words.
    
- `map()` — creates key-value pairs.
    
- `reduceByKey()` — combines values belonging to the same key.
    
- `sortByKey()` — sorts the words alphabetically.
    

**Note:** `reduceByKey()` is an additional useful pair-RDD operation. It is not explicitly demonstrated in your notes, but it is a standard Spark RDD operation and is particularly useful for word counts.

### **Q14. You have two RDDs containing student IDs and their respective marks in two subjects. Join them, calculate total marks, and display students scoring above 100.**

**Answer:**

```
val maths = sc.parallelize(Seq(
  (101, 75),
  (102, 60),
  (103, 90),
  (104, 45)
))

val science = sc.parallelize(Seq(
  (101, 80),
  (102, 55),
  (103, 85),
  (105, 70)
))

val joined = maths.join(science)

val totals = joined.map(x =>
  (x._1, x._2._1 + x._2._2)
)

val result = totals.filter(x =>
  x._2 > 100
)

result.collect().foreach(println)
```

**Output:**

```
(101, 155)
(102, 115)
(103, 175)
```

**What this covers:**

- `join()`
    
- Nested tuple access.
    
- `map()`
    
- `filter()`
    

Notice the nested tuple:

```
(101, (75, 80))
```

Here:

- `x._1` gives the student ID.
    
- `x._2._1` gives Maths marks.
    
- `x._2._2` gives Science marks.
    

### **Q15. Given an RDD of numbers, select numbers divisible by 3, square them, remove duplicates, and calculate the final count and sum.**

**Answer:**

```
val numbers = sc.parallelize(
  Seq(3, 6, 9, 12, 15, 6, 9, 18, 21, 3)
)

val result = numbers
  .filter(x => x % 3 == 0)
  .map(x => x * x)
  .distinct()

println("Values:")
result.collect().foreach(println)

println("Count: " + result.count())

println("Sum: " + result.reduce(_ + _))
```

**What this covers:**

- `filter()`
    
- `map()`
    
- `distinct()`
    
- `collect()`
    
- `count()`
    
- `reduce()` — combines all elements into a single result.
    

## **Level 5 — Understanding execution and RDD behaviour**

### **Q16. Create an RDD, apply multiple transformations, and demonstrate lazy evaluation. Print a message inside the transformation and observe when it executes.**

**Answer:**

```
val numbers = sc.parallelize(1 to 5)

val result = numbers.map(x => {
  println("Processing: " + x)
  x * 10
})

println("RDD created")

result.collect()
```

**Explanation:**

The `map()` transformation is lazy. Creating `result` does not immediately process the elements.

The execution starts when `collect()` is called.

Conceptually:

```
Create RDD
    |
    v
Apply map()
    |
    v
RDD created
    |
    v
Call collect()
    |
    v
Execute map()
    |
    v
Return results
```

Because Spark runs tasks in parallel, the printed processing messages may appear in a different order.

### **Q17. Demonstrate how RDD immutability works. Create an original RDD, apply a transformation, and display both RDDs.**

**Answer:**

```
val original = sc.parallelize(Seq(10, 20, 30, 40))

val modified = original.map(x => x + 5)

println("Original RDD:")
original.collect().foreach(println)

println("Modified RDD:")
modified.collect().foreach(println)
```

**Output:**

```
Original RDD:
10
20
30
40

Modified RDD:
15
25
35
45
```

**Explanation:**

The original RDD remains unchanged. `map()` creates a new RDD containing transformed elements.

This demonstrates RDD immutability.

### **Q18. Demonstrate the difference between** `foreach()` **and** `collect().foreach()` **by printing an RDD.**

**Answer:**

```
val cities = sc.parallelize(
  Seq("Delhi", "Mumbai", "Kolkata", "Chennai"),
  3
)

println("Using foreach:")
cities.foreach(println)

println("Using collect:")
cities.collect().foreach(println)
```

**Explanation:**

- `foreach()` executes on the worker nodes. The output may appear in a different order and is generally written to executor logs.
    
- `collect().foreach()` first transfers all elements to the driver, then prints them there.
    
- The order of collected elements follows the RDD's partition and element ordering, but should not be assumed to be globally sorted.
    

## **Level 6 — Integrated practical questions**

These combine several operations into larger problems, similar to what you might encounter in a practical examination.

### **Q19. A company stores employee attendance records as** `(employeeID, workingDays)`**. Find employees who worked more than 20 days, calculate their attendance percentage assuming 26 working days, and sort the results by employee ID.**

**Answer:**

```
val attendance = sc.parallelize(Seq(
  (201, 24),
  (202, 18),
  (203, 26),
  (204, 20),
  (205, 22),
  (206, 15)
))

val result = attendance
  .filter(x => x._2 > 20)
  .map(x => (x._1, (x._2.toDouble / 26) * 100))
  .sortByKey()

result.collect().foreach(println)
```

**What this covers:**

- `parallelize()`
    
- `filter()`
    
- `map()`
    
- Type conversion using `toDouble`
    
- `sortByKey()`
    
- `collect()`
    

### **Q20. An online store has two datasets: one containing product IDs and names, and another containing product IDs and quantities sold. Join the datasets, calculate the total quantity sold for each product, and display products with sales above 50 units.**

**Answer:**

```
val productNames = sc.parallelize(Seq(
  (1, "Laptop"),
  (2, "Mobile"),
  (3, "Tablet"),
  (4, "Monitor")
))

val sales = sc.parallelize(Seq(
  (1, 75),
  (2, 40),
  (3, 90),
  (4, 60)
))

val joined = productNames.join(sales)

val result = joined
  .map(x => (x._2._1, x._2._2))
  .filter(x => x._2 > 50)

result.collect().foreach(println)
```

**Output:**

```
(Laptop, 75)
(Tablet, 90)
(Monitor, 60)
```

**What this covers:**

- Pair RDDs.
    
- `join()`
    
- Nested tuple access.
    
- `map()`
    
- `filter()`
    

### **Q21. A university has student records containing department and marks. Group students by department, calculate the average marks in each department, and display the result.**

**Answer:**

```
val students = sc.parallelize(Seq(
  ("CS", 85),
  ("IT", 70),
  ("CS", 90),
  ("ECE", 75),
  ("IT", 80),
  ("CS", 95),
  ("ECE", 85)
))

val grouped = students.groupByKey()

val averages = grouped.map(x => {
  val marks = x._2
  val average = marks.sum.toDouble / marks.size

  (x._1, average)
})

averages.collect().foreach(println)
```

**Possible output:**

```
(CS, 90.0)
(IT, 75.0)
(ECE, 80.0)
```

**What this covers:**

- `groupByKey()`
    
- `map()`
    
- `sum`
    
- `size`
    
- Type conversion to `Double`
    

### **Q22. Create an RDD containing website URLs. Extract the domain names, convert them to lowercase, remove duplicates, and display the unique domains.**

**Answer:**

```
val urls = sc.parallelize(Seq(
  "https://www.google.com/search",
  "https://www.amazon.com/products",
  "http://www.google.com/maps",
  "https://www.github.com/profile",
  "http://www.amazon.com/cart"
))

val domains = urls
  .map(url => url.split("/")(2))
  .map(_.toLowerCase)
  .distinct()

domains.collect().foreach(println)
```

**Possible output:**

```
www.google.com
www.amazon.com
www.github.com
```

**What this covers:**

- `map()`
    
- String splitting.
    
- Array indexing.
    
- `distinct()`
    
- `collect()`
    

### **Q23. Create an RDD containing daily temperature readings. Find the highest temperature, lowest temperature, average temperature, and total number of readings.**

**Answer:**

```
val temperatures = sc.parallelize(
  Seq(32, 35, 29, 40, 38, 31, 36, 28, 42, 34)
)

val highest = temperatures.max()
val lowest = temperatures.min()
val total = temperatures.count()
val average = temperatures.sum().toDouble / total

println("Highest: " + highest)
println("Lowest: " + lowest)
println("Average: " + average)
println("Total readings: " + total)
```

**What this covers:**

- `max()`
    
- `min()`
    
- `count()`
    
- `sum()`
    
- Actions that trigger execution.
    

### **Q24. Create an RDD containing sales transactions. Group transactions by region, calculate total sales per region, and sort the results by region name.**

**Answer:**

```
val sales = sc.parallelize(Seq(
  ("North", 5000),
  ("South", 3000),
  ("North", 7000),
  ("East", 4000),
  ("South", 6000),
  ("East", 2000),
  ("West", 8000)
))

val totals = sales
  .groupByKey()
  .map(x => (x._1, x._2.sum))
  .sortByKey()

totals.collect().foreach(println)
```

**Output:**

```
(East, 6000)
(North, 12000)
(South, 9000)
(West, 8000)
```

**What this covers:**

- `groupByKey()`
    
- `map()`
    
- `sum()`
    
- `sortByKey()`
    
- `collect()`
    

## **Quick revision: RDD operations**

|Operation|Type|What it does|
|---|---|---|
|`parallelize()`|Creation|Creates RDD from a collection|
|`textFile()`|Creation|Reads a text file|
|`.rdd`|Conversion|Converts DataFrame to RDD|
|`map()`|Transformation|One input produces one output|
|`flatMap()`|Transformation|One input can produce multiple outputs|
|`filter()`|Transformation|Filters elements|
|`distinct()`|Transformation|Removes duplicates|
|`union()`|Transformation|Combines RDDs|
|`intersection()`|Transformation|Finds common elements|
|`groupBy()`|Transformation|Groups using a function|
|`groupByKey()`|Transformation|Groups values by key|
|`sortByKey()`|Transformation|Sorts pair RDD by key|
|`join()`|Transformation|Joins pair RDDs by key|
|`coalesce()`|Transformation|Changes partition count|
|`collect()`|Action|Returns all elements to driver|
|`count()`|Action|Counts elements|
|`foreach()`|Action|Executes a function on elements|
|`first()`|Action|Returns the first element|
|`reduce()`|Action|Combines elements into one result|

## **What I would prioritise for your practical exam**

If you have limited preparation time, practise these first:

1. **Q2** — `flatMap`, `map`, `filter`, `count`.
    
2. **Q3** — `union`, `distinct`, `intersection`.
    
3. **Q5** — `groupByKey` and aggregation.
    
4. **Q6** — `join` and pair RDDs.
    
5. **Q8** — `groupBy` versus `groupByKey`.
    
6. **Q10** — DataFrame to RDD conversion.
    
7. **Q11** — partitions and `coalesce`.
    
8. **Q13** — word count.
    
9. **Q14** — joining and nested tuples.
    
10. **Q16–18** — lazy evaluation, immutability, and execution behaviour.
    

**One important extra:** Your notes focus on `groupByKey()`, but make sure you understand `reduceByKey()` too. It is commonly used for aggregations such as word counts and total sales, and is generally more efficient than grouping every value first.

These 24 questions give you a solid practical revision set across the concepts covered in your RDD notes.