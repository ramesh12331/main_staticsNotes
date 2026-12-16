# 📊 Statistical Inference & Hypothesis Testing — Complete README

> **Source:** `1 (1).pdf` — 55 pages  
> **Level:** Beginner to Intermediate  
> **Purpose:** Statistics for Data Science and Machine Learning  
> **Includes:** Concepts, formulas, diagrams, numerical examples, Python implementation references, interview questions, and quick revision.

---

# 📚 1. Complete Topics Covered

| No. | Topic | Main Concepts |
|---:|---|---|
| 01 | Type I and Type II Errors | False Positive, False Negative |
| 02 | Confusion Matrix | TP, TN, FP, FN |
| 03 | One-Tailed and Two-Tailed Tests | Direction of hypothesis |
| 04 | Confidence Interval | Point Estimate, Margin of Error |
| 05 | Z-Test | Known population standard deviation |
| 06 | T-Test | Unknown population standard deviation |
| 07 | One-Sample Z-Test | Testing a population mean |
| 08 | One-Sample T-Test | Testing a population mean |
| 09 | Chi-Square Test | Categorical data and proportions |
| 10 | Covariance | Relationship between variables |
| 11 | Pearson Correlation | Linear relationship |
| 12 | Spearman Rank Correlation | Rank-based relationship |
| 13 | Practical Implementation | Python statistical testing |
| 14 | F-Test / ANOVA | Listed in the PDF's session topics |

---

# 🧭 2. Statistical Inference — Concept Flow

```text
                 STATISTICS
                     |
                     v
             STATISTICAL INFERENCE
                     |
          +----------+----------+
          |                     |
          v                     v
     ESTIMATION             HYPOTHESIS
          |                   TESTING
          |                     |
          v               +-----+------+
    CONFIDENCE             |            |
     INTERVAL             Z-TEST      T-TEST
                              |
                              v
                         CHI-SQUARE
                              |
                              v
                       CORRELATION
                              |
                     +--------+--------+
                     |                 |
                  PEARSON           SPEARMAN
                     |
                  COVARIANCE
```

Statistical inference uses sample data to draw conclusions about a population.

Two important activities are:

- **Estimation:** Estimate a population parameter using sample information.
- **Hypothesis testing:** Evaluate a claim about a population using sample evidence.

---

# 3. Type I and Type II Errors

The PDF explains two types of errors that can occur during hypothesis testing.

## 3.1 Reality Check

The important idea:

- Null hypothesis is either true or false in reality.
- Our statistical decision can be correct or incorrect.

## 3.2 Type I Error

Type I error occurs when we reject the null hypothesis even though it is actually true.

Also called **False Positive**.

Example:

A medical test says a person has a disease when the person does not have it.

## 3.3 Type II Error

Type II error occurs when we fail to reject the null hypothesis even though it is actually false.

Also called **False Negative**.

Example:

A medical test says a person does not have a disease when the person actually has it.

## 3.4 Four Possible Outcomes

| Reality | Our Decision | Result |
|---|---|---|
| H₀ is true | Do not reject H₀ | Correct decision |
| H₀ is true | Reject H₀ | Type I Error |
| H₀ is false | Do not reject H₀ | Type II Error |
| H₀ is false | Reject H₀ | Correct decision |

### Confusion Matrix Connection

```text
                 REALITY
              Positive  Negative
             +---------+---------+
Predicted    |         |         |
Positive     |   TP    |   FP    |
             +---------+---------+
Negative     |         |         |
             |   FN    |   TN    |
             +---------+---------+
```

- TP = True Positive
- TN = True Negative
- FP = False Positive
- FN = False Negative

For a hypothesis-testing analogy:

- Type I error = Rejecting a true H₀.
- Type II error = Not rejecting a false H₀.

### 🧠 Memory Trick

- Type I = False Alarm.
- Type II = Missed Detection.

---

# 4. One-Tailed and Two-Tailed Tests

The PDF uses a college placement-rate example.

Suppose:

- Existing placement rate = 85%.
- Sample size = 100 students.
- Observed placement rate = 88%.
- Significance level = 0.05.

We want to determine whether the college's placement rate differs from 85%, or whether it is greater than 85%.

