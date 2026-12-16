# 📊 Covariance, Pearson & Spearman Correlation – Summary & Interview Preparation

## 📚 1. Covariance

**Definition:** Covariance measures how two variables change together.

### Formula

$$
Cov(X,Y)=\frac{\sum_{i=1}^{n}(X_i-\bar X)(Y_i-\bar Y)}{n-1}
$$

| Result | Meaning |
|---|---|
| Positive (+) | Both variables tend to move in the same direction |
| Negative (-) | Variables tend to move in opposite directions |
| Zero (≈ 0) | No linear co-movement |

**Remember:** Covariance tells us the direction of a relationship, but its magnitude depends on the units of measurement.

## 📈 2. Pearson Correlation

**Definition:** Pearson correlation measures the strength and direction of a linear relationship between two numerical variables.

### Formula

$$
r=\frac{Cov(X,Y)}{\sigma_X \times \sigma_Y}
$$

**Range:**

$$
-1 \leq r \leq +1
$$

| Value | Interpretation |
|---:|---|
| +1 | Perfect positive correlation |
| +0.7 | Strong positive correlation |
| +0.3 | Weak positive correlation |
| 0 | No linear correlation |
| -0.3 | Weak negative correlation |
| -0.7 | Strong negative correlation |
| -1 | Perfect negative correlation |

## 📊 3. Spearman Rank Correlation

**Definition:** Spearman correlation measures the strength and direction of a monotonic relationship using ranks.

### Formula

$$
\rho=1-\frac{6\sum d_i^2}{n(n^2-1)}
$$

Where:
- $\rho$ = Spearman correlation coefficient
- $d_i$ = Difference between ranks
- $n$ = Number of observations

**Remember:** Pearson uses original values; Spearman uses ranks.

*Note: This simplified formula applies when there are no tied ranks.*

## ⚖️ 4. Pearson vs Spearman

| Feature | Pearson | Spearman |
|---|---|---|
| Input | Original values | Ranks |
| Relationship | Linear | Monotonic |
| Outliers | More sensitive | Often less sensitive |
| Measures | Linear correlation | Rank correlation |
| Python | `pearsonr()` | `spearmanr()` |

## 🧪 5. Hypothesis Testing

Hypothesis testing helps us evaluate a claim about a population using sample data.

- **H₀ (Null Hypothesis):** The default assumption being tested.
- **H₁ (Alternative Hypothesis):** The competing claim.

Example:

$$
H_0:\text{No correlation between X and Y}
$$

$$
H_1:\text{A correlation exists between X and Y}
$$

## 🎯 6. P-value & Statistical Significance

Significance level:

$$
\alpha=0.05
$$

| Condition | Decision |
|---|---|
| p-value ≤ 0.05 | Reject H₀ |
| p-value > 0.05 | Fail to reject H₀ |

**Remember:**
- Small p-value → Evidence against H₀.
- Large p-value → Insufficient evidence against H₀.
- P-value is not the probability that H₀ is true.

---

## 💻 7. Python Code – Quick Revision

### Import Libraries

```python
import numpy as np
import pandas as pd
from scipy.stats import pearsonr, spearmanr
```

### Create Dataset

```python
height = [170, 160, 150, 145, 180]
weight = [75, 62, 60, 55, 85]
```

### Calculate Covariance

```python
covariance = np.cov(height, weight)

print("Covariance Matrix:")
print(covariance)

print("Covariance:", covariance[0, 1])
```

### Calculate Pearson Correlation

```python
r, p_value = pearsonr(height, weight)

print("Pearson Correlation:", r)
print("P-value:", p_value)
```

### Calculate Spearman Correlation

```python
rho, p_value = spearmanr(height, weight)

print("Spearman Correlation:", rho)
print("P-value:", p_value)
```

### Hypothesis Decision

```python
alpha = 0.05

if p_value <= alpha:
    print("Reject Null Hypothesis")
else:
    print("Fail to Reject Null Hypothesis")
```

### Important Python Functions

| Function | Purpose |
|---|---|
| `np.mean()` | Calculate mean |
| `np.std()` | Calculate standard deviation |
| `np.cov()` | Calculate covariance |
| `df.corr()` | Calculate correlation matrix |
| `pearsonr()` | Pearson correlation and p-value |
| `spearmanr()` | Spearman correlation and p-value |

---

# 🎤 8. Interview Questions & Answers

### Basic Level

**Q1. What is covariance?**

Answer: Covariance measures how two variables change together. It tells us whether they move in the same or opposite directions.

**Q2. What are the types of covariance?**

Answer:
- Positive covariance
- Negative covariance
- Zero covariance

**Q3. What is positive covariance?**

Answer: When one variable increases, the other variable also tends to increase.

