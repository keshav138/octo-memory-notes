from pyspark.ml.evaluation import RegressionEvaluator
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.regression import LinearRegression
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("test1").getOrCreate()

df = spark.read.csv("C:/Users/ASUS/Desktop/Cluster Computing/u6/data/boston_housing.csv", header=True, inferSchema=True)

feature_cols = [c for c in df.columns if c != "medv"]
assembler = VectorAssembler(inputCols=feature_cols, outputCol="features")
data = assembler.transform(df)

train, test = data.randomSplit([0.8, 0.2], seed=42)

lr = LinearRegression(featuresCol="features", labelCol="medv")
model = lr.fit(train)

pred = model.transform(test)

evaluator = RegressionEvaluator(labelCol="medv", predictionCol="prediction")
print("RMSE:", evaluator.setMetricName("rmse").evaluate(pred))

---