## 4.1 One-Tailed Test

A one-tailed test checks for an effect in one specified direction.

Examples:

- Is the placement rate greater than 85%?
- Is the placement rate less than 85%?

### Right-Tailed Test

Used when testing whether a value is greater than the hypothesized value.

```text
               Normal Curve

                    /\
                  /    \
                /        \
_______________/__________\____████
                              Right
                              Tail
```

### Left-Tailed Test

Used when testing whether a value is less than the hypothesized value.

```text
               Normal Curve

     ████
       Left       /\
       Tail     /    \
              /        \
_____________/__________\_________
```

## 4.2 Two-Tailed Test

A two-tailed test checks whether a parameter is different from the hypothesized value in either direction.

Example:

Is the placement rate different from 85%?

```text
               Normal Curve

      Tail          Tail
     2.5%            2.5%
       |              |
_______|______95%_____|_______
             /\
           /    \
         /        \
```

For α = 0.05:

$$
\alpha=0.05
$$

Each tail receives:

$$
\frac{0.05}{2}=0.025
$$

For a standard normal two-tailed test, the critical values are approximately:

$$
Z=-1.96,\quad Z=+1.96
$$

### Comparison

| One-Tailed Test | Two-Tailed Test |
|---|---|
| Tests one direction | Tests both directions |
| One rejection region | Two rejection regions |
| Greater than or less than | Different from |
| Entire alpha in one tail | Alpha split between two tails |

### 🧠 Memory Trick

- Greater than → Right-tailed.
- Less than → Left-tailed.
- Not equal to → Two-tailed.

---

# 5. Confidence Interval

A confidence interval estimates a population parameter using sample data.

## 5.1 Point Estimate

A point estimate is a single statistic used to estimate a population parameter.

Example:

```text
Sample Mean (x̄)  ──────────> Population Mean (μ)

        2.9                    3.0
```

- Sample mean = x̄
- Population mean = μ

## 5.2 Confidence Interval Formula

The general structure is:

$$
CI=\text{Point Estimate}\pm\text{Margin of Error}
$$

For a population standard deviation that is known:

$$
CI=\bar{x}\pm Z_{\alpha/2}
\left(\frac{\sigma}{\sqrt{n}}\right)
$$

Where:

- x̄ = Sample mean
- Z = Critical Z-value
- σ = Population standard deviation
- n = Sample size
- σ/√n = Standard error

## 5.3 Margin of Error

$$
ME=Z_{\alpha/2}\times\frac{\sigma}{\sqrt{n}}
$$

## 5.4 Confidence Interval Diagram

```text
             Normal Distribution

                   /\
                 /    \
               /        \
______________/__________\____________
            Lower       Upper
             Bound       Bound

         <---- Confidence Interval ---->
```

## 5.5 CAT Exam Example — Known Population SD

The PDF gives:

- Population standard deviation = 100
- Sample size = 25
- Sample mean = 520
- Confidence level = 95%
- Alpha = 0.05

For a 95% two-sided Z interval:

$$
Z_{\alpha/2}=1.96
$$

### Step 1: Calculate Standard Error

$$
SE=\frac{\sigma}{\sqrt{n}}
$$

$$
SE=\frac{100}{\sqrt{25}}
$$

$$
SE=\frac{100}{5}=20
$$

### Step 2: Calculate Margin of Error

$$
ME=1.96\times20=39.2
$$

### Step 3: Calculate Bounds

Upper bound:

$$
520+39.2=559.2
$$

Lower bound:

$$
520-39.2=480.8
$$

<badge color="success">Final Answer</badge>

$$
CI=[480.8,\ 559.2]
$$

Interpretation: The calculated 95% confidence interval for the population mean is 480.8 to 559.2.

---

# 6. Z-Test

A Z-test is used to test a population mean when the population standard deviation is known, under the relevant sampling assumptions.

The PDF lists these conditions:

1. Population standard deviation is given.
2. Sample size is at least 30 in the illustrated large-sample approach.

## 6.1 Z-Test Formula

$$
Z=\frac{\bar{x}-\mu}
{\sigma/\sqrt{n}}
$$

Where:

