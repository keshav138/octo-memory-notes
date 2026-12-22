
from pyspark.sql import SparkSession
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.clustering import KMeans

# 1. Create Spark session
spark = SparkSession.builder.appName("CustomerClustering").getOrCreate()

# 2. Load dataset
df = spark.read.csv(
    r"C:\Users\ASUS\Downloads\dataset\customer_clustering.csv",
    header=True,
    inferSchema=True
)

df.show()

# 3. Convert feature columns into a single vector column
assembler = VectorAssembler(
    inputCols=["Age", "AnnualIncome", "SpendingScore"],
    outputCol="Features"
)

data = assembler.transform(df)

data.select("CustomerID", "Features").show(truncate=False)

# 4. Create K-Means model
kmeans = KMeans(
    k=2,
    seed=42,
    featuresCol="Features",
    predictionCol="prediction"
)

# 5. Train the model
model = kmeans.fit(data)

# 6. Predict cluster for each customer
predictions = model.transform(data)

predictions.select(
    "CustomerID",
    "Age",
    "AnnualIncome",
    "SpendingScore",
    "prediction"
).show()

# 7. Display cluster centers
centers = model.clusterCenters()

for i, center in enumerate(centers):
    print("Cluster", i, "Center", center)

spark.stop()
