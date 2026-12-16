# 📊 Covariance, Correlation & Statistical Significance

A beginner-friendly guide to understanding relationships between variables using Python, NumPy, Pandas, SciPy, and Matplotlib.

## 📚 Table of Contents

1. Introduction
2. Covariance
3. Positive and Negative Covariance
4. Limitations of Covariance
5. Pearson Correlation Coefficient
6. Spearman Rank Correlation
7. Hypothesis Testing
8. P-value
9. Statistical Significance
10. Complete Python Implementation
11. Quick Revision
12. Important Interview Questions

---

## 1. Introduction

In statistics, we often want to understand the relationship between two variables.

For example:

- Does height increase when weight increases?
- Does studying more hours improve exam scores?
- Does experience increase with salary?

Three important concepts help us understand these relationships:

| Concept | Purpose |
|---|---|
| Covariance | Identifies the direction of a relationship |
| Pearson Correlation | Measures the strength and direction of a linear relationship |
| Spearman Correlation | Measures the strength and direction of a rank-based, monotonic relationship |

## 2. Covariance

**Covariance measures how two variables change together.**

In simple words:

- When X increases, does Y also increase?
- When X increases, does Y decrease?
- Do the variables have no clear linear relationship?

### Formula

Sample covariance:

$$
Cov(X,Y)=\frac{\sum_{i=1}^{n}(X_i-\bar X)(Y_i-\bar Y)}{n-1}
$$

Where:

- $X_i$ = Individual value of X
- $Y_i$ = Individual value of Y
- $\bar X$ = Mean of X
- $\bar Y$ = Mean of Y
- $n$ = Number of observations

### Example

| Study Hours (X) | Exam Score (Y) |
|---:|---:|
| 2 | 6 |
| 3 | 4 |
| 4 | 3 |

Covariance helps us understand whether these two variables move in the same or opposite directions.

## 3. Types of Covariance

### 🟢 Positive Covariance

When X increases, Y generally increases.

Example:
- Study hours increase.
- Exam scores tend to increase.

$$
Cov(X,Y)>0
$$

### 🔴 Negative Covariance

When X increases, Y generally decreases.

Example:
- Study hours increase.
- Time spent on unrelated activities may decrease.

$$
Cov(X,Y)<0
$$

### ⚪ Zero Covariance

A covariance close to zero indicates little or no linear co-movement.

$$
Cov(X,Y)\approx 0
$$

Important: Zero covariance does not necessarily mean that no relationship exists. A nonlinear relationship may still be present.

## 4. Limitation of Covariance

The main limitation of covariance is that its magnitude depends on the measurement scales of the variables.

For example:

- Covariance = +100
- Covariance = -200
- Covariance = +2000

A larger absolute value does not automatically mean a stronger relationship when comparing variables with different scales.

**Solution:** Use the correlation coefficient to measure standardized relationship strength.

## 5. Pearson Correlation Coefficient

Pearson correlation measures the strength and direction of a linear relationship between two numerical variables.

### Formula

$$
r=\frac{Cov(X,Y)}{\sigma_X \times \sigma_Y}
$$

Where:

- $r$ = Pearson correlation coefficient
- $Cov(X,Y)$ = Covariance between X and Y
- $\sigma_X$ = Standard deviation of X
- $\sigma_Y$ = Standard deviation of Y

### Range

$$
-1 \leq r \leq +1
$$

| Correlation | Meaning |
|---:|---|
| +1 | Perfect positive linear correlation |
| +0.7 | Strong positive correlation |
| +0.3 | Weak positive correlation |
| 0 | No linear correlation |
| -0.3 | Weak negative correlation |
| -0.7 | Strong negative correlation |
| -1 | Perfect negative linear correlation |

These strength descriptions are general guidelines, not universal thresholds.

### Visual Understanding

- Positive: X increases → Y tends to increase.
- Negative: X increases → Y tends to decrease.
- Near zero: No clear linear pattern.

## 6. Spearman Rank Correlation

Spearman correlation measures the strength and direction of a relationship using the ranks of values instead of their original values.

It is useful when:

- Data is ordinal or rank-based.
- The relationship is monotonic but not necessarily linear.
- The data contains outliers that may strongly affect Pearson correlation.

### Formula

For data without tied ranks:

$$
\rho=1-\frac{6\sum d_i^2}{n(n^2-1)}
$$

Where:

- $\rho$ = Spearman rank correlation
- $d_i$ = Difference between the two ranks
- $n$ = Number of observations

### Example

| Height (X) | Weight (Y) | Height Rank | Weight Rank |
|---:|---:|---:|---:|
| 170 | 75 | 2 | 2 |
| 160 | 62 | 3 | 3 |
| 150 | 60 | 4 | 4 |
| 145 | 55 | 5 | 5 |
| 180 | 85 | 1 | 1 |

The ranks move together perfectly in this example.

Therefore:

$$
\rho=+1
$$

Note: When tied ranks exist, statistical software uses an appropriate tie-handling method rather than the simplified formula above.

## 7. Hypothesis Testing

Hypothesis testing is a statistical method used to evaluate a claim about a population using sample data.

There are two important hypotheses.

### Null Hypothesis (H₀)

The null hypothesis represents the assumption that there is no effect, difference, or relationship being tested.

Example:

$$
H_0: \text{There is no correlation between X and Y}
$$

### Alternative Hypothesis (H₁)

The alternative hypothesis represents the possibility of an effect, difference, or relationship.

Example:

$$
H_1: \text{There is a correlation between X and Y}
$$

## 8. P-value

The p-value measures how surprising the observed result, or a more extreme result, would be if the null hypothesis were true.

### Significance Level (α)

A commonly used significance level is:

