Got it—let's split **Unit VI** into separate, self-contained PySpark CSV snippets so you can study each algorithm and evaluation piece on its own.

  

### Shared Setup (Load CSV + Features)

Python

```python
from pyspark.ml.feature import VectorAssembler
from pyspark.sql import SparkSession

spark = SparkSession.builder.appName("Unit6-CSV").getOrCreate()
df = spark.read.option("header", True).option("inferSchema", True).csv("data.csv")

feature_cols = [c for c in df.columns if c != "label"]
assembler = VectorAssembler(inputCols=feature_cols, outputCol="features")
data = assembler.transform(df)
train, test = data.randomSplit([0.8, 0.2], seed=42)
```

### 1. Linear Regression

Python

```python
from pyspark.ml.regression import LinearRegression

lr = LinearRegression(featuresCol="features", labelCol="medv")
model = lr.fit(train)
preds = model.transform(test)
preds.select("medv", "prediction").show(5)
```

### 2. Logistic Regression

Python

```python
from pyspark.ml.classification import LogisticRegression

logreg = LogisticRegression(featuresCol="features", labelCol="label")
model = logreg.fit(train)
preds = model.transform(test)
preds.select("label", "probability", "prediction").show(5)
```

### 3. Decision Tree

Python

```python
from pyspark.ml.classification import DecisionTreeClassifier

# Swap to pyspark.ml.regression.DecisionTreeRegressor for numeric targets
dt = DecisionTreeClassifier(featuresCol="features", labelCol="label")
model = dt.fit(train)
preds = model.transform(test)
preds.select("label", "prediction").show(5)
```

### 4. K-Means (Unsupervised)

Python

```python
from pyspark.ml.clustering import KMeans

kmeans = KMeans(featuresCol="features", k=3, seed=42)
model = kmeans.fit(data)
preds = model.transform(data)
preds.groupBy("prediction").count().show()
```

### 5. SVM (`LinearSVC`)

Python

```python
from pyspark.ml.classification import LinearSVC

svm = LinearSVC(featuresCol="features", labelCol="label", maxIter=20)
model = svm.fit(train)
preds = model.transform(test)
preds.select("label", "rawPrediction", "prediction").show(5)
```

### 6. Naive Bayes

Python

```python
from pyspark.ml.classification import NaiveBayes

# Requires non-negative feature values
nb = NaiveBayes(featuresCol="features", labelCol="label")
model = nb.fit(train)
preds = model.transform(test)
preds.select("label", "prediction").show(5)
```

### 7. Evaluation & Metrics

**Regression (`R2`, `RMSE`, `MAE`)**

  

Python

```python
from pyspark.ml.evaluation import RegressionEvaluator

ev = RegressionEvaluator(labelCol="medv", predictionCol="prediction")
print("R2  :", ev.setMetricName("r2").evaluate(preds))
print("RMSE:", ev.setMetricName("rmse").evaluate(preds))
print("MAE :", ev.setMetricName("mae").evaluate(preds))
```

**Confusion Matrix (Classification)**

  

Python

```python
preds.crosstab("label", "prediction").show()
```

**Correlation Heatmap**

Python

```python
import matplotlib.pyplot as plt
from pyspark.ml.feature import VectorAssembler
from pyspark.ml.stat import Correlation

num_cols = [c for c in df.columns if c != "label"]
vec_df = VectorAssembler(inputCols=num_cols, outputCol="num_vec").transform(df)
corr = Correlation.corr(vec_df, "num_vec", "pearson").head()[0].toArray()

plt.imshow(corr, cmap="coolwarm", vmin=-1, vmax=1)
plt.xticks(range(len(num_cols)), num_cols, rotation=45, ha="right")
plt.yticks(range(len(num_cols)), num_cols)
plt.colorbar()
plt.tight_layout()
plt.savefig("heatmap.png")
```