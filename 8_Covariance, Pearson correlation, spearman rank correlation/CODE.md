# 📊 One-Sample T-Test – Python & Statistics

A beginner-friendly guide to understanding and implementing the One-Sample T-Test using Python, NumPy, SciPy, Pandas, and Seaborn.

## 📚 Table of Contents

1. What is a T-Test?
2. Why Do We Use a T-Test?
3. One-Sample T-Test
4. T-Test Formula
5. Hypothesis Testing
6. Python Implementation – Example 1
7. Python Implementation – Example 2
8. Iris Dataset – Correlation and Pairplot
9. Real-World Applications
10. Quick Revision
11. Interview Questions & Answers

---

## 1. What is a T-Test?

A **T-Test** is a statistical hypothesis testing method used to determine whether there is a significant difference between a sample mean and a hypothesized population mean, or between two sample means.

In simple words:

A T-Test helps us understand whether an observed difference in averages is statistically significant or could reasonably be due to random sampling variation.

### Example

Suppose the average age of a population is 30 years.

You randomly select 10 people and calculate their average age.

Now you want to know:

**Is the sample average significantly different from 30?**

We can use a One-Sample T-Test to investigate this question.

## 2. Why Do We Use a T-Test?

We use a T-Test when:

- We want to compare averages.
- We have a sample from a population.
- The population standard deviation is unknown.
- We want to test a hypothesis about a population mean.

### Where Do We Use It?

| Field | Example |
|---|---|
| Education | Compare students' average marks with a target score |
| Healthcare | Test whether average patient recovery time differs from a standard |
| Business | Compare average customer spending with a target |
| Research | Test whether a sample mean differs from a hypothesized mean |
| Data Science | Statistical analysis and hypothesis testing |

## 3. One-Sample T-Test

**Definition:** A One-Sample T-Test compares the mean of one sample against a specified population or hypothesized mean.

### Example

- Hypothesized population mean = 30
- Sample size = 10
- Sample mean = 32

Question: Is the sample mean significantly different from 30?

Python function:

```python
from scipy.stats import ttest_1samp

ttest_1samp(sample, popmean=30)
```

### When Should We Use It?

Use a One-Sample T-Test when:
- You have one sample.
- You want to compare its mean with a specific value.
- The population standard deviation is unknown.
- Observations are independent and the sample distribution is reasonably suitable for the test.

---

## 4. T-Test Formula

$$
t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

Where:

| Symbol | Meaning |
|---|---|
| $\bar{x}$ | Sample mean |
| $\mu_0$ | Hypothesized population mean |
| $s$ | Sample standard deviation |
| $n$ | Sample size |
| $t$ | T-statistic |

### Degrees of Freedom

$$
df=n-1
$$

**Remember:** The T-Test uses the sample standard deviation because the population standard deviation is unknown.

---

## 5. Hypothesis Testing

There are two hypotheses:

### Null Hypothesis (H₀)

The sample comes from a population whose mean equals the hypothesized mean.

$$
H_0:\mu=\mu_0
$$

### Alternative Hypothesis (H₁)

The population mean is different from the hypothesized mean.

$$
H_1:\mu\neq\mu_0
$$

### Significance Level

A commonly used significance level is:

$$
\alpha=0.05
$$

### Decision Rule

| Condition | Decision |
|---|---|
| p-value ≤ 0.05 | Reject H₀ |
| p-value > 0.05 | Fail to reject H₀ |

**Important:** Do not say "Accept H₀". A large p-value only means there is insufficient evidence to reject it.

---

# 💻 6. Python Implementation – Example 1

## Step 1: Import NumPy

```python
import numpy as np
```

## Step 2: Create Population Dataset

```python
ages = [
    10, 20, 35, 50, 28, 40, 55, 18,
    16, 55, 30, 25, 43, 18, 30, 28,
    14, 24, 16, 17, 32, 35, 26, 27,
    65, 18, 43, 23, 21, 20, 19, 70
]
```

This dataset contains the ages of 32 individuals.

## Step 3: Calculate Population Dataset Mean

```python
ages_mean = np.mean(ages)

print("Mean Age:", ages_mean)
```

**Why?**

To calculate the average age of all observations in the provided dataset.

## Step 4: Select a Random Sample

```python
sample_size = 10

age_sample = np.random.choice(ages, sample_size)

print("Random Sample:", age_sample)
```

**Why?**

To randomly select 10 observations from the dataset.

Note: `np.random.choice()` samples with replacement by default. To sample without replacement, use:

```python
age_sample = np.random.choice(
    ages,
    sample_size,
    replace=False
)
```

## Step 5: Calculate Sample Mean

```python
sample_mean = np.mean(age_sample)

print("Sample Mean:", sample_mean)
```