- x̄ = Sample mean
- μ = Hypothesized population mean
- σ = Population standard deviation
- n = Sample size

## 6.2 Decision Rule — Two-Tailed Test

For α = 0.05:

$$
Z_{\text{critical}}=\pm1.96
$$

```text
      Reject H₀       Do not reject       Reject H₀
          |                 |                 |
        -1.96               0                +1.96
___________|________________|_________________|________
```

Decision:

- If Z is below -1.96, reject H₀.
- If Z is above +1.96, reject H₀.
- If Z is between -1.96 and +1.96, do not reject H₀.

## 6.3 CAT Exam Example — Z Confidence Interval

Given:

- x̄ = 520
- σ = 100
- n = 25
- Confidence level = 95%

$$
CI=520\pm1.96\left(\frac{100}{\sqrt{25}}\right)
$$

$$
=520\pm1.96(20)
$$

$$
=520\pm39.2
$$

$$
=[480.8,\ 559.2]
$$

---

# 7. T-Test

A t-test is used when the population standard deviation is unknown and we estimate variability using the sample standard deviation.

The PDF distinguishes:

- Z-test → Population standard deviation known.
- T-test → Population standard deviation unknown.

## 7.1 T-Test Formula

$$
t=\frac{\bar{x}-\mu}
{s/\sqrt{n}}
$$

Where:

- x̄ = Sample mean
- μ = Hypothesized population mean
- s = Sample standard deviation
- n = Sample size

## 7.2 Degrees of Freedom

For a one-sample t-test:

$$
df=n-1
$$

Example:

$$
n=25
$$

$$
df=25-1=24
$$

## 7.3 T Confidence Interval Formula

$$
CI=\bar{x}\pm t_{\alpha/2,df}
\left(\frac{s}{\sqrt{n}}\right)
$$

## 7.4 CAT Exam Example — Unknown Population SD

Given:

- Sample size = 25
- Sample mean = 520
- Sample standard deviation = 80
- Confidence level = 95%
- Degrees of freedom = 24
- Critical t-value = 2.064

### Step 1: Calculate Standard Error

$$
SE=\frac{80}{\sqrt{25}}
$$

$$
SE=\frac{80}{5}=16
$$

### Step 2: Calculate Margin of Error

$$
ME=2.064\times16
$$

$$
ME=33.024
$$

### Step 3: Calculate Bounds

Upper bound:

$$
520+33.024=553.024
$$

Lower bound:

$$
520-33.024=486.976
$$

<badge color="success">Final Answer</badge>

$$
CI=[486.976,\ 553.024]
$$

Approximately:

$$
[486.97,\ 553.02]
$$

### Z-Test vs T-Test

| Z-Test | T-Test |
|---|---|
| Population SD known | Population SD unknown |
| Uses σ | Uses s |
| Uses Z distribution | Uses t distribution |
| Z statistic | t statistic |
| Example: CAT first problem | Example: CAT second problem |

---

# 8. One-Sample Z-Test

The PDF explains a one-sample Z-test with an IQ and medication example.

## 8.1 Example from the PDF

A population has:

- Average IQ = 100
- Population SD = 15

A sample of 30 participants takes a medication.

The sample mean IQ is 140.

Question: Did the medication affect intelligence?

### Step 1: Define Hypotheses

Null hypothesis:

$$
H_0:\mu=100
$$

Alternative hypothesis:

$$
H_1:\mu\neq100
$$

This is a two-tailed test.

### Step 2: State Alpha

$$
\alpha=0.05
$$

### Step 3: Identify the Test

Population SD is known, so use a Z-test.

### Step 4: Calculate Z

$$
Z=\frac{\bar{x}-\mu}{\sigma/\sqrt{n}}
$$

Substitute:

$$
Z=\frac{140-100}{15/\sqrt{30}}
$$

$$
Z=\frac{40}{15/5.477}
$$

$$
Z\approx14.61
$$

### Step 5: Apply the Decision Rule

For a two-tailed test at α = 0.05:

$$
Z_{\text{critical}}=\pm1.96
$$

Since:

$$
14.61>1.96
$$

Reject H₀.

### Conclusion

The sample provides strong evidence that the population mean differs from 100.

