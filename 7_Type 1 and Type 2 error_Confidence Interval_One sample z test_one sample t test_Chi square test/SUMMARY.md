# 📚 STATISTICS – COMPLETE FINAL SUMMARY

> **Purpose:** Quick revision of Statistics concepts, formulas, statistical tests, and Python functions for Machine Learning beginners.

---

## 📌 1. Introduction to Statistics

**Statistics** is the process of collecting, organizing, analyzing, interpreting, and presenting data.

| Concept | Meaning |
|---|---|
| Statistics | Science of understanding data |
| Population | Entire group being studied |
| Sample | Smaller part of a population |
| Parameter | Numerical measurement of a population |
| Statistic | Numerical measurement calculated from a sample |
| Statistical Inference | Using sample data to understand a population |
| Estimation | Estimating an unknown population value |
| Hypothesis Testing | Testing a claim using sample data |

### Population vs Sample

```text
             POPULATION
       +---------------------+
       |  All students       |
       |  1000 students      |
       |                     |
       |    +----------+     |
       |    |  SAMPLE  |     |
       |    | 100      |     |
       |    | students |     |
       |    +----------+     |
       +---------------------+
```

**Remember:** Population = Entire group | Sample = Part of the group.

---

## 🎯 2. Estimation vs Hypothesis Testing

| Estimation | Hypothesis Testing |
|---|---|
| Estimates an unknown value | Tests a claim |
| Gives a point estimate or interval | Gives a test statistic and P-value |
| Example: Estimate average salary | Example: Test whether average salary is ₹50,000 |

---

## 🧪 3. Hypothesis Testing

Hypothesis testing helps us decide whether sample evidence supports a claim about a population.

### Important terms

| Term | Meaning |
|---|---|
| Null Hypothesis (H₀) | Default assumption |
| Alternative Hypothesis (H₁) | Competing claim |
| Significance Level (α) | Threshold for rejecting H₀ |
| P-value | Probability, assuming H₀ is true, of observing a result at least as extreme as the one obtained |
| Critical Value | Cutoff value used in a test |
| Test Statistic | Calculated value used to evaluate the hypothesis |

### Hypothesis testing process

```text
        START
          |
          v
   Define H₀ and H₁
          |
          v
   Choose Alpha (α)
          |
          v
   Select Statistical Test
          |
          v
   Calculate Test Statistic
          |
          v
      Find P-value
          |
          v
     Compare P with α
          |
      +---+---+
      |       |
   P ≤ α    P > α
      |       |
      v       v
  Reject H₀  Fail to
             reject H₀
```

### Decision rule

| Condition | Decision |
|---|---|
| P-value ≤ α | Reject H₀ |
| P-value > α | Fail to reject H₀ |

**Important:** Failing to reject H₀ does not prove that H₀ is true.

### Types of errors

| Error | Meaning | Memory trick |
|---|---|---|
| Type I Error | Reject a true H₀ | False alarm |
| Type II Error | Fail to reject a false H₀ | Missed detection |

### Types of hypothesis tests

- **One-tailed test:** Tests for a difference in one specified direction.
- **Two-tailed test:** Tests for a difference in either direction.

---

## 📊 4. Confidence Interval

A confidence interval gives a range of plausible values for an unknown population parameter.

### Formula – Known population standard deviation

$$
CI = \bar{x} \pm Z_{\alpha/2}\frac{\sigma}{\sqrt{n}}
$$

Where:

- x̄ = Sample mean
- Z = Critical Z-value
- σ = Population standard deviation
- n = Sample size

### Example

Given:

- Sample mean = 100
- Population standard deviation = 10
- Sample size = 25
- 95% confidence level; Z = 1.96

$$
SE = \frac{10}{\sqrt{25}} = 2
$$

$$
ME = 1.96 \times 2 = 3.92
$$

$$
CI = 100 \pm 3.92
$$

**Answer:**

$$
CI = [96.08,\ 103.92]
$$

**Remember:** Confidence interval = Estimate ± Margin of Error.

---

## 📏 5. Standard Error

Standard Error (SE) measures the variability of a sample statistic across repeated samples.

### Formula

$$
SE = \frac{s}{\sqrt{n}}
$$

Where:

- s = Sample standard deviation
- n = Sample size

**Difference:**

| Standard Deviation | Standard Error |
|---|---|
| Measures spread of data | Measures variability of an estimate |
| Describes individual observations | Describes a sample statistic |

**Remember:** Larger sample size generally produces a smaller standard error.

---

## 📐 6. Z-Test

A Z-test can test a population mean when the population standard deviation is known, under suitable assumptions.

### Formula

$$
Z = \frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}
$$

Where:

- x̄ = Sample mean
- μ₀ = Hypothesized population mean
- σ = Population standard deviation
- n = Sample size

**Memory trick:** Z-test → Population standard deviation known.

---

## 📏 7. T-Test

A T-test can test a population mean when the population standard deviation is unknown and the sample standard deviation is used.

### Formula

$$
t = \frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

### Degrees of freedom

$$
df = n-1
$$

Where:

- x̄ = Sample mean
- μ₀ = Hypothesized population mean
- s = Sample standard deviation
- n = Sample size

**Memory trick:** T-test → Use sample standard deviation.

---

## 📦 8. Chi-Square Test

Chi-square tests are used with categorical frequency data.

### Formula

$$
\chi^2 = \sum \frac{(O-E)^2}{E}
$$

Where:

- O = Observed frequency
- E = Expected frequency

### Types

| Test | Purpose |
|---|---|
| Goodness-of-Fit | Checks whether observed frequencies fit an expected distribution |
| Test of Independence | Checks whether two categorical variables are associated |

**Memory trick:** Chi-square → Observed vs Expected frequencies.

---

## 🔗 9. Covariance

Covariance describes how two variables vary together.

### Sample covariance formula

$$
Cov(X,Y) =
\frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{n-1}
$$

### Interpretation

| Covariance | Meaning |
|---|---|
| Positive | Variables tend to move together |
| Negative | Variables tend to move in opposite directions |
| Near zero | Little linear co-variation |

**Remember:** Covariance tells the direction of joint variation, but its magnitude depends on the units of the variables.

---

## 📈 10. Correlation

Correlation measures the strength and direction of a relationship between variables.

### Pearson Correlation

Measures the strength and direction of a linear relationship between numerical variables.

$$
r = \frac{Cov(X,Y)}{s_Xs_Y}
$$

### Spearman Rank Correlation

Measures the strength and direction of a relationship using ranks.

$$
\rho = 1-\frac{6\sum d^2}{n(n^2-1)}
$$

Where:

- d = Difference between ranks
- n = Number of observations

*The simplified Spearman formula assumes there are no tied ranks.*

### Correlation interpretation

| Correlation | Meaning |
|---|---|
| +1 | Perfect positive correlation |
| 0 | No linear correlation |
| -1 | Perfect negative correlation |

**Important:** Correlation does not imply causation.

### Pearson vs Spearman

| Pearson | Spearman |
|---|---|
| Uses original numerical values | Uses ranks |
| Measures linear relationship | Measures monotonic relationship |
| Sensitive to outliers | Often less sensitive to outliers |

---

## ⚖️ 11. F-Test and ANOVA

### F-Test

The F-statistic is based on a ratio of variance estimates.

### ANOVA

ANOVA means **Analysis of Variance**.

It tests whether the means of three or more groups are equal.

### Formula

$$
F = \frac{MS_{between}}{MS_{within}}
$$

Where:

- MS Between = Between-group mean square
- MS Within = Within-group mean square

**Memory trick:** ANOVA → Compare multiple group means.

**Important:** A significant ANOVA result indicates that at least one group mean differs. Post-hoc tests are needed to identify which groups differ.

---

## 🧭 12. Which Statistical Test Should You Use?

| Problem | Statistical Test |
|---|---|
| Test a mean; population SD known | Z-test |
| Test a mean; population SD unknown | T-test |
| Compare observed and expected categorical frequencies | Chi-square goodness-of-fit |
| Check association between categorical variables | Chi-square independence |
| Measure linear relationship between numerical variables | Pearson correlation |
| Measure rank-based relationship | Spearman correlation |
| Compare three or more group means | ANOVA |

---

## 🐍 13. Python Libraries for Statistics

| Library | Main purpose |
|---|---|
| NumPy | Numerical calculations |
| Pandas | Data manipulation |
| SciPy | Statistical tests |
| Statsmodels | Statistical modeling and inference |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

### Important Python functions

| Function | Purpose |
|---|---|
| `scipy.stats.ttest_1samp()` | One-sample T-test |
| `scipy.stats.ttest_ind()` | Independent-samples T-test |
| `scipy.stats.ttest_rel()` | Paired T-test |
| `scipy.stats.chisquare()` | Chi-square goodness-of-fit |
| `scipy.stats.chi2_contingency()` | Chi-square test of independence |
| `scipy.stats.pearsonr()` | Pearson correlation |
| `scipy.stats.spearmanr()` | Spearman correlation |
| `scipy.stats.f_oneway()` | One-way ANOVA |

**Note:** Choose a Python implementation that matches the statistical test assumptions. For example, a Z-test that estimates standard error from sample data is not automatically the classic known-population-SD Z-test.