**Why?**

To calculate the average age of the selected sample.

## Step 6: Perform One-Sample T-Test

```python
from scipy.stats import ttest_1samp

result = ttest_1samp(age_sample, popmean=30)

print(result)
```

**Why?**

To test whether the sample mean is significantly different from the hypothesized mean of 30.

### Test Different Hypothesized Means

```python
ttest_1samp(age_sample, 30)

ttest_1samp(age_sample, 25)

ttest_1samp(age_sample, 28)

ttest_1samp(age_sample, 26)
```

**Why are we changing the mean?**

We are testing different hypotheses about the population mean using the same selected sample.

**Important:** The random sample changes every run unless a random seed is fixed. Therefore, results may also change. Repeatedly testing several hypothesized means also introduces a multiple-testing consideration.

### Understand the Output

SciPy returns:

```text
TtestResult(statistic=..., pvalue=..., df=...)
```

| Output | Meaning |
|---|---|
| `statistic` | Calculated t-statistic |
| `pvalue` | Two-sided p-value |
| `df` | Degrees of freedom |

---

# 💻 7. Python Implementation – Example 2

## Problem Statement

We have:
- A school age dataset containing 1500 observations.
- A Class A dataset containing 60 observations.
- We want to test whether the average age of Class A is significantly different from the average age in the school dataset.

## Step 1: Import Libraries

```python
import numpy as np
import pandas as pd
import scipy.stats as stats
import math

from scipy.stats import ttest_1samp
```

## Step 2: Set Random Seed

```python
np.random.seed(6)
```

**Why?**

To make the random data generation reproducible.

## Step 3: Generate School Age Dataset

```python
school_ages = stats.poisson.rvs(
    loc=18,
    mu=35,
    size=1500
)
```

**Why?**

To generate 1500 simulated school-age observations using a Poisson distribution.

## Step 4: Generate Class A Dataset

```python
classA_ages = stats.poisson.rvs(
    loc=18,
    mu=30,
    size=60
)
```

**Why?**

To generate 60 simulated age observations for Class A.

## Step 5: Calculate Class A Mean

```python
classA_ages.mean()
```

**Why?**

To calculate the average age of Class A.

## Step 6: Calculate School Mean

```python
school_ages.mean()
```

**Why?**

To calculate the average age of the school dataset. This value will be used as the hypothesized mean in our test.

## Step 7: Perform One-Sample T-Test

```python
_, p_value = ttest_1samp(
    classA_ages,
    popmean=school_ages.mean()
)

print("P-value:", p_value)
```

**Why?**

To test whether the Class A mean differs significantly from the school dataset mean.

## Step 8: Make a Hypothesis Decision

```python
if p_value <= 0.05:
    print("Reject H0")
else:
    print("Fail to Reject H0")
```

### Interpretation

- If p-value is less than or equal to 0.05, reject H₀.
- If p-value is greater than 0.05, fail to reject H₀.

**Statistical note:** `school_ages.mean()` is an estimated mean from a generated dataset, not a perfectly known population mean. The ordinary one-sample T-Test treats it as a fixed hypothesized value and does not account for its estimation uncertainty. If comparing two independently sampled groups, a two-sample test may be more appropriate.

---

# 🌸 8. Iris Dataset – Correlation and Pairplot

This section explores relationships between numerical features in the Iris dataset.

## Step 1: Import Seaborn

```python
import seaborn as sns
```

## Step 2: Load Dataset

```python
df = sns.load_dataset("iris")

df.head()
```

**Why?**

To load the Iris dataset, which contains flower measurements and species information.

### Important Features

| Feature | Meaning |
|---|---|
| sepal_length | Sepal length |
| sepal_width | Sepal width |
| petal_length | Petal length |
| petal_width | Petal width |
| species | Flower species |

## Step 3: Calculate Correlation Matrix

```python
df.corr(numeric_only=True)
```

**Why?**

To calculate correlations between numerical features.

## Step 4: Visualize Relationships Using Pairplot

```python
sns.pairplot(df)
```

**Why?**

To visualize pairwise relationships between numerical variables using scatter plots and distributions.

Note: By default, this pairplot does not distinguish flower species by color. To display species separately:

```python
sns.pairplot(df, hue="species")
```

### Where Is This Useful?

- Exploratory Data Analysis (EDA)
- Understanding feature relationships
- Identifying patterns in datasets
- Preparing data for Machine Learning

---

# 9. One-Sample T-Test vs Other T-Tests

| Test | Purpose | Example |
|---|---|---|
| One-Sample T-Test | Compare one sample mean with a hypothesized mean | Class average vs target average |
| Independent Two-Sample T-Test | Compare means of two independent groups | Class A vs Class B |
| Paired T-Test | Compare two related measurements | Before vs after treatment |