**Important:** This statistical result alone does not prove that the medication caused the difference. Causal conclusions require an appropriate study design.

---

# 9. One-Sample T-Test

The PDF also uses a one-sample t-test for the medication example.

Given:

- Population mean under H₀ = 100
- Sample mean = 140
- Sample standard deviation = 20
- Sample size = 30
- Alpha = 0.05

## Step 1: Define Hypotheses

$$
H_0:\mu=100
$$

$$
H_1:\mu\neq100
$$

## Step 2: Calculate Degrees of Freedom

$$
df=n-1=30-1=29
$$

## Step 3: Calculate t Statistic

$$
t=\frac{\bar{x}-\mu}{s/\sqrt{n}}
$$

$$
t=\frac{140-100}{20/\sqrt{30}}
$$

$$
t=\frac{40}{3.6515}
$$

$$
t\approx10.95
$$

The handwritten notes show approximately 10.96.

## Step 4: Decision

The two-tailed critical t-value for df = 29 and α = 0.05 is approximately 2.045.

Since:

$$
10.96>2.045
$$

Reject H₀.

### Conclusion

There is strong statistical evidence that the population mean differs from 100.

---

# 10. Chi-Square Test

The PDF explains that the Chi-square test is a non-parametric test performed on categorical data.

It is used to compare observed and expected frequencies.

## 10.1 Chi-Square Formula

$$
\chi^2=\sum\frac{(O-E)^2}{E}
$$

Where:

- O = Observed frequency
- E = Expected frequency
- Σ = Sum across categories

## 10.2 When Is It Used?

The PDF demonstrates a Chi-square goodness-of-fit problem.

The question is whether the population distribution of age categories has changed between two censuses.

## 10.3 Example from the PDF

In the 2000 Indian Census, the age distribution was:

| Age Group | Population Percentage |
|---|---:|
| Below 18 | 20% |
| 18–35 | 30% |
| Above 35 | 50% |

In 2010, a sample of 500 individuals gave these observed counts:

| Age Group | Observed |
|---|---:|
| Below 18 | 121 |
| 18–35 | 288 |
| Above 35 | 91 |
| **Total** | **500** |

### Step 1: Calculate Expected Frequencies

Expected frequency:

$$
E=\text{Total Sample}\times\text{Expected Proportion}
$$

Below 18:

$$
E_1=500\times0.20=100
$$

18–35:

$$
E_2=500\times0.30=150
$$

Above 35:

$$
E_3=500\times0.50=250
$$

### Step 2: Build the Table

| Age Group | Observed (O) | Expected (E) |
|---|---:|---:|
| Below 18 | 121 | 100 |
| 18–35 | 288 | 150 |
| Above 35 | 91 | 250 |

### Step 3: Calculate Chi-Square

$$
\chi^2=\sum\frac{(O-E)^2}{E}
$$

$$
=\frac{(121-100)^2}{100}
+\frac{(288-150)^2}{150}
+\frac{(91-250)^2}{250}
$$

$$
=\frac{441}{100}
+\frac{19044}{150}
+\frac{25281}{250}
$$

$$
=4.41+126.96+101.124
$$

$$
\chi^2\approx232.49
$$

The handwritten notes show a result of approximately 232.94; the calculation using the displayed counts gives approximately 232.49.

### Step 4: Calculate Degrees of Freedom

For this goodness-of-fit example:

$$
df=k-1
$$

There are three categories:

$$
df=3-1=2
$$

### Step 5: Decision

At α = 0.05 and df = 2:

$$
\chi^2_{\text{critical}}\approx5.991
$$

Since:

$$
232.49>5.991
$$

Reject H₀.

### Conclusion

The sample provides strong evidence that the age distribution differs from the 2000 population proportions.

### Chi-Square Diagram

```text
       OBSERVED DATA
             |
             v
       EXPECTED DATA
             |
             v
      Calculate Difference
          (O - E)
             |
             v
       Square Difference
         (O - E)²
             |
             v
        Divide by E
             |
             v
        Add All Values
             |
             v
         Chi-Square
             |
             v
       Compare Critical
           Value
             |
             v
       Statistical Decision
```

---

# 11. Covariance

The PDF lists covariance in its later statistics session topics.

