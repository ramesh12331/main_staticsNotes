# 🧠 One-Sample Z-Test in Python – IQ Example

> **Goal:** Understand how to perform a One-Sample Z-Test in Python and determine whether a sample mean is significantly different from a hypothesized population mean.

---

## 1. 🎯 What Is the Purpose of This Program?

Suppose a researcher wants to know whether a new drug affects the IQ levels of patients.

The researcher selects 20 patients, gives them the drug, and records their IQ scores.

Now, we want to answer this question:

**Is the average IQ of these 20 patients significantly different from the hypothesized population mean?**

We use a One-Sample Z-Test to investigate this question.

---

## 2. 📖 Problem Statement

Suppose IQ in a certain population is normally distributed with:

- Population Mean (μ) = 100
- Population Standard Deviation (σ) = 15
- Sample Size (n) = 20

A researcher gives a new drug to 20 patients and records their IQ levels.

The following IQ values are collected:

### Sample IQ Data

```python
data = [
    88, 92, 94, 94, 96,
    97, 97, 97, 99, 99,
    105, 109, 109, 109, 110,
    112, 112, 113, 114, 115
]
```

We will perform two tests:

- Screenshot 1: Hypothesized Mean = 100
- Screenshot 2: Hypothesized Mean = 110

---

## 3. 🧠 Understand the Important Concepts

| Term | Meaning |
|---|---|
| Population Mean (μ) | Average IQ of the entire population |
| Sample Mean (x̄) | Average IQ of the 20 patients |
| Population SD (σ) | Standard deviation of the population |
| Sample Size (n) | Total number of patients |
| Hypothesized Mean (μ₀) | Population mean value being tested |
| P-value | Probability, assuming H₀ is true, of observing a result at least as extreme as the one obtained |

### What Are We Testing?

First, let us take the Hypothesized Mean as 100.

**Null Hypothesis (H₀)**

The population mean is equal to 100.

$$
H_0:\mu=100
$$

**Alternative Hypothesis (H₁)**

The population mean is different from 100.

$$
H_1:\mu\neq100
$$

Since we want to check for a difference in either direction, we use a **Two-Tailed Test**.

---

## 4. 📌 What Is a One-Sample Z-Test?

A One-Sample Z-Test is used to compare the mean of one sample with a hypothesized population mean.

### Why Do We Use It?

For example:

A company claims that the average weight of its product is 100 grams.

We collect a sample of products and calculate their average weight.

Now, we want to determine whether the sample provides evidence that the actual population mean differs from 100 grams.

A One-Sample Z-Test can be used when the population standard deviation is known and the required assumptions are satisfied.

### Formula

$$
Z=\frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}
$$

Where:

- x̄ = Sample Mean
- μ₀ = Hypothesized Population Mean
- σ = Population Standard Deviation
- n = Sample Size

---

# 5. 💻 Screenshot 1 – Hypothesized Mean = 100

### Python Code

```python
from statsmodels.stats.weightstats import ztest

# IQ levels of 20 patients
data = [
    88, 92, 94, 94, 96,
    97, 97, 97, 99, 99,
    105, 109, 109, 109, 110,
    112, 112, 113, 114, 115
]

# Perform one-sample Z-test
ztest(data, value=100)
```

### Code Explanation

**Step 1: Import the Z-Test Function**

```python
from statsmodels.stats.weightstats import ztest
```

We import the `ztest` function from the Statsmodels library.

**Step 2: Enter the IQ Data**

```python
data = [88, 92, 94, 94, 96, ...]
```

We store the IQ scores of 20 patients in a Python list.

**Step 3: Perform the Test**

```python
ztest(data, value=100)
```

Here:

- `data` = IQ values of 20 patients.
- `value=100` = Hypothesized Population Mean.

We are testing whether the sample mean is significantly different from 100.

### Expected Output

```text
(1.5976, 0.1101)
```

- Z Statistic ≈ 1.5976
- P-value ≈ 0.1101

### Result Interpretation

Let us take the significance level:

$$
\alpha=0.05
$$

The P-value is:

$$
P=0.1101
$$

Compare the values:

$$
0.1101>0.05
$$

Therefore, we **fail to reject H₀**.

### Conclusion

There is insufficient statistical evidence to conclude that the population mean differs significantly from 100.

---

# 6. 💻 Screenshot 2 – Hypothesized Mean = 110

Now, we use the same IQ dataset.

However, we change the hypothesized mean from 100 to 110.

### Python Code

```python
from statsmodels.stats.weightstats import ztest

# IQ levels of 20 patients
data = [
    88, 92, 94, 94, 96,
    97, 97, 97, 99, 99,
    105, 109, 109, 109, 110,
    112, 112, 113, 114, 115
]

# Perform one-sample Z-test
ztest(data, value=110)
```

### What Has Changed?

In Screenshot 1:

```python
ztest(data, value=100)
```

In Screenshot 2:

```python
ztest(data, value=110)
```

Only the hypothesized mean has changed.

The sample data remains exactly the same.

### Expected Output

```text
(-3.6405, 0.00027)
```

