# 📊 Statistics & Exploratory Data Analysis (EDA)

> Learn Statistics using Python, NumPy, Pandas, Matplotlib and Seaborn.

## 📚 Table of Contents

1. [Import Libraries](#-1-import-libraries)
2. [Load Tips Dataset](#-2-load-tips-dataset)
3. [Mean, Median and Mode](#-3-mean-median-and-mode)
4. [Boxplot](#-4-boxplot)
5. [Histogram](#-5-histogram)
6. [KDE Plot](#-6-kde-plot)
7. [Load Iris Dataset](#-7-load-iris-dataset)
8. [Iris Dataset Visualization](#-8-iris-dataset-visualization)
9. [Countplot](#-9-countplot)
10. [Percentile](#-10-percentile)
11. [Quick Revision](#-11-quick-revision)
12. [Practice Questions](#-12-practice-questions)

---

# 📦 1. Import Libraries

```python
# Import NumPy for numerical calculations
import numpy as np

# Import Pandas for data manipulation
import pandas as pd

# Import Seaborn for statistical visualization
import seaborn as sns

# Import Matplotlib for plotting graphs
import matplotlib.pyplot as plt

# Import Statistics for statistical calculations
import statistics
```

### 💡 Library Purpose

| Library | Purpose |
|---|---|
| NumPy | Numerical calculations |
| Pandas | Data manipulation |
| Seaborn | Statistical visualization |
| Matplotlib | Data visualization |
| Statistics | Mean, Median, Mode |

---

# 📥 2. Load Tips Dataset

```python
# Load the built-in Tips dataset from Seaborn
df = sns.load_dataset('tips')

# Display first 5 rows
df.head()
```

### 🧠 What is the Tips Dataset?

The Tips dataset contains restaurant billing information.

| Column | Description |
|---|---|
| total_bill | Total restaurant bill |
| tip | Tip amount |
| sex | Gender |
| smoker | Smoker or non-smoker |
| day | Day of the week |
| time | Lunch or Dinner |
| size | Number of people |

---

# 📐 3. Mean, Median and Mode

These are the three important measures of Central Tendency.

## 3.1 Mean (Average)

**Definition:** Mean is the average of all values in a dataset.

### Formula

Mean = Sum of all observations / Number of observations

```python
# Calculate mean of total_bill
np.mean(df['total_bill'])
```

💡 Remember: Mean = Average.

## 3.2 Median (Middle Value)

**Definition:** Median is the middle value after arranging the data in ascending order.

```python
# Calculate median of total_bill
np.median(df['total_bill'])
```

💡 Remember: Median = Middle value.

## 3.3 Mode (Most Frequent Value)

**Definition:** Mode is the value that occurs most frequently in a dataset.

```python
# Calculate mode of total_bill
statistics.mode(df['total_bill'])
```

💡 Remember: Mode = Most repeated value.

### 🧠 Quick Comparison

| Measure | Meaning | Python Code |
|---|---|---|
| Mean | Average | `np.mean()` |
| Median | Middle | `np.median()` |
| Mode | Most repeated | `statistics.mode()` |

### 🎯 Memory Trick

- 📊 Mean → Average
- 🎯 Median → Middle
- 🔁 Mode → Repeated

---

# 📦 4. Boxplot

**Definition:** Boxplot is a statistical graph used to visualize data distribution, quartiles, median and potential outliers.

```python
# Create a boxplot for total_bill
sns.boxplot(x=df['total_bill'])

# Display graph
plt.show()
```

### 🧠 Boxplot Components

| Component | Meaning |
|---|---|
| Q1 | 25th Percentile |
| Q2 | 50th Percentile (Median) |
| Q3 | 75th Percentile |
| IQR | Q3 - Q1 |
| Whiskers | Extend to the non-outlier range |
| Outliers | Values beyond the whisker boundaries |

### 📌 IQR Formula

IQR = Q3 - Q1

Lower Fence = Q1 - 1.5 × IQR

Upper Fence = Q3 + 1.5 × IQR

💡 Remember: Boxplot helps identify potential outliers.

---

# 📊 5. Histogram

**Definition:** Histogram is a graph used to visualize the frequency distribution of numerical data.

```python
# Create histogram for total_bill
sns.histplot(df['total_bill'])

# Display graph
plt.show()
```

### 🧠 Why use Histogram?

- Understand data distribution.
- Identify frequency patterns.
- Observe data concentration.
- Identify possible skewness.

💡 Remember: Histogram = Frequency Distribution.

---

# 📈 6. KDE Plot

**Definition:** KDE stands for Kernel Density Estimation.

It estimates the probability density distribution of continuous numerical data.

```python
# Create histogram with KDE curve
sns.histplot(df['total_bill'], kde=True)

# Display graph
plt.show()
```

### 🧠 Difference Between Histogram and KDE

| Histogram | KDE |
|---|---|
| Uses bars | Uses smooth curve |
| Shows frequency | Estimates density |
| Divides data into bins | Uses kernel smoothing |

💡 Remember:

- Histogram → Bars
- KDE → Smooth curve

---

# 🌸 7. Load Iris Dataset

```python
# Load Iris dataset from Seaborn
df1 = sns.load_dataset('iris')

# Display first 5 rows
df1.head()
```

### 🧠 What is Iris Dataset?

Iris is a flower dataset containing measurements of three Iris species.

| Column | Description |
|---|---|
| sepal_length | Sepal length |
| sepal_width | Sepal width |
| petal_length | Petal length |
| petal_width | Petal width |
| species | Flower species |

### 🌼 Three Species

1. Setosa
2. Versicolor
3. Virginica

---

# 📊 8. Iris Dataset Visualization

## 8.1 Sepal Length Histogram

```python
# Visualize sepal_length distribution
sns.histplot(df1['sepal_length'])

plt.show()
```

**Purpose:** Understand the frequency distribution of sepal length.

## 8.2 Sepal Length with KDE

```python
# Histogram with density curve
sns.histplot(df1['sepal_length'], kde=True)

plt.show()
```

**Purpose:** Understand the distribution and estimated density of sepal length.

## 8.3 Sepal Width with KDE

```python
# Histogram with KDE for sepal_width
sns.histplot(df1['sepal_width'], kde=True)

plt.show()
```

**Purpose:** Visualize the distribution of sepal width.

---

# 🔢 9. Countplot

**Definition:** Countplot is used to display the number of observations in each category.

```python
# Count the observations for each species
sns.countplot(x=df1['species'])

# Display graph
plt.show()
```

### 🧠 Expected Categories

| Species | Description |
|---|---|
| Setosa | Flower category |
| Versicolor | Flower category |
| Virginica | Flower category |

The Iris dataset contains 50 observations for each species.

💡 Remember: Countplot = Category Frequency.

---

# 📐 10. Percentile

**Definition:** Percentile indicates the position below which a given percentage of observations falls.

## 10.1 Calculate 25th and 75th Percentiles

```python
# Calculate 25th and 75th percentiles
np.percentile(df1['sepal_length'], [25, 75])
```

### Meaning

- 25th Percentile = Q1
- 75th Percentile = Q3

## 10.2 Calculate 25th and 99th Percentiles

```python
# Calculate 25th and 99th percentiles
np.percentile(df1['sepal_length'], [25, 99])
```

### Meaning

- 25th Percentile → 25% of observations are at or below this value.
- 99th Percentile → 99% of observations are at or below this value.

### 🧠 Percentile vs Quartile

| Percentile | Quartile |
|---|---|
| 25th | Q1 |
| 50th | Q2 (Median) |
| 75th | Q3 |
| 100th | Maximum boundary |

### Important Formula

IQR = Q3 - Q1

---

# 🔄 11. Quick Revision

| Concept | Definition | Python Function |
|---|---|---|
| Mean | Average value | `np.mean()` |
| Median | Middle value | `np.median()` |
| Mode | Most frequent value | `statistics.mode()` |
| Boxplot | Distribution and outliers | `sns.boxplot()` |
| Histogram | Frequency distribution | `sns.histplot()` |
| KDE | Estimated density curve | `kde=True` |
| Countplot | Category frequency | `sns.countplot()` |
| Percentile | Relative position | `np.percentile()` |
| IQR | Middle 50% spread | `Q3 - Q1` |

## ⚡ One-Line Memory Tricks

- 📊 Mean = Average of all values.
- 🎯 Median = Middle value.
- 🔁 Mode = Most repeated value.
- 📦 Boxplot = Quartiles + Outliers.
- 📊 Histogram = Frequency distribution.
- 📈 KDE = Smooth density curve.
- 🔢 Countplot = Count categorical values.
- 📐 Percentile = Position in data.
- 📏 IQR = Q3 - Q1.

---

# 📝 12. Practice Questions

### Basic Level

1. What is Mean?
2. What is Median?
3. What is Mode?
4. What is the difference between Mean and Median?
5. What is a Histogram?
6. What is KDE?
7. What is a Boxplot?
8. What is IQR?
9. What is a Percentile?
10. What is Countplot?

### Coding Practice

```python
# 1. Calculate mean of tip
np.mean(df['tip'])

# 2. Calculate median of tip
np.median(df['tip'])

# 3. Calculate mode of tip
statistics.mode(df['tip'])

# 4. Create boxplot for tip
sns.boxplot(x=df['tip'])
plt.show()

# 5. Create histogram for tip
sns.histplot(df['tip'], kde=True)
plt.show()

# 6. Calculate Q1 and Q3
np.percentile(df['tip'], [25, 75])

# 7. Calculate 90th percentile
np.percentile(df['tip'], 90)

# 8. Count Iris species
sns.countplot(x=df1['species'])
plt.show()
```

---

# 🎓 Final Learning Summary

**Statistics + Python + Visualization = Data Understanding**

```text
                 STATISTICS
                     |
          +----------+----------+
          |          |          |
        Mean       Median      Mode
          |          |          |
          +----------+----------+
                     |
                VISUALIZATION
                     |
          +----------+----------+
          |          |          |
       Boxplot   Histogram    KDE
          |          |          |
          +----------+----------+
                     |
                IRIS DATASET
                     |
          +----------+----------+
          |          |          |
       Histogram  Countplot  Percentile
```

⭐ **Learning Goal:** Understand statistical concepts, calculate them using Python and visualize data using Seaborn and Matplotlib.

**Practice every concept in Google Colab before moving to the next topic.**