Covariance measures how two variables vary together.

### Basic Interpretation

- Positive covariance: Variables tend to move in the same direction.
- Negative covariance: Variables tend to move in opposite directions.
- Near-zero covariance: No strong linear co-movement is indicated.

### Sample Covariance Formula

$$
\operatorname{Cov}(X,Y)=
\frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{n-1}
$$

**Source note:** The supplied pages list covariance but do not show a complete worked covariance calculation.

---

# 12. Pearson Correlation Coefficient

Pearson correlation measures the strength and direction of a linear relationship between two numerical variables.

### Formula

$$
r=
\frac{\operatorname{Cov}(X,Y)}
{\sigma_X\sigma_Y}
$$

### Range

$$
-1\leq r\leq1
$$

| Correlation | Interpretation |
|---:|---|
| +1 | Perfect positive linear correlation |
| 0 | No linear correlation |
| -1 | Perfect negative linear correlation |

### Simple Diagram

```text
Positive Correlation       Negative Correlation

      *                         *
        *                     *
          *                 *
            *             *
              *         *
                *     *

        X increases in one direction;
        Y follows the same or opposite direction.
```

**Source note:** Pearson correlation is listed in the session topics, but a worked numerical example is not visible in the supplied pages.

---

# 13. Spearman Rank Correlation

Spearman rank correlation measures the strength and direction of a monotonic relationship using ranks.

It is based on the ranking of observations rather than requiring a linear relationship.

### Formula

When there are no tied ranks:

$$
\rho=1-\frac{6\sum d_i^2}{n(n^2-1)}
$$

Where:

- ρ = Spearman rank correlation
- d = Difference between paired ranks
- n = Number of paired observations

### Pearson vs Spearman

| Pearson | Spearman |
|---|---|
| Uses numerical values | Uses ranks |
| Measures linear association | Measures monotonic association |
| Sensitive to outliers | Often less sensitive to outliers |
| Uses r | Uses ρ |

**Source note:** Spearman rank correlation is listed in the PDF, but a complete worked example is not provided.

---

# 14. F-Test and ANOVA

The final session topic list in the PDF mentions:

- F-Test
- ANOVA

The supplied pages do not provide their formulas or worked calculations.

For your revision checklist:

- F-test: Study its purpose and assumptions.
- ANOVA: Study how it compares means across groups.

These need a separate detailed lesson beyond the supplied PDF.

---

# 15. Python Practical Implementation

The PDF shows Python statistical testing using `scipy.stats`.

## 15.1 One-Sample Z-Test

The notebook in the PDF uses `ztest` from `statsmodels`.

```python
from statsmodels.stats.weightstats import ztest

# IQ values for 20 patients
data = [
    88, 92, 94, 94, 96, 97, 97, 99, 99, 99,
    105, 109, 109, 109, 110, 112, 112, 113, 114, 115
]

# Test against hypothesized population mean
z_stat, p_value = ztest(data, value=100)

print("Z-statistic:", z_stat)
print("P-value:", p_value)
```

The PDF also shows changing the hypothesized value in the `ztest` function.

## 15.2 One-Sample T-Test

```python
from scipy.stats import ttest_1samp

data = [105, 110, 108, 115, 112, 109, 118, 114]

t_stat, p_value = ttest_1samp(data, popmean=100)

print("T-statistic:", t_stat)
print("P-value:", p_value)
```

## 15.3 Chi-Square Test

```python
from scipy.stats import chisquare

observed = [121, 288, 91]
expected = [100, 150, 250]

chi_stat, p_value = chisquare(
    f_obs=observed,
    f_exp=expected
)

print("Chi-square statistic:", chi_stat)
print("P-value:", p_value)
```

## 15.4 Pearson Correlation

```python
from scipy.stats import pearsonr

x = [10, 20, 30, 40, 50]
y = [15, 25, 35, 45, 55]

r, p_value = pearsonr(x, y)

print("Pearson correlation:", r)
print("P-value:", p_value)
```

## 15.5 Spearman Correlation

```python
from scipy.stats import spearmanr

x = [10, 20, 30, 40, 50]
y = [15, 25, 35, 45, 55]

rho, p_value = spearmanr(x, y)

print("Spearman correlation:", rho)
print("P-value:", p_value)
```