$$
\alpha=0.05
$$

This represents a 5% threshold for the probability of a Type I error under the testing procedure.

### Decision Rule

| Condition | Decision |
|---|---|
| p-value ≤ 0.05 | Reject the null hypothesis |
| p-value > 0.05 | Fail to reject the null hypothesis |

**Important:** A p-value is not the probability that the null hypothesis is true.

Also, failing to reject the null hypothesis does not prove that it is true.

## 9. Complete Python Implementation

### Install Required Libraries

Run this command in your VS Code terminal:

```bash
pip install numpy pandas scipy matplotlib seaborn
```

### 9.1 Import Libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from scipy.stats import pearsonr, spearmanr
```

### 9.2 Create Dataset

```python
# Height and weight dataset

height = [170, 160, 150, 145, 180]
weight = [75, 62, 60, 55, 85]

# Create DataFrame
df = pd.DataFrame({
    "Height": height,
    "Weight": weight
})

print(df)
```

### 9.3 Calculate Mean

```python
mean_height = np.mean(height)
mean_weight = np.mean(weight)

print("Mean Height:", mean_height)
print("Mean Weight:", mean_weight)
```

### 9.4 Calculate Covariance

```python
covariance = np.cov(height, weight)

print("Covariance Matrix:")
print(covariance)

print("Covariance between Height and Weight:",
      covariance[0, 1])
```

**Remember:** `np.cov()` calculates sample covariance by default, using `n - 1` in the denominator.

### 9.5 Calculate Pearson Correlation

```python
pearson_corr, pearson_p = pearsonr(height, weight)

print("Pearson Correlation:", pearson_corr)
print("P-value:", pearson_p)
```

### 9.6 Calculate Spearman Correlation

```python
spearman_corr, spearman_p = spearmanr(height, weight)

print("Spearman Correlation:", spearman_corr)
print("P-value:", spearman_p)
```

### 9.7 Visualize Correlation

```python
plt.figure(figsize=(7, 5))

plt.scatter(height, weight)

plt.xlabel("Height")
plt.ylabel("Weight")
plt.title("Height vs Weight")

plt.grid(True)
plt.show()
```

### 9.8 Correlation Heatmap

```python
plt.figure(figsize=(6, 4))

sns.heatmap(
    df.corr(),
    annot=True,
    cmap="coolwarm",
    vmin=-1,
    vmax=1
)

plt.title("Correlation Heatmap")
plt.show()
```

## 10. Hypothesis Testing with Pearson Correlation

Let's test whether height and weight have a statistically significant linear correlation.

```python
from scipy.stats import pearsonr

height = [170, 160, 150, 145, 180]
weight = [75, 62, 60, 55, 85]

# Calculate correlation and p-value
r, p_value = pearsonr(height, weight)

# Significance level
alpha = 0.05

print("Pearson Correlation:", r)
print("P-value:", p_value)

if p_value <= alpha:
    print("Reject Null Hypothesis")
    print("Statistically significant correlation")
else:
    print("Fail to Reject Null Hypothesis")
    print("Insufficient evidence of linear correlation")
```

### Interpretation

- The correlation coefficient describes the direction and strength of the linear relationship.
- The p-value helps determine whether the observed correlation is statistically significant under the null hypothesis.
- Statistical significance does not prove causation.

## 11. Pearson vs Spearman Correlation

| Feature | Pearson | Spearman |
|---|---|---|
| Method | Original values | Ranks |
| Measures | Linear relationship | Monotonic relationship |
| Data | Numerical | Numerical or ordinal |
| Outlier sensitivity | More sensitive | Often less sensitive |
| Range | -1 to +1 | -1 to +1 |
| Python function | `pearsonr()` | `spearmanr()` |

## 12. Quick Revision

| Concept | One-line Meaning |
|---|---|
| Covariance | Shows how two variables change together |
| Positive Covariance | Both variables tend to move in the same direction |
| Negative Covariance | Variables tend to move in opposite directions |
| Zero Covariance | No linear co-movement |
| Pearson | Measures linear correlation |
| Spearman | Measures rank-based monotonic correlation |
| Null Hypothesis | The default assumption being tested |
| Alternative Hypothesis | The competing claim |
| P-value | Probability of results at least this extreme, assuming H₀ |
| Significance Level | Threshold used for a statistical decision |
| α = 0.05 | Common 5% significance threshold |

## 13. Important Interview Questions

**1. What is covariance?**

Covariance measures how two variables change together.

**2. What does positive covariance mean?**

Both variables tend to move in the same direction.

**3. What does negative covariance mean?**

The variables tend to move in opposite directions.

**4. What is the limitation of covariance?**

Its magnitude depends on the scales and units of the variables.

**5. What is Pearson correlation?**

It measures the strength and direction of a linear relationship between two variables.

**6. What is Spearman correlation?**

It measures the strength and direction of a monotonic relationship using ranks.

**7. What is the range of correlation?**

From -1 to +1.

**8. What is a p-value?**

It measures how likely the observed result, or a more extreme one, would be if the null hypothesis were true.

**9. What happens when p-value is less than or equal to 0.05?**

We reject the null hypothesis at the 5% significance level.

**10. Does correlation mean causation?**

No. Correlation alone does not establish that one variable causes another.

---

## 🎯 Final Learning Flow

```text
Covariance
    ↓
Understand Direction
    ↓
Pearson Correlation
    ↓
Understand Linear Strength
    ↓
Spearman Correlation
    ↓
Understand Rank-Based Relationships
    ↓
Hypothesis Testing
    ↓
P-value
    ↓
Statistical Significance
```

**Practice Goal:** Implement covariance, Pearson correlation, Spearman correlation, and p-value calculations independently using Python.