**Q4. What is negative covariance?**

Answer: When one variable increases, the other variable tends to decrease.

**Q5. What is the limitation of covariance?**

Answer: Covariance depends on the measurement units of the variables, so its magnitude is difficult to compare across different datasets.

**Q6. What is correlation?**

Answer: Correlation measures the strength and direction of the relationship between two variables.

### Intermediate Level

**Q7. What is Pearson correlation?**

Answer: Pearson correlation measures the strength and direction of a linear relationship between two numerical variables.

**Q8. What is the range of Pearson correlation?**

Answer: The range is from -1 to +1.

**Q9. What does a correlation of +1 mean?**

Answer: It represents a perfect positive linear relationship.

**Q10. What does a correlation of -1 mean?**

Answer: It represents a perfect negative linear relationship.

**Q11. What does a correlation close to zero mean?**

Answer: It indicates little or no linear relationship. However, a nonlinear relationship may still exist.

**Q12. What is Spearman correlation?**

Answer: Spearman correlation measures the strength and direction of a monotonic relationship using the ranks of observations.

**Q13. What is the difference between Pearson and Spearman correlation?**

Answer: Pearson uses original numerical values and measures linear relationships. Spearman uses ranks and measures monotonic relationships.

**Q14. When should we use Spearman correlation?**

Answer: We can use Spearman when the data is ordinal, when ranks are meaningful, or when the relationship is monotonic but not necessarily linear.

### Hypothesis Testing & P-value

**Q15. What is hypothesis testing?**

Answer: Hypothesis testing is a statistical method used to evaluate a claim about a population using sample data.

**Q16. What is the null hypothesis?**

Answer: The null hypothesis is the default assumption that there is no effect, difference, or relationship being tested.

**Q17. What is the alternative hypothesis?**

Answer: The alternative hypothesis is the competing claim that an effect, difference, or relationship exists.

**Q18. What is a p-value?**

Answer: A p-value is the probability of observing the result, or a more extreme result, assuming the null hypothesis is true.

**Q19. What is the significance level?**

Answer: The significance level is the threshold used to decide whether a result is statistically significant. A common value is 0.05.

**Q20. What happens when p-value is less than 0.05?**

Answer: We reject the null hypothesis at the 5% significance level.

**Q21. What happens when p-value is greater than 0.05?**

Answer: We fail to reject the null hypothesis because there is insufficient evidence against it.

**Q22. Does a p-value of 0.03 mean the null hypothesis has a 3% probability of being true?**

Answer: No. It means that, assuming the null hypothesis is true, the probability of observing a result at least as extreme as ours is 3%.

**Q23. Does correlation mean causation?**

Answer: No. Correlation shows an association between variables, but it does not prove that one variable causes the other.

### Python Interview Questions

**Q24. Which NumPy function calculates covariance?**

Answer: `np.cov()`

**Q25. Which SciPy function calculates Pearson correlation?**

Answer: `pearsonr()`

**Q26. Which SciPy function calculates Spearman correlation?**

Answer: `spearmanr()`

**Q27. How do you calculate correlation using Pandas?**

Answer:

```python
df.corr()
```

**Q28. What does `pearsonr()` return?**

Answer: It returns the Pearson correlation coefficient and its two-sided p-value.

**Q29. What does `spearmanr()` return?**

Answer: It returns the Spearman rank correlation coefficient and its two-sided p-value.

---

## 🧠 9. One-Line Memory Tricks

| Concept | Quick Trick |
|---|---|
| Covariance | Direction |
| Positive Covariance | Same direction |
| Negative Covariance | Opposite direction |
| Pearson | Original values + Linear |
| Spearman | Ranks + Monotonic |
| H₀ | Default assumption |
| H₁ | Alternative claim |
| P-value | Evidence against H₀ |
| α = 0.05 | Significance threshold |
| Correlation | Not causation |

## 🔄 10. Complete Learning Flow

```text
Covariance
    ↓
Direction of Relationship
    ↓
Pearson Correlation
    ↓
Linear Relationship Strength
    ↓
Spearman Correlation
    ↓
Rank-Based Relationship
    ↓
Hypothesis Testing
    ↓
P-value
    ↓
Statistical Significance
```

## 🎯 Final Revision

- Covariance = Direction of relationship.
- Pearson = Linear relationship strength.
- Spearman = Rank-based monotonic relationship.
- Null Hypothesis = Default assumption.
- P-value = Evidence against the null hypothesis.
- p-value ≤ 0.05 = Reject H₀.
- Correlation ≠ Causation.

**Practice Goal:** Explain each concept in your own words and implement covariance, Pearson correlation, Spearman correlation, and hypothesis decisions independently using Python.