---

# 🎤 16. Interview Questions and Answers

## Level 1 — Basic Questions

### Q1. What is statistical inference?

**Answer:** Statistical inference is the process of using sample data to estimate population parameters or test claims about a population.

### Q2. What is the difference between a population and a sample?

**Answer:** A population is the entire group being studied. A sample is a subset selected from that population.

### Q3. What is a point estimate?

**Answer:** A point estimate is a single sample statistic used to estimate a population parameter. For example, the sample mean estimates the population mean.

### Q4. What is a confidence interval?

**Answer:** A confidence interval is a range of plausible values for a population parameter, calculated from sample data using a chosen confidence level.

### Q5. What is margin of error?

**Answer:** Margin of error represents the amount added to and subtracted from a point estimate to form the confidence interval.

$$
ME=\text{Critical Value}\times SE
$$

---

## Level 2 — Hypothesis Testing

### Q6. What is hypothesis testing?

**Answer:** Hypothesis testing is a statistical method used to evaluate a claim about a population using sample evidence.

### Q7. What is a null hypothesis?

**Answer:** The null hypothesis, H₀, is the initial claim or assumption tested using sample data.

### Q8. What is an alternative hypothesis?

**Answer:** The alternative hypothesis, H₁, is the competing claim that represents a difference, effect, or relationship.

### Q9. What is Type I error?

**Answer:** Type I error occurs when we reject a true null hypothesis. It is also called a false positive.

### Q10. What is Type II error?

**Answer:** Type II error occurs when we fail to reject a false null hypothesis. It is also called a false negative.

### Q11. What is significance level?

**Answer:** Significance level, represented by alpha, is the threshold used to decide whether evidence is sufficiently strong to reject the null hypothesis.

### Q12. What is a P-value?

**Answer:** A P-value is the probability, assuming the null hypothesis is true, of observing a test statistic at least as extreme as the one obtained.

### Q13. What is the difference between P-value and alpha?

**Answer:** Alpha is the chosen significance threshold, while the P-value is calculated from the sample data. We compare the P-value with alpha to make a statistical decision.

### Q14. When do we reject the null hypothesis?

**Answer:** When the P-value is less than or equal to the chosen significance level, we reject H₀.

$$
p\leq\alpha\Rightarrow\text{Reject }H_0
$$

### Q15. What if the P-value is greater than alpha?

**Answer:** We fail to reject the null hypothesis because the evidence is not sufficiently strong at the chosen significance level.

$$
p>\alpha\Rightarrow\text{Fail to reject }H_0
$$

---

## Level 3 — Z-Test and T-Test

### Q16. What is a Z-test?

**Answer:** A Z-test is a statistical test that uses the standard normal distribution. For a one-sample mean test, it is commonly used when the population standard deviation is known and the assumptions are satisfied.

### Q17. What is a T-test?

**Answer:** A T-test uses the t-distribution and is commonly used to test a population mean when the population standard deviation is unknown and the sample standard deviation is used.

### Q18. What is the difference between Z-test and T-test?

**Answer:** The main distinction for a one-sample mean test is whether the population standard deviation is known. Z-tests use the population standard deviation, while t-tests use the sample standard deviation.

### Q19. What is standard error?

**Answer:** Standard error measures the variability of a sample statistic across repeated samples.

For a sample mean with known population SD:

$$
SE=\frac{\sigma}{\sqrt{n}}
$$

### Q20. What are degrees of freedom?

**Answer:** Degrees of freedom represent the number of independent values available for estimating a statistical quantity. In a one-sample t-test:

$$
df=n-1
$$

### Q21. What is a one-sample Z-test?

**Answer:** It tests whether a sample mean differs from a hypothesized population mean when the population standard deviation is known.

### Q22. What is a one-sample T-test?

**Answer:** It tests whether a sample mean differs from a hypothesized population mean when the population standard deviation is unknown.

---

## Level 4 — Tail Tests and Confidence Intervals

### Q23. What is a one-tailed test?

**Answer:** A one-tailed test checks for a difference in one specified direction, either greater than or less than the hypothesized value.