---

# 🎤 10. Interview Questions & Answers

## Basic Level

**Q1. What is a T-Test?**

Answer: A T-Test is a statistical method used to determine whether there is a significant difference between means.

**Q2. What is a One-Sample T-Test?**

Answer: It compares the mean of one sample with a specified hypothesized population mean.

**Q3. Why do we use a T-Test?**

Answer: We use it to test differences in means when the population standard deviation is unknown.

**Q4. What is the formula for a One-Sample T-Test?**

Answer:

$$
t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

**Q5. What is the significance level?**

Answer: It is the threshold used to make a statistical decision. A common value is 0.05.

## Intermediate Level

**Q6. What is the difference between a T-Test and a Z-Test?**

Answer: A Z-Test is commonly used when the population standard deviation is known, while a T-Test is commonly used when it is unknown and estimated from the sample.

**Q7. What is a p-value?**

Answer: It is the probability of obtaining the observed result, or a more extreme result, assuming the null hypothesis is true.

**Q8. What happens when p-value is less than 0.05?**

Answer: We reject the null hypothesis at the 5% significance level.

**Q9. What happens when p-value is greater than 0.05?**

Answer: We fail to reject the null hypothesis.

**Q10. What are degrees of freedom in a One-Sample T-Test?**

Answer: Degrees of freedom are calculated as sample size minus one.

$$
df=n-1
$$

## Advanced & Practical Questions

**Q11. What are the assumptions of a One-Sample T-Test?**

Answer:
1. Observations are independent.
2. The data is quantitative.
3. The population distribution is approximately normal, especially for small samples.
4. There should not be severe outliers that distort the sample mean and standard deviation.

**Q12. What is the difference between paired and independent T-Tests?**

Answer: An independent T-Test compares two unrelated groups. A paired T-Test compares two related measurements from the same individuals or matched subjects.

**Q13. Can we use a T-Test for a large sample?**

Answer: Yes. A T-Test can be used for large samples when its assumptions are reasonably satisfied.

**Q14. What does `ttest_1samp()` do?**

Answer: It performs a One-Sample T-Test and returns the test statistic, p-value, and degrees of freedom.

**Q15. Why do we use `np.random.seed()`?**

Answer: It makes random number generation reproducible, allowing us to obtain the same generated sample when the code is run again.

## Python Interview Questions

**Q16. Which SciPy function performs a One-Sample T-Test?**

Answer:

```python
ttest_1samp()
```

**Q17. How do you calculate the mean using NumPy?**

Answer:

```python
np.mean(data)
```

**Q18. How do you generate random samples using NumPy?**

Answer:

```python
np.random.choice(data, size=10)
```

**Q19. How do you calculate the correlation matrix in Pandas?**

Answer:

```python
df.corr(numeric_only=True)
```

**Q20. What is the purpose of `sns.pairplot()`?**

Answer: It visualizes pairwise relationships between numerical features in a dataset.

---

# 🧠 11. Quick Revision – Memory Tricks

| Concept | Remember |
|---|---|
| T-Test | Compare means |
| One-Sample T-Test | One sample vs hypothesized mean |
| Independent T-Test | Two independent groups |
| Paired T-Test | Two related measurements |
| T-statistic | Standardized difference |
| Degrees of Freedom | n - 1 |
| P-value | Evidence against H₀ |
| α = 0.05 | Significance threshold |
| Reject H₀ | Significant evidence against H₀ |
| Fail to Reject H₀ | Insufficient evidence against H₀ |
| `ttest_1samp()` | One-Sample T-Test |
| `np.random.choice()` | Random sampling |
| `sns.pairplot()` | Pairwise visualization |

# 🔄 12. Complete Learning Flow

```text
Population Dataset
       ↓
Random Sampling
       ↓
Calculate Sample Mean
       ↓
Select Hypothesized Mean
       ↓
One-Sample T-Test
       ↓
Calculate T-statistic
       ↓
Calculate P-value
       ↓
Compare with α = 0.05
       ↓
Reject H₀ / Fail to Reject H₀
```

# 🎯 13. Final Revision

- T-Test = Compare means.
- One-Sample T-Test = Sample mean vs hypothesized mean.
- T-statistic = Difference measured in standard-error units.
- P-value = Evidence against the null hypothesis.
- p-value ≤ 0.05 = Reject H₀.
- p-value > 0.05 = Fail to reject H₀.
- `ttest_1samp()` = Python One-Sample T-Test.
- `np.random.choice()` = Random sample selection.
- `sns.pairplot()` = Visualize feature relationships.

**Practice Goal:** Run both T-Test examples, interpret their p-values, and explain why we use a One-Sample T-Test instead of simply comparing two averages.