import org.apache.spark._
import org.apache.spark.graphx._
import org.apache.spark.rdd.RDD

val vertices=Array((1L, ("A")),(2L, ("B")),(3L, ("C")))
val vRDD = sc.parallelize(vertices)

vRDD.take(1)

val edges=Array(Edge(1L,2L,1800),Edge(2L,3L,800),Edge(3L,1L,1400))
val eRDD = sc.parallelize(edges)

eRDD.take(2)

val nowwhere = "nowwhere"
val graph = Graph(vRDD, eRDD, nowwhere)


graph.vertices.collect.foreach(println)
graph.edges.collect.foreach(println)


graph.edges.filter{case Edge(src, dst, prop) => prop > 1000}.collect.foreach(println)
graph.triplets.take(3).foreach(println)


val f = graph.inDegrees
f.collect()

val fv = graph.outDegrees
fv.collect()

val totalDegrees = graph.degrees
totalDegrees.collect()



--------------------



import org.apache.spark._
import org.apache.spark.graphx._
import org.apache.spark.rdd.RDD


val vertices=Array((3L, ("rxin","student")),(7L, ("jgonzal","postdoc")),(5L, ("franklin","prof")), (2L, ("istoica", "prof")))
val vRDD = sc.parallelize(vertices)
val edges=Array(Edge(3L, 7L, "collab"),    Edge(5L, 3L, "advisor"), Edge(2L, 5L, "colleague"), Edge(5L, 7L, "pi"))
val eRDD = sc.parallelize(edges)

val defaultUser = ("john doe", "missing")
val graph = Graph(vRDD, eRDD, defaultUser)
