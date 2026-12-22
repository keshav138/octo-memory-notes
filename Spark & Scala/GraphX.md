Markdown

````markdown
# Spark GraphX Practical Notes

Official docs: [GraphX Programming Guide](https://spark.apache.org/docs/latest/graphx-programming-guide.html)

---

## Setup & Imports

Run these in `spark-shell` before executing either lab:

```scala
import org.apache.spark._
import org.apache.spark.rdd.RDD
import org.apache.spark.graphx._
````

## Lab 1: Weighted Directed Graph (Routes / Costs)

### Graph Structure

Plaintext

```
       1800
   A ───────→ B
   ↑          │
   │          │ 800
1400        ↓
   └──────── C

Vertices: (VertexId, Label: String)
Edges:    Edge(srcId, dstId, weight: Int)
Default:  "nowwhere" (String)
```

### Step-by-Step Commands

1. **Create vertices & edges RDDs**
    
    Scala
    
    ```scala
    val vertices = Array((1L, "A"), (2L, "B"), (3L, "C"))
    val vRDD = sc.parallelize(vertices)
    vRDD.take(1) // triggers Stage 0; (0 + 1) shows task progress
    
    val edges = Array(Edge(1L, 2L, 1800), Edge(2L, 3L, 800), Edge(3L, 1L, 1400))
    val eRDD = sc.parallelize(edges)
    eRDD.take(2)
    ```
    
2. **Build the graph with a default vertex attribute**
    
    Scala
    
    ```scala
    val nowhere = "nowwhere"
    val graph = Graph(vRDD, eRDD, nowhere) // Graph[String, Int]
    ```
    
3. **Inspect vertices, edges, and count**
    
    Scala
    
    ```scala
    graph.vertices.collect.foreach(println) // (1,A), (2,B), (3,C)
    graph.edges.collect.foreach(println)    // Edge(1,2,1800), Edge(2,3,800), Edge(3,1,1400)
    val numRoutes = graph.numEdges          // Long = 3 (Long handles huge edge counts)
    ```
    
4. **Filter edges & inspect triplets**
    
    Scala
    
    ```scala
    // Pattern-matching filter on Edge(src, dst, prop)
    graph.edges.filter { case Edge(src, dst, prop) => prop > 1000 }.collect.foreach(println)
    // -> Edge(1,2,1800), Edge(3,1,1400)
    
    // Triplets join (srcVertex, dstVertex, edgeAttr)
    graph.triplets.take(3).foreach(println)
    // -> ((1,A),(2,B),1800)  means A --1800--> B
    // -> ((2,B),(3,C),800)
    // -> ((3,C),(1,A),1400)
    ```
    
5. **Degrees**
    
    Scala
    
    ```scala
    val inDeg    = graph.inDegrees    // incoming edges per vertex -> (1,1), (2,1), (3,1)
    val outDeg   = graph.outDegrees   // outgoing edges per vertex -> (1,1), (2,1), (3,1)
    val totalDeg = graph.degrees      // inDeg + outDeg            -> (1,2), (2,2), (3,2)
    ```
    

## Lab 2: Academic Collaboration Graph (Tuple Attributes + PageRank)

### Graph Structure

Plaintext

```
Vertices: (VertexId, (Name: String, Role: String))
Edges:    Edge(srcId, dstId, relationship: String)
Default:  ("john doe", "missing")

2 (istoica, prof) ──colleague──→ 5 (franklin, prof)
                                 │  \
                             advisor  pi
                                 ↓    ↓
                                 3 (rxin, student) ──collab──→ 7 (jgonzal, postdoc)
```

### Step-by-Step Commands

1. **Build the graph**
    
    Scala
    
    ```scala
    val vertices = Array(
      (3L, ("rxin", "student")),
      (7L, ("jgonzal", "postdoc")),
      (5L, ("franklin", "prof")),
      (2L, ("istoica", "prof"))
    )
    val vRDD = sc.parallelize(vertices)
    
    val edges = Array(
      Edge(3L, 7L, "collab"),
      Edge(5L, 3L, "advisor"),
      Edge(2L, 5L, "colleague"),
      Edge(5L, 7L, "pi")
    )
    val eRDD = sc.parallelize(edges)
    
    val defaultUser = ("john doe", "missing")
    val graph = Graph(vRDD, eRDD, defaultUser) // Graph[(String, String), String]
    ```
    
2. **Why `defaultUser` matters**
    
    If an edge references a `VertexId` missing from `vRDD` (for example, `Edge(2L, 4L, "friend")` when vertex `4` isn't in `vRDD`), GraphX assigns `defaultUser` (`("john doe", "missing")`) to vertex `4` so the graph stays consistent.
    
3. **Filtering & counting**
    
    Scala
    
    ```scala
    // Count postdocs via tuple destructuring
    graph.vertices.filter { case (id, (name, pos)) => pos == "postdoc" }.count // 1
    
    // Two equivalent ways to count edges where srcId > dstId (only 5 -> 3)
    graph.edges.filter(e => e.srcId > e.dstId).count                        // 1
    graph.edges.filter { case Edge(src, dst, prop) => src > dst }.count      // 1
    ```
    
4. **PageRank**
    
    Scala
    
    ```scala
    val rank = graph.pageRank(0.0001).vertices
    println(rank.collect().mkString("\n"))
    ```
    
    |**Vertex**|**Person**|**Approx. PageRank**|**Why**|
    |---|---|---|---|
    |`7`|`jgonzal`|`1.6646`|Highest incoming influence (`3 -> 7`, `5 -> 7`)|
    |`5`|`franklin`|`0.9319`|Receives `2 -> 5` and feeds `5 -> 3`, `5 -> 7`|
    |`3`|`rxin`|`0.8998`|Receives `5 -> 3` and feeds `3 -> 7`|
    |`2`|`istoica`|`0.5037`|No incoming edges in this graph|
    
    - **Tolerance (`0.0001`):** Smaller value -> higher precision, more iterations; larger value -> faster, less precise.
        
    - **Output helpers:** `collect()` pulls results to the driver; `mkString("\n")` joins lines for `println`.
        

## Exam / Viva Cheat Sheet

- **Graph formula:** `Graph(verticesRDD, edgesRDD, defaultVertexAttr)`
    
- **Triplet vs. Edge:** `edges` only has `(srcId, dstId, attr)`; `triplets` includes both endpoint vertex tuples
    
- **Degree identity:** `degrees == inDegrees + outDegrees`
    
- **Pattern match vs. field access:** `e.srcId > e.dstId` and `{ case Edge(src, dst, prop) => src > dst }` do the same check