# 📊 Outlier Detection Using Z-Score & IQR

**Machine Learning | Statistics | Python | NumPy | Matplotlib | Seaborn**

> Complete beginner-friendly notes with mathematical formulas, Python implementation, visualizations, practical examples and interview questions.

---

## 📚 Table of Contents

1. [Introduction to Outliers](#-1-introduction-to-outliers)
2. [Import Libraries](#-2-import-libraries)
3. [Create Dataset](#-3-create-dataset)
4. [Visualize Dataset](#-4-visualize-dataset)
5. [Z-Score Method](#-5-z-score-method)
6. [IQR Method](#-6-iqr-method)
7. [Boxplot Visualization](#-7-boxplot-visualization)
8. [Z-Score vs IQR](#-8-z-score-vs-iqr)
9. [Important Mathematical Formulas](#-9-important-mathematical-formulas)
10. [Quick Revision](#-10-quick-revision)
11. [Interview Questions and Answers](#-11-interview-questions-and-answers)
12. [Practice Questions](#-12-practice-questions)
13. [Learning Checklist](#-13-learning-checklist)

---

# 🎯 1. Introduction to Outliers

### What are Outliers?

An **Outlier** is a data point that is significantly different from the majority of observations in a dataset.

### Example

```python
dataset = [10, 11, 12, 13, 14, 15, 102, 107, 108]
```

| Data Type | Values |
|---|---|
| Normal Values | 10, 11, 12, 13, 14, 15 |
| Potential Outliers | 102, 107, 108 |

### 🧠 Why Detect Outliers?

- Identify unusual observations.
- Improve data quality.
- Understand data distribution.
- Reduce the unwanted influence of extreme values.
- Improve certain Machine Learning models.

### 📌 Outlier Detection Methods

```text
                  OUTLIER DETECTION
                          |
                 +--------+--------+
                 |                 |
              Z-SCORE              IQR
                 |                 |
           Mean + SD            Q1 + Q3
                 |                 |
          Z-Score Formula      IQR Formula
                 |                 |
           Threshold ±3       1.5 × IQR
                 |                 |
          Detect Outliers     Detect Outliers
```

---

# 📦 2. Import Libraries

```python
# Import NumPy for numerical calculations
import numpy as np

# Import Matplotlib for data visualization
import matplotlib.pyplot as plt

# Import Seaborn for statistical visualization
import seaborn as sns
```

### Library Purpose

| Library | Purpose |
|---|---|
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

---

# 📥 3. Create Dataset

```python
# Define our dataset containing normal values and extreme values

dataset = [
    11, 10, 12, 14, 12, 15, 14, 13, 15, 102,
    12, 14, 17, 19, 107, 10, 13, 12, 14, 12,
    108, 12, 11, 14, 13, 15, 10, 15, 12, 10,
    14, 13, 15, 10
]
```

### Understanding Dataset

- Normal observations: Mostly between 10 and 19.
- Potential outliers: 102, 107 and 108.
- Total observations: 34.

---

# 📊 4. Visualize Dataset

### Histogram

**Definition:** A Histogram represents the frequency distribution of numerical data using bars.

```python
# Create histogram to visualize data distribution

plt.figure(figsize=(8, 4))

plt.hist(dataset, bins=10)

plt.title("Dataset Distribution")
plt.xlabel("Values")
plt.ylabel("Frequency")

plt.show()
```

### Why use Histogram?

- Understand data distribution.
- Identify frequency patterns.
- Observe extreme values.
- Understand how observations are distributed.

💡 **Remember:** Histogram = Frequency Distribution.

---

# 📐 5. Z-Score Method

## 5.1 What is Z-Score?

**Definition:** Z-Score measures how many standard deviations a particular data point is away from the mean.

### Z-Score Formula

$$
Z = \frac{X-\mu}{\sigma}
$$

### Formula Explanation

| Symbol | Meaning |
|---|---|
| X | Individual data point |
| μ | Mean |
| σ | Standard Deviation |
| Z | Z-Score |

### Understanding Z-Score

| Z-Score | Meaning |
|---|---|
| 0 | Equal to Mean |
| +1 | One SD above Mean |
| -1 | One SD below Mean |
| +2 | Two SD above Mean |
| -2 | Two SD below Mean |
| +3 | Three SD above Mean |
| -3 | Three SD below Mean |

### Outlier Threshold

$$
|Z| > 3
$$

Values beyond this threshold are commonly flagged as potential outliers.

## 5.2 Calculate Mean

```python
# Calculate mean of dataset

mean = np.mean(dataset)

print("Mean:", mean)
```

### Mean Formula

$$
\mu = \frac{\sum_{i=1}^{n}X_i}{n}
$$

## 5.3 Calculate Standard Deviation

```python
# Calculate population standard deviation

std = np.std(dataset)

print("Standard Deviation:", std)
```

### Standard Deviation Formula

$$
\sigma = \sqrt{\frac{\sum_{i=1}^{n}(X_i-\mu)^2}{n}}
$$

## 5.4 Detect Outliers Using Z-Score

```python
# ==========================================
# Z-SCORE METHOD - OUTLIER DETECTION
# ==========================================

# Step 1: Set threshold
threshold = 3

# Step 2: Calculate Mean
mean = np.mean(dataset)

# Step 3: Calculate Standard Deviation
std = np.std(dataset)

print("Mean:", mean)
print("Standard Deviation:", std)


# Step 4: Define outlier detection function
def detect_outliers(data):

    # Create an empty list to store outliers
    outliers = []

    # Calculate mean
    mean = np.mean(data)

    # Calculate standard deviation
    std = np.std(data)

    # Step 5: Check every value in dataset
    for i in data:

        # Calculate Z-Score
        z_score = (i - mean) / std

        # Step 6: Check whether Z-Score exceeds threshold
        if np.abs(z_score) > threshold:

            # Store detected outlier
            outliers.append(i)

    # Return detected outliers
    return outliers


# Step 7: Call function
z_outliers = detect_outliers(dataset)

print("Z-Score Outliers:", z_outliers)
```

### Expected Output

```text
Mean: 21.176470588235293
Standard Deviation: 26.3723...

Z-Score Outliers: [102, 107, 108]
```

### Code Explanation

| Code | Purpose |
|---|---|
| `np.mean(data)` | Calculate Mean |
| `np.std(data)` | Calculate Standard Deviation |
| `(i - mean) / std` | Calculate Z-Score |
| `np.abs()` | Calculate absolute value |
| `threshold = 3` | Set detection boundary |
| `outliers.append(i)` | Store outlier values |

💡 **Remember:** Z-Score = Distance from Mean measured in Standard Deviations.

---

# 📏 6. IQR Method (Interquartile Range)

## 6.1 What is IQR?

**Definition:** IQR measures the spread of the middle 50% of observations in a dataset.

### Five Steps of IQR

| Step | Calculation | Meaning |
|---|---|---|
| 1 | Sort the data | Arrange ascending |
| 2 | Calculate Q1 and Q3 | Find quartiles |
| 3 | IQR = Q3 − Q1 | Calculate spread |
| 4 | Lower Fence = Q1 − 1.5 × IQR | Minimum boundary |
| 5 | Upper Fence = Q3 + 1.5 × IQR | Maximum boundary |

## 6.2 Understanding Quartiles

| Quartile | Percentile | Meaning |
|---|---|---|
| Q1 | 25% | First Quartile |
| Q2 | 50% | Median |
| Q3 | 75% | Third Quartile |

### Quartile Diagram

```text
0%          25%           50%          75%          100%
|------------|-------------|------------|-------------|
             Q1            Q2           Q3

             |<---------->|
               Middle 50%

                  IQR
```

## 6.3 IQR Formulas

### Interquartile Range

$$
IQR = Q_3-Q_1
$$

### Lower Fence

$$
LF = Q_1-(1.5 \times IQR)
$$

### Upper Fence

$$
UF = Q_3+(1.5 \times IQR)
$$

### Outlier Condition

$$
X < LF \quad \text{or} \quad X > UF
$$

## 6.4 Step 1: Sort the Data

```python
# Arrange dataset in ascending order

dataset = sorted(dataset)

print("Sorted Dataset:", dataset)
```

## 6.5 Step 2: Calculate Q1 and Q3

```python
# Calculate Q1 (25th percentile)
# Calculate Q3 (75th percentile)

q1, q3 = np.percentile(dataset, [25, 75])

print("Q1:", q1)
print("Q3:", q3)
```

## 6.6 Step 3: Calculate IQR

```python
# IQR = Q3 - Q1

iqr = q3 - q1

print("IQR:", iqr)
```

## 6.7 Step 4: Calculate Lower Fence and Upper Fence

```python
# Lower Fence = Q1 - (1.5 * IQR)

lower_fence = q1 - (1.5 * iqr)

# Upper Fence = Q3 + (1.5 * IQR)

higher_fence = q3 + (1.5 * iqr)

print("Lower Fence:", lower_fence)
print("Upper Fence:", higher_fence)
```

## 6.8 Step 5: Identify Outliers

```python
# Create an empty list to store IQR outliers

iqr_outliers = []

# Check every value in dataset

for value in dataset:

    # Check whether value is outside the fences

    if value < lower_fence or value > higher_fence:

        # Store detected outlier
        iqr_outliers.append(value)

print("IQR Outliers:", iqr_outliers)
```

### Expected Output

```text
Q1: 12.0
Q3: 15.0
IQR: 3.0

Lower Fence: 7.5
Upper Fence: 19.5

IQR Outliers: [102, 107, 108]
```

### Understanding Results

| Concept | Result |
|---|---:|
| Q1 | 12 |
| Q3 | 15 |
| IQR | 3 |
| Lower Fence | 7.5 |
| Upper Fence | 19.5 |
| Outliers | 102, 107, 108 |

💡 **Remember:** Below Lower Fence or Above Upper Fence = Potential Outlier.

---

# 📦 7. Boxplot Visualization

## 7.1 What is Boxplot?

**Definition:** A Boxplot is a statistical graph used to visualize the median, quartiles, spread and potential outliers.

### Python Implementation

```python
# Create boxplot to visualize outliers

plt.figure(figsize=(10, 4))

sns.boxplot(x=dataset)

plt.title("IQR - Outlier Detection")
plt.xlabel("Dataset Values")

plt.show()
```

### Boxplot Components

| Component | Meaning |
|---|---|
| Q1 | 25th Percentile |
| Q2 | Median |
| Q3 | 75th Percentile |
| IQR | Q3 − Q1 |
| Whiskers | Extend to non-outlier range |
| Outliers | Values beyond whisker boundaries |

### Why use Boxplot?

- Identify potential outliers.
- Understand data spread.
- Observe median and quartiles.
- Compare distributions.

💡 **Remember:** Boxplot = Quartiles + Median + Potential Outliers.

---

# ⚖️ 8. Z-Score vs IQR

| Z-Score | IQR |
|---|---|
| Uses Mean | Uses Q1 and Q3 |
| Uses Standard Deviation | Uses Interquartile Range |
| Common threshold is ±3 | Uses 1.5 × IQR |
| Can be influenced by extreme values | More resistant to extreme values |
| Often useful for approximately normal data | Useful for skewed data too |

### When to Use Z-Score?

- When data is approximately normally distributed.
- When Mean and Standard Deviation are meaningful.
- When measuring distance from Mean is useful.

### When to Use IQR?

- When data is skewed.
- When extreme values may influence Mean and Standard Deviation.
- When a more robust outlier detection method is preferred.

**Important:** Neither method is universally best. Choose based on data distribution and the problem.

---

# 🧮 9. Important Mathematical Formulas

## 9.1 Z-Score Formulas

**Z-Score:**

$$
Z = \frac{X-\mu}{\sigma}
$$

**Mean:**

$$
\mu = \frac{\sum_{i=1}^{n}X_i}{n}
$$

**Population Standard Deviation:**

$$
\sigma = \sqrt{\frac{\sum_{i=1}^{n}(X_i-\mu)^2}{n}}
$$

**Z-Score Outlier Condition:**

$$
|Z| > 3
$$

## 9.2 IQR Formulas

**First Quartile:**

$$
Q_1 = P_{25}
$$

**Third Quartile:**

$$
Q_3 = P_{75}
$$

**Interquartile Range:**

$$
IQR = Q_3-Q_1
$$

**Lower Fence:**

$$
LF = Q_1-(1.5 \times IQR)
$$

**Upper Fence:**

$$
UF = Q_3+(1.5 \times IQR)
$$

**IQR Outlier Condition:**

$$
X < LF \quad \text{or} \quad X > UF
$$

## 9.3 Formula Quick Revision

| Concept | Formula |
|---|---|
| Z-Score | $Z=\frac{X-\mu}{\sigma}$ |
| Mean | $\mu=\frac{\sum X_i}{n}$ |
| Standard Deviation | $\sigma=\sqrt{\frac{\sum(X_i-\mu)^2}{n}}$ |
| IQR | $Q_3-Q_1$ |
| Lower Fence | $Q_1-1.5(IQR)$ |
| Upper Fence | $Q_3+1.5(IQR)$ |
| Z-Score Outlier | $|Z|>3$ |
| IQR Outlier | $X<LF$ or $X>UF$ |

---

# 🔄 10. Quick Revision

| Concept | Meaning | Python |
|---|---|---|
| Outlier | Unusual observation | — |
| Mean | Average | `np.mean()` |
| Standard Deviation | Data spread | `np.std()` |
| Z-Score | Distance from Mean in SD units | `(x-mean)/std` |
| Q1 | 25th Percentile | `np.percentile(data,25)` |
| Q3 | 75th Percentile | `np.percentile(data,75)` |
| IQR | Q3 − Q1 | `q3-q1` |
| Lower Fence | Q1 − 1.5 × IQR | `q1-1.5*iqr` |
| Upper Fence | Q3 + 1.5 × IQR | `q3+1.5*iqr` |
| Boxplot | Visualize quartiles and outliers | `sns.boxplot()` |
| Histogram | Frequency distribution | `plt.hist()` |

### ⚡ One-Line Memory Tricks

- 📊 Z-Score = Distance from Mean.
- 📏 Standard Deviation = Data Spread.
- 🎯 Q1 = 25th Percentile.
- 🎯 Q3 = 75th Percentile.
- 📐 IQR = Q3 − Q1.
- ⬇️ Lower Fence = Q1 − 1.5 × IQR.
- ⬆️ Upper Fence = Q3 + 1.5 × IQR.
- 📦 Boxplot = Quartiles + Potential Outliers.

---

# 🎤 11. Interview Questions and Answers

## Part A: Basic Interview Questions

### Q1. What is an Outlier?

**Answer:** An outlier is an observation that differs significantly from most other observations in a dataset.

### Q2. Why do we detect outliers?

**Answer:** We detect outliers to identify unusual values, improve data quality and reduce unwanted effects on statistical analysis and Machine Learning models.

### Q3. What are the two outlier detection methods covered here?

**Answer:**

1. Z-Score Method.
2. IQR Method.

### Q4. What is Z-Score?

**Answer:** Z-Score measures how many standard deviations a data point is away from the mean.

### Q5. What is the standard Z-Score threshold?

**Answer:** An absolute Z-Score greater than 3 is commonly used to flag potential outliers.

### Q6. What is Standard Deviation?

**Answer:** Standard Deviation measures how spread out observations are from their mean.

### Q7. What is IQR?

**Answer:** IQR stands for Interquartile Range. It measures the spread of the middle 50% of data.

### Q8. What are Q1 and Q3?

**Answer:**

- Q1 = 25th Percentile.
- Q3 = 75th Percentile.

### Q9. What is a Lower Fence?

**Answer:** Lower Fence is the lower boundary used by the IQR method to flag potential outliers.

### Q10. What is an Upper Fence?

**Answer:** Upper Fence is the upper boundary used by the IQR method to flag potential outliers.

## Part B: Comparison Questions

### Q11. What is the difference between Z-Score and IQR?

**Answer:** Z-Score uses Mean and Standard Deviation, whereas IQR uses Q1 and Q3.

### Q12. Which method is more resistant to extreme values?

**Answer:** IQR is generally more resistant because quartiles are less affected by extreme observations.

### Q13. When should you use Z-Score?

**Answer:** Z-Score is commonly used when data is approximately normally distributed.

### Q14. When should you use IQR?

**Answer:** IQR is useful when data is skewed or when a robust method of detecting extreme observations is preferred.

### Q15. Does every outlier need to be removed?

**Answer:** No. Some outliers represent genuine and important observations. They should be investigated before deciding whether to remove or transform them.

## Part C: NumPy Coding Questions

### Q16. How do you calculate Mean using NumPy?

```python
np.mean(dataset)
```

### Q17. How do you calculate Standard Deviation?

```python
np.std(dataset)
```

### Q18. How do you calculate Z-Score?

```python
z_score = (value - mean) / std
```

### Q19. How do you calculate Q1 and Q3?

```python
np.percentile(dataset, [25, 75])
```

### Q20. How do you calculate IQR?

```python
q1, q3 = np.percentile(dataset, [25, 75])

iqr = q3 - q1
```

### Q21. How do you calculate Lower and Upper Fence?

```python
lower_fence = q1 - (1.5 * iqr)

upper_fence = q3 + (1.5 * iqr)
```

### Q22. How do you visualize outliers using Seaborn?

```python
sns.boxplot(x=dataset)
plt.show()
```

## Part D: Scenario-Based Questions

### Q23. Your dataset contains extremely high values. Which method would you consider?

**Answer:** I would inspect the data distribution and consider IQR, especially if the data is skewed.

### Q24. Your dataset is approximately normally distributed. Which method could you use?

**Answer:** Z-Score is a suitable method to consider.

### Q25. What happens if outliers are ignored?

**Answer:** Outliers can distort the mean, standard deviation, statistical summaries and predictions of certain Machine Learning algorithms.

### Q26. Should we always delete outliers?

**Answer:** No. First investigate whether they are data errors or genuine observations. Then choose an appropriate treatment.

## Part E: Advanced Understanding

### Q27. Is every value beyond the IQR fence an error?

**Answer:** No. It is a potential outlier, not necessarily an incorrect observation.

### Q28. Can Z-Score be affected by outliers?

**Answer:** Yes. Mean and Standard Deviation are sensitive to extreme observations, so extreme values can influence the calculated Z-Scores.

### Q29. What does an absolute Z-Score mean?

**Answer:** It represents the magnitude of the distance from the mean in standard deviation units, without considering direction.

### Q30. What is the difference between Population and Sample Standard Deviation?

**Answer:** Population Standard Deviation divides the sum of squared deviations by N, while Sample Standard Deviation divides by N − 1.

---

# 📝 12. Practice Questions

## Basic Practice

1. What is an Outlier?
2. What is Z-Score?
3. What is Standard Deviation?
4. What is IQR?
5. What is Q1?
6. What is Q3?
7. What is the difference between Z-Score and IQR?
8. Why is IQR more resistant to extreme values?
9. What is the purpose of a Boxplot?
10. Should every outlier be removed?

## Coding Practice

```python
# 1. Calculate Mean
np.mean(dataset)

# 2. Calculate Median
np.median(dataset)

# 3. Calculate Standard Deviation
np.std(dataset)

# 4. Calculate Q1 and Q3
np.percentile(dataset, [25, 75])

# 5. Calculate IQR
q1, q3 = np.percentile(dataset, [25, 75])

iqr = q3 - q1

# 6. Calculate Z-Score for every value
mean = np.mean(dataset)
std = np.std(dataset)

z_scores = (np.array(dataset) - mean) / std

# 7. Identify Z-Score outliers
z_outliers = np.array(dataset)[np.abs(z_scores) > 3]

print("Z-Score Outliers:", z_outliers)

# 8. Identify IQR outliers
iqr_outliers = [
    x for x in dataset
    if x < q1 - 1.5 * iqr or x > q3 + 1.5 * iqr
]

print("IQR Outliers:", iqr_outliers)
```

### Expected Result

```text
Z-Score Outliers: [102 107 108]

IQR Outliers: [102, 107, 108]
```

---

# 🎓 13. Learning Checklist

- [ ] Understand Outliers.
- [ ] Understand Mean and Standard Deviation.
- [ ] Understand Z-Score Formula.
- [ ] Implement Z-Score in Python.
- [ ] Understand Q1 and Q3.
- [ ] Understand IQR Formula.
- [ ] Calculate Lower and Upper Fence.
- [ ] Implement IQR in Python.
- [ ] Visualize Outliers using Boxplot.
- [ ] Compare Z-Score and IQR.
- [ ] Practice Interview Questions.
- [ ] Complete Coding Exercises.

---

# 🚀 Final Learning Summary

```text
                    OUTLIER DETECTION
                            |
                 +----------+----------+
                 |                     |
               Z-SCORE                 IQR
                 |                     |
              Mean + SD             Q1 + Q3
                 |                     |
          Calculate Z-Score        Calculate IQR
                 |                     |
           Threshold ±3           Calculate Fences
                 |                     |
          Detect Outliers         Detect Outliers
                 |                     |
                 +----------+----------+
                            |
                         BOXPLOT
                            |
                  VISUALIZE OUTLIERS
                            |
                    DATA PREPROCESSING
                            |
                    MACHINE LEARNING
```

## ⭐ Final Memory Trick

📊 Z-Score = Mean + Standard Deviation

📏 IQR = Q3 − Q1

⬇️ Lower Fence = Q1 − 1.5 × IQR

⬆️ Upper Fence = Q3 + 1.5 × IQR

📦 Boxplot = Visualize Potential Outliers

---

**Learning Goal:** Learn to identify, analyze and appropriately handle unusual observations before training Machine Learning models.

**Practice every concept in Google Colab and explain the logic behind each formula rather than memorizing code.**