---

## 🧠 14. Complete Formula Cheat Sheet

| Topic | Formula |
|---|---|
| Z-Test | $Z = \frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}$ |
| T-Test | $t = \frac{\bar{x}-\mu_0}{s/\sqrt{n}}$ |
| Standard Error | $SE = \frac{s}{\sqrt{n}}$ |
| Confidence Interval | $CI = \bar{x} \pm Z_{\alpha/2}\frac{\sigma}{\sqrt{n}}$ |
| Chi-Square | $\chi^2 = \sum \frac{(O-E)^2}{E}$ |
| Sample Covariance | $Cov(X,Y) = \frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{n-1}$ |
| Pearson Correlation | $r = \frac{Cov(X,Y)}{s_Xs_Y}$ |
| Spearman Correlation | $\rho = 1-\frac{6\sum d^2}{n(n^2-1)}$ |
| ANOVA F-Statistic | $F = \frac{MS_{between}}{MS_{within}}$ |

### Formula symbols

| Symbol | Meaning |
|---|---|
| x̄ | Sample mean |
| μ₀ | Hypothesized population mean |
| σ | Population standard deviation |
| s | Sample standard deviation |
| n | Sample size |
| SE | Standard error |
| α | Significance level |
| O | Observed frequency |
| E | Expected frequency |
| Cov(X,Y) | Covariance |
| r | Pearson correlation |
| ρ | Spearman correlation |
| d | Difference between ranks |
| df | Degrees of freedom |
| MS | Mean square |

---

## ⚡ 15. Quick Memory Tricks

| Icon | Concept | Remember |
|---|---|---|
| 🧪 | Hypothesis Testing | Test a claim |
| 🎯 | H₀ | Default assumption |
| 🔍 | P-value | Evidence against H₀ |
| ⚠️ | Type I Error | Reject true H₀ |
| ⚠️ | Type II Error | Fail to reject false H₀ |
| 📐 | Z-Test | Population SD known |
| 📏 | T-Test | Population SD unknown |
| 📦 | Chi-Square | Categorical frequencies |
| 🔗 | Covariance | Variables move together or oppositely |
| 📈 | Pearson | Linear relationship |
| 🏅 | Spearman | Rank relationship |
| ⚖️ | ANOVA | Compare multiple means |

---

## 🗺️ 16. Complete Statistics Concept Map

```text
                    STATISTICS
                         |
          +--------------+--------------+
          |                             |
      ESTIMATION                 HYPOTHESIS TESTING
                                        |
                              +---------+---------+
                              |         |         |
                             H₀        H₁       Alpha
                                        |
                                     P-value
                                        |
                                Statistical Tests
                                        |
             +--------------------------+--------------------+
             |               |                |              |
           Z-Test          T-Test         Chi-Square       ANOVA
                                              |
                                    Categorical Data
             |
       Relationship Analysis
             |
       +-----+------+
       |            |
   Covariance   Correlation
                    |
              +-----+------+
              |            |
           Pearson      Spearman
```

---

## 📝 17. Self-Assessment Checklist

### Understanding

- [ ] I understand Population and Sample.
- [ ] I can explain Estimation and Hypothesis Testing.
- [ ] I understand H₀, H₁, Alpha and P-value.
- [ ] I understand Type I and Type II errors.
- [ ] I understand Confidence Intervals and Standard Error.

### Statistical Tests

- [ ] I can solve basic Z-test problems.
- [ ] I can solve basic T-test problems.
- [ ] I understand Chi-square tests.
- [ ] I can explain Covariance and Correlation.
- [ ] I understand Pearson and Spearman correlation.
- [ ] I understand F-test and ANOVA.

### Python Practice

- [ ] I can use NumPy for numerical calculations.
- [ ] I can use Pandas for data analysis.
- [ ] I can implement statistical tests using SciPy.
- [ ] I can interpret statistical results.
- [ ] I can visualize data using Matplotlib and Seaborn.

---

## 🎯 18. Final Revision Strategy

For every concept, follow this learning order:

1. **Understand:** What does it mean?
2. **Purpose:** Why do we use it?
3. **Formula:** Learn the mathematical expression.
4. **Numerical Example:** Solve a small problem by hand.
5. **Python:** Implement it using Python.
6. **Interpretation:** Explain the result in simple words.
7. **Application:** Connect it to a real-world dataset.

### Final Takeaway

**Statistics helps us understand data and make decisions under uncertainty. Machine Learning uses data to learn patterns and make predictions.**

> 🧠 Understand the concept → Learn the formula → Solve numerical problems → Practice Python → Apply to real-world datasets.

**Consistency is more important than memorizing every formula in one day.**