### Q24. What is a two-tailed test?

**Answer:** A two-tailed test checks whether the population parameter is different from the hypothesized value in either direction.

### Q25. When do we use a two-tailed test?

**Answer:** When the alternative hypothesis uses the not-equal-to sign.

$$
H_1:\mu\neq\mu_0
$$

### Q26. What is a 95% confidence interval?

**Answer:** It is an interval produced by a method that captures the true population parameter in 95% of repeated samples under the method's assumptions.

### Q27. What happens to the confidence interval when the sample size increases?

**Answer:** Generally, the standard error decreases, which makes the confidence interval narrower when other factors remain unchanged.

---

## Level 5 — Chi-Square and Correlation

### Q28. What is a Chi-square test?

**Answer:** A Chi-square test compares observed and expected frequencies for categorical data.

### Q29. What is the Chi-square formula?

**Answer:**

$$
\chi^2=\sum\frac{(O-E)^2}{E}
$$

### Q30. What is observed frequency?

**Answer:** Observed frequency is the actual count recorded in the sample.

### Q31. What is expected frequency?

**Answer:** Expected frequency is the count predicted under the null hypothesis.

### Q32. What is covariance?

**Answer:** Covariance measures how two variables vary together. A positive value indicates movement in the same direction, while a negative value indicates movement in opposite directions.

### Q33. What is Pearson correlation?

**Answer:** Pearson correlation measures the strength and direction of a linear relationship between two numerical variables.

### Q34. What is Spearman correlation?

**Answer:** Spearman correlation measures the strength and direction of a monotonic relationship using ranks.

### Q35. What is the difference between Pearson and Spearman correlation?

**Answer:** Pearson measures linear association using numerical values. Spearman measures rank-based monotonic association.

---

# 🧮 17. Numerical Interview Practice

Try these without looking at the solutions.

### Question 1 — Confidence Interval

A sample has:

- Mean = 100
- Population SD = 15
- Sample size = 36
- Confidence level = 95%

Find the confidence interval.

<details>
<summary>Show Answer</summary>

$$
SE=\frac{15}{\sqrt{36}}=2.5
$$

$$
ME=1.96\times2.5=4.9
$$

$$
CI=100\pm4.9
$$

**Answer: [95.1, 104.9]**

</details>

### Question 2 — T-Test

Given:

- Sample mean = 110
- Hypothesized mean = 100
- Sample SD = 20
- Sample size = 25

Calculate the t-statistic.

<details>
<summary>Show Answer</summary>

$$
t=\frac{110-100}{20/\sqrt{25}}
$$

$$
t=\frac{10}{4}=2.5
$$

**Answer: t = 2.5**

</details>

### Question 3 — Chi-Square

Observed:

$$
O=[50,30,20]
$$

Expected:

$$
E=[40,30,30]
$$

Calculate Chi-square.

<details>
<summary>Show Answer</summary>

$$
\chi^2=
\frac{(50-40)^2}{40}
+\frac{(30-30)^2}{30}
+\frac{(20-30)^2}{30}
$$

$$
=2.5+0+3.333
$$

**Answer: χ² ≈ 5.833**

</details>

### Question 4 — Type I Error

A researcher concludes that a new medicine has an effect when it actually has no effect. Which error is this?

<details>
<summary>Show Answer</summary>

**Type I Error — False Positive.**

</details>

### Question 5 — Type II Error

A researcher concludes that a medicine has no effect when it actually has an effect. Which error is this?

<details>
<summary>Show Answer</summary>

**Type II Error — False Negative.**

</details>

---

# ⚡ 18. Final Formula Cheat Sheet

| Topic | Formula |
|---|---|
| Z Statistic | \(Z=\frac{\bar{x}-\mu}{\sigma/\sqrt{n}}\) |
| T Statistic | \(t=\frac{\bar{x}-\mu}{s/\sqrt{n}}\) |
| Z Confidence Interval | \(\bar{x}\pm Z_{\alpha/2}\frac{\sigma}{\sqrt{n}}\) |
| T Confidence Interval | \(\bar{x}\pm t_{\alpha/2,df}\frac{s}{\sqrt{n}}\) |
| Standard Error | \(\frac{\sigma}{\sqrt{n}}\) |
| T Degrees of Freedom | \(n-1\) |
| Chi-Square | \(\chi^2=\sum\frac{(O-E)^2}{E}\) |
| Sample Covariance | \(\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{n-1}\) |
| Pearson Correlation | \(r=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}\) |
| Spearman Correlation | \(\rho=1-\frac{6\sum d_i^2}{n(n^2-1)}\) |

