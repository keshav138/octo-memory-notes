1. Decision Tree
```python
from pyspark.ml.classification import DecisionTreeClassifier
from pyspark.sql import SparkSession
from pyspark.ml.evaluation import MulticlassClassificationEvaluator
from pyspark.ml.feature import VectorAssembler, StringIndexer

spark = SparkSession.builder.appName("new").getOrCreate()
df = spark.read.csv("C:/Users/ASUS/Desktop/Cluster Computing/u6/data/iris.csv", header=True, inferSchema=True)

df.show()

feature_cols = [c for c in df.columns if c != "species"]

assembler = VectorAssembler(inputCols=feature_cols, outputCol="features")
df_1 = assembler.transform(df)

train, test = df_1.randomSplit([0.8,0.2], seed=42)

stringIndexer = StringIndexer(inputCol = "species", outputCol="labelIndex", handleInvalid="skip").fit(train)
train_df = stringIndexer.transform(train)
test_df = stringIndexer.transform(test)

dt = DecisionTreeClassifier(featuresCol = "features", labelCol = "labelIndex")
model = dt.fit(train_df)
pred = model.transform(test_df)

eval = MulticlassClassificationEvaluator(labelCol="labelIndex", predictionCol="prediction")
print("Accuracy: ", eval.setMetricName("accuracy").evaluate(pred))
print(model.toDebugString)

```

---

```python
import matplotlib.pyplot as plt
import pandas as pd
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.stat import Correlation
import seaborn as sns

data = [(1, 20, 5), (2, 40, 4), (3, 60, 3), (4, 80, 2), (5, 100, 1)]
columns = ["Study_Hours", "Marks", "Gaming_Hours"]

df = spark.createDataFrame(data, columns)
df.show()

print("Study vs Marks:", df.corr("Study_Hours", "Marks"))
print("Gaming vs Marks:", df.corr("Gaming_Hours", "Marks"))

assembler = VectorAssembler(inputCols=columns, outputCol="features")
vector_df = assembler.transform(df)

matrix = Correlation.corr(vector_df, "features", "pearson").head()[0]
corr_df = pd.DataFrame(matrix.toArray(), index=columns, columns=columns)

print(corr_df)

plt.figure(figsize=(8, 6))
sns.heatmap(corr_df, annot=True, cmap="RdYlGn", vmin=-1, vmax=1, fmt=".2f")
plt.title("Correlation Heatmap")
plt.tight_layout()
plt.savefig("corr_heatmap.png", dpi=300)
plt.show()

```