- Z Statistic ≈ -3.6405
- P-value ≈ 0.00027

### Result Interpretation

Our significance level is:

$$
\alpha=0.05
$$

The P-value is:

$$
P=0.00027
$$

Compare the values:

$$
0.00027<0.05
$$

Therefore, we **reject H₀**.

### Conclusion

There is strong statistical evidence that the population mean differs from 110.

---

# 7. 📊 Screenshot 1 vs Screenshot 2

| Particulars | Screenshot 1 | Screenshot 2 |
|---|---:|---:|
| Sample Size | 20 | 20 |
| Hypothesized Mean | 100 | 110 |
| Z Statistic | 1.5976 | -3.6405 |
| P-value | 0.1101 | 0.00027 |
| Alpha | 0.05 | 0.05 |
| Decision | Fail to Reject H₀ | Reject H₀ |

### Why Are the Results Different?

We did not change the sample data.

We changed only the hypothesized mean.

The sample mean is:

$$
\bar{x}=103.05
$$

- 103.05 is relatively close to 100.
- 103.05 is farther from 110.

Therefore, the test produces different Z statistics and P-values.

**Important:** A different hypothesized mean changes the question being tested. It does not mean the drug's effect has been proven.

---

# 8. ⚠️ Important Technical Clarification

The problem statement provides:

$$
\sigma=15
$$

This means the population standard deviation is known.

However, the following Statsmodels code:

```python
ztest(data, value=100)
```

does not directly use the given population standard deviation of 15.

By default, it estimates the standard error using the sample standard deviation.

Therefore, the screenshot code and the classical Z-Test using the known population standard deviation are not the same calculation.

### Classical One-Sample Z-Test Using σ = 15

If we want to use the population standard deviation given in the problem statement, we can implement the classical Z-Test using SciPy.

### Python Code

```python
import numpy as np
from scipy.stats import norm

# IQ levels of 20 patients
data = [
    88, 92, 94, 94, 96,
    97, 97, 97, 99, 99,
    105, 109, 109, 109, 110,
    112, 112, 113, 114, 115
]

# Population parameters
population_mean = 100
population_std = 15

# Sample size
n = len(data)

# Calculate sample mean
sample_mean = np.mean(data)

# Calculate Z statistic
z_stat = (
    sample_mean - population_mean
) / (population_std / np.sqrt(n))

# Calculate two-tailed P-value
p_value = 2 * (1 - norm.cdf(abs(z_stat)))

print("Sample Mean:", sample_mean)
print("Z Statistic:", z_stat)
print("P-value:", p_value)

# Decision
alpha = 0.05

if p_value <= alpha:
    print("Reject H0")
else:
    print("Fail to Reject H0")
```

### Expected Output

```text
Sample Mean: 103.05
Z Statistic: 0.91
P-value: 0.36
Fail to Reject H0
```

Here, we directly use the known population standard deviation of 15.

### If the Hypothesized Mean Is 110

Change:

```python
population_mean = 100
```

To:

```python
population_mean = 110
```

The classical Z-Test will give approximately:

```text
Z Statistic: -2.07
P-value: 0.038
Reject H0
```

This illustrates why it is important to understand which standard deviation a statistical function uses.

---

# 9. 🧠 What Did We Learn?

Through this example, we learned:

1. What is a One-Sample Z-Test?
2. What is the difference between Population Mean and Sample Mean?
3. What is a Hypothesized Mean?
4. What are Null and Alternative Hypotheses?
5. Why do we use a Two-Tailed Test?
6. What is a Z Statistic?
7. How do we interpret a P-value?
8. How do we compare P-value with Alpha?
9. How do we use `ztest()` in Python?
10. How do we perform a classical Z-Test using a known population standard deviation?

---

# 10. ⚡ Quick Revision

| Concept | Remember |
|---|---|
| One-Sample Z-Test | Compare one sample mean with a hypothesized mean |
| H₀ | Default assumption |
| H₁ | Alternative claim |
| Hypothesized Mean | Population mean being tested |
| Z Statistic | Difference measured in standard-error units |
| P-value | Evidence against H₀ |
| Alpha | Significance threshold |
| P-value ≤ 0.05 | Reject H₀ |
| P-value > 0.05 | Fail to reject H₀ |

### Complete Test Workflow

```text
        ONE SAMPLE
             |
             v
   SET HYPOTHESIZED MEAN
             |
             v
     DEFINE H0 AND H1
             |
             v
    CALCULATE Z STATISTIC
             |
             v
      CALCULATE P-VALUE
             |
             v
      COMPARE WITH ALPHA
             |
             v
       MAKE DECISION
```

---

## 🎯 Final Takeaway

A One-Sample Z-Test helps us determine whether a sample mean is significantly different from a hypothesized population mean.

We calculate the test statistic, obtain the P-value, and compare it with the significance level to make a statistical decision.

**Remember: Statistical significance does not automatically prove that the drug caused the change.**

This example tests whether the observed sample mean differs from a hypothesized mean. It does not, by itself, establish that the drug caused any difference.