---

# 🧠 19. One-Line Memory Tricks

| Concept | Remember |
|---|---|
| Type I Error | Reject true H₀ |
| Type II Error | Fail to reject false H₀ |
| False Positive | Type I |
| False Negative | Type II |
| One-Tailed Test | One direction |
| Two-Tailed Test | Both directions |
| Confidence Interval | Point Estimate ± Margin of Error |
| Z-Test | Population SD known |
| T-Test | Population SD unknown |
| Standard Error | SD of sample statistic |
| Degrees of Freedom | n − 1 for one-sample t |
| Chi-Square | Observed vs Expected |
| Covariance | Variables move together |
| Pearson | Linear relationship |
| Spearman | Rank-based relationship |
| P-value | Evidence measured under H₀ |
| Alpha | Decision threshold |

---

# 🗺️ 20. How to Select the Correct Statistical Test

```text
             WHAT IS THE QUESTION?
                       |
           +-----------+-----------+
           |                       |
       Compare Mean           Categorical Data
           |                       |
           v                       v
      Population SD?           CHI-SQUARE
           |
       +---+---+
       |       |
      YES      NO
       |       |
       v       v
     Z-TEST   T-TEST


       Relationship Between Variables
                       |
                +------+------+
                |             |
              Linear       Rank / Monotonic
                |             |
                v             v
             PEARSON       SPEARMAN
```

**Note:** This is a beginner-level selection guide. Real test selection also depends on study design, independence, distributional assumptions, sample size, and data type.

---

# 📅 21. Suggested Revision Plan

| Day | Topics | Practice |
|---|---|---|
| Day 1 | Type I, Type II, Confusion Matrix | Identify error types |
| Day 2 | One-Tailed and Two-Tailed Tests | Draw tail diagrams |
| Day 3 | Confidence Interval | Solve Z interval examples |
| Day 4 | Z-Test and T-Test | Calculate test statistics |
| Day 5 | One-Sample Z-Test and T-Test | Solve medication example |
| Day 6 | Chi-Square Test | Calculate observed and expected frequencies |
| Day 7 | Covariance and Correlation | Understand Pearson and Spearman |
| Day 8 | Python Implementation | Practice using SciPy and Statsmodels |
| Day 9 | Interview Questions | Revise definitions and formulas |
| Day 10 | Complete Revision | Solve mixed numerical questions |

---

# ✅ 22. Source Coverage Checklist

- [x] Type I and Type II errors
- [x] Reality check and decision outcomes
- [x] Confusion matrix
- [x] One-tailed test
- [x] Two-tailed test
- [x] College placement example
- [x] Confidence interval
- [x] Point estimate
- [x] Margin of error
- [x] Z confidence interval
- [x] T confidence interval
- [x] CAT exam examples
- [x] One-sample Z-test
- [x] One-sample T-test
- [x] Hypothesis testing steps
- [x] P-value decision rule
- [x] Chi-square test
- [x] Indian Census example
- [x] Covariance topic
- [x] Pearson correlation topic
- [x] Spearman rank correlation topic
- [x] Python implementation examples
- [x] F-test / ANOVA topic reference
- [x] Interview questions and answers
- [x] Numerical practice
- [x] Final formula summary

---

# 🎯 Final Takeaway

Statistical inference helps us make decisions about populations using sample data.

Remember this learning order:

**Understand the hypothesis → Select the test → Calculate the statistic → Find the P-value or critical value → Make the decision → Explain the result.**

For Machine Learning and Data Science, focus especially on:

1. Confidence Intervals
2. Hypothesis Testing
3. Z-Test and T-Test
4. P-value and Significance Level
5. Chi-Square Test
6. Covariance and Correlation
7. Python implementation

**Master the logic behind the statistical test, not just the formula.**