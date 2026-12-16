# 📊 Statistical Inference & Hypothesis Testing — Beginner's Complete README

**Level:** Absolute Beginner → Intermediate  
**Purpose:** Statistics for Data Science, Machine Learning and Interviews  
**Learning Style:** Simple explanations + real-life examples + formulas + Python practice.

---

# 📚 1. What Will You Learn?

| Chapter | Topic | What You Will Understand |
|---|---|---|
| 01 | Statistical Inference | How to make decisions using sample data |
| 02 | Hypothesis Testing | How to test a claim |
| 03 | Type I and Type II Errors | How statistical decisions can be wrong |
| 04 | One-Tailed and Two-Tailed Tests | How to choose the direction of a test |
| 05 | P-value and Alpha | How to make statistical decisions |
| 06 | Confidence Intervals | How to estimate a population value |
| 07 | Standard Error | How sample means vary |
| 08 | Z-Test | Testing a mean when population SD is known |
| 09 | T-Test | Testing a mean when population SD is unknown |
| 10 | Chi-Square Test | Testing categorical frequency data |
| 11 | Covariance | How two variables move together |
| 12 | Pearson Correlation | Measuring linear relationships |
| 13 | Spearman Correlation | Measuring rank-based relationships |
| 14 | F-Test and ANOVA | Comparing variation and group means |
| 15 | Python Implementation | Performing statistical tests with Python |

---

# 🧭 2. First Understand the Big Picture

Imagine a college has 10,000 students.

You want to know the average marks of all 10,000 students.

Checking every student takes time. Instead, you select 100 students and calculate their average marks.

You use those 100 students to understand the larger group.

This is the basic idea of statistical inference.

## Population vs Sample

```text
                 POPULATION
               10,000 Students
                      |
                      |
                 Select Sample
                      |
                      v
                   SAMPLE
                100 Students
                      |
                      v
               Calculate Mean
                      |
                      v
           Estimate Population Mean
```

| Term | Simple Meaning | Example |
|---|---|---|
| Population | Entire group | 10,000 students |
| Sample | Small selected group | 100 students |
| Parameter | Population measurement | Population mean |
| Statistic | Sample measurement | Sample mean |

**Remember:**

- Population = Entire group.
- Sample = Part of the group.
- Statistic = Value calculated from a sample.
- Parameter = Value describing a population.

---

# 3. Statistical Inference

Statistical inference means using sample data to understand or make conclusions about a population.

There are two major activities.

```text
          STATISTICAL INFERENCE
                    |
           +--------+--------+
           |                 |
           v                 v
       ESTIMATION        HYPOTHESIS
                           TESTING
           |                 |
           v                 v
   Estimate a value     Test a claim
           |                 |
           v                 v
   Confidence Interval  Statistical Test
```

## 3.1 Estimation

Estimation means using sample information to estimate an unknown population value.

Example:

- Sample average salary = ₹30,000.
- We use this sample average to estimate the population average salary.

## 3.2 Hypothesis Testing

Hypothesis testing means checking whether a claim about a population is supported by sample data.

Example:

A company claims that its employees' average salary is ₹30,000.

You collect salary information from a sample and test that claim.

**Difference:**

| Estimation | Hypothesis Testing |
|---|---|
| Estimates a population value | Tests a population claim |
| Gives an estimated value or range | Gives a statistical decision |
| Example: Estimate average salary | Example: Test whether average salary is ₹30,000 |

---

# 4. Hypothesis Testing — Start Here

Hypothesis testing is a process used to evaluate a claim using sample data.

## 4.1 Real-Life Example

A company claims:

"The average delivery time is 30 minutes."

You collect data from 50 deliveries.

Your goal is to check whether the company's claim is reasonable.

First, create two hypotheses.

### Null Hypothesis (H₀)

The initial claim being tested.

$$
H_0:\mu=30
$$

Meaning: Average delivery time is 30 minutes.

### Alternative Hypothesis (H₁)

The competing claim.

$$
H_1:\mu\neq30
$$

Meaning: Average delivery time is different from 30 minutes.

## 4.2 Hypothesis Testing Process

```text
       Identify the Problem
                |
                v
        Create Hypotheses
                |
          +-----+-----+
          |           |
          v           v
         H₀           H₁
          |           |
          +-----+-----+
                |
                v
          Collect Sample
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
         Compare with Alpha
                |
                v
         Make Final Decision
```

## 4.3 How Do We Make a Decision?

We compare the P-value with the significance level (alpha).

$$
p\leq\alpha \Rightarrow \text{Reject }H_0
$$

$$
p>\alpha \Rightarrow \text{Fail to reject }H_0
$$

Example:

- Alpha = 0.05
- P-value = 0.02

Since:

$$
0.02<0.05
$$

Decision: Reject H₀.

If P-value = 0.08:

$$
0.08>0.05
$$

Decision: Fail to reject H₀.

**Important:** Failing to reject H₀ does not prove that H₀ is true.

---

# 5. Type I and Type II Errors

Even after performing a statistical test, our decision can be incorrect.

There are two important errors.

## 5.1 Type I Error

Type I error happens when we reject a true null hypothesis.

Also called False Positive.

Example:

A medical test says a healthy person has a disease.

## 5.2 Type II Error

Type II error happens when we fail to reject a false null hypothesis.

Also called False Negative.

Example:

A medical test says a person does not have a disease when the person actually has it.

### Comparison

| Type I Error | Type II Error |
|---|---|
| Reject true H₀ | Fail to reject false H₀ |
| False Positive | False Negative |
| False alarm | Missed detection |
| Probability represented by α | Probability represented by β |

### Four Possible Outcomes

| Reality | Statistical Decision | Result |
|---|---|---|
| H₀ true | Do not reject H₀ | Correct |
| H₀ true | Reject H₀ | Type I error |
| H₀ false | Do not reject H₀ | Type II error |
| H₀ false | Reject H₀ | Correct |

### Memory Trick

**Type I = False Alarm**

**Type II = Missed Detection**

---

# 6. Significance Level (Alpha)

Alpha is the significance threshold selected before conducting a hypothesis test.

It represents the acceptable probability of a Type I error under the test procedure.

Common choices:

$$
\alpha=0.05
$$

$$
\alpha=0.01
$$

$$
\alpha=0.10
$$

Example:

If alpha = 0.05, the selected significance level is 5%.

### Alpha and P-value

| Condition | Decision |
|---|---|
| P-value ≤ Alpha | Reject H₀ |
| P-value > Alpha | Fail to reject H₀ |

### Example

Given:

- Alpha = 0.05
- P-value = 0.03

Since 0.03 is smaller than 0.05, reject H₀.

**Remember:** Alpha is selected before the test. P-value is calculated from the sample data.

---

# 7. One-Tailed and Two-Tailed Tests

Before selecting a statistical test, understand what question you are asking.

## 7.1 Right-Tailed Test

Question:

Is the average delivery time greater than 30 minutes?

Alternative hypothesis:

$$
H_1:\mu>30
$$

```text
             Normal Curve

                  /\
                /    \
              /        \
_____________/__________\____████
                           Right Tail
```

## 7.2 Left-Tailed Test

Question:

Is the average delivery time less than 30 minutes?

Alternative hypothesis:

$$
H_1:\mu<30
$$

```text
             Normal Curve

    ████
   Left Tail
        /\
      /    \
    /        \
___/__________\________________
```

## 7.3 Two-Tailed Test

Question:

Is the average delivery time different from 30 minutes?

Alternative hypothesis:

$$
H_1:\mu\neq30
$$

```text
             Normal Curve

      Left Tail       Right Tail
          |               |
__________|______95%______|__________
                /\
              /    \
            /        \
```

For a two-tailed test with alpha = 0.05:

$$
\frac{0.05}{2}=0.025
$$

Each tail contains 2.5%.

### Comparison

| Test | Alternative Hypothesis | Question |
|---|---|---|
| Right-tailed | μ > μ₀ | Is it greater? |
| Left-tailed | μ < μ₀ | Is it smaller? |
| Two-tailed | μ ≠ μ₀ | Is it different? |

**Memory Trick:**

- Greater than → Right.
- Less than → Left.
- Not equal → Both sides.

---

# 8. Confidence Interval

Suppose you want to estimate the average salary of employees.

You calculate a sample average of ₹30,000.

But the sample average may not be exactly equal to the population average.

A confidence interval gives a range of plausible values for the population mean.

## 8.1 Simple Example

Suppose the estimated average salary is ₹30,000.

The calculated interval is:

$$
[₹28,000,\ ₹32,000]
$$

This is an interval estimate of the population mean.

## 8.2 Confidence Interval Formula

General formula:

$$
CI=\text{Point Estimate}\pm\text{Margin of Error}
$$

For a population mean with known population standard deviation:

$$
CI=\bar{x}\pm Z_{\alpha/2}
\left(\frac{\sigma}{\sqrt{n}}\right)
$$

Where:

| Symbol | Meaning |
|---|---|
| x̄ | Sample mean |
| Z | Critical Z-value |
| σ | Population standard deviation |
| n | Sample size |
| σ/√n | Standard error |

## 8.3 Margin of Error

$$
ME=Z_{\alpha/2}\times SE
$$

## 8.4 Worked Example

Given:

- Sample mean = 520
- Population SD = 100
- Sample size = 25
- Confidence level = 95%
- Z critical value = 1.96

Step 1: Standard Error

$$
SE=\frac{100}{\sqrt{25}}
$$

$$
SE=20
$$

Step 2: Margin of Error

$$
ME=1.96\times20=39.2
$$

Step 3: Confidence Interval

$$
CI=520\pm39.2
$$

Lower bound:

$$
520-39.2=480.8
$$

Upper bound:

$$
520+39.2=559.2
$$

**Final Answer:**

$$
CI=[480.8,\ 559.2]
$$

### Diagram

```text
      Lower Bound                Upper Bound
          480.8                     559.2
             |-------------------------|
                       520
                   Sample Mean

             95% Confidence Interval
```

### What Happens When Sample Size Increases?

Generally, when sample size increases, standard error decreases.

$$
SE=\frac{\sigma}{\sqrt{n}}
$$

Therefore, the confidence interval becomes narrower if other factors remain unchanged.

**Memory Trick:** Confidence Interval = Estimate ± Margin of Error.

---

# 9. Standard Error

Standard error measures how much a sample statistic, such as the sample mean, varies across repeated samples.

Do not confuse standard deviation with standard error.

### Standard Deviation

Measures the spread of individual data values.

### Standard Error

Measures the variability of a sample statistic.

For the sample mean, when population SD is known:

$$
SE=\frac{\sigma}{\sqrt{n}}
$$

### Example

Given:

- Population SD = 20
- Sample size = 100

$$
SE=\frac{20}{\sqrt{100}}
$$

$$
SE=\frac{20}{10}=2
$$

### Comparison

| Standard Deviation | Standard Error |
|---|---|
| Spread of data values | Variability of sample statistic |
| Describes the dataset | Describes sampling uncertainty |
| Represented by σ or s | Often represented by SE |

---

# 10. Z-Test

A Z-test is used to test a population mean when the population standard deviation is known, with appropriate sampling assumptions.

### Z-Test Formula

$$
Z=\frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}
$$

Where:

- x̄ = Sample mean
- μ₀ = Hypothesized population mean
- σ = Population standard deviation
- n = Sample size

### Example

A company claims the average delivery time is 30 minutes.

You collect a sample.

Given:

- Sample mean = 32
- Hypothesized mean = 30
- Population SD = 10
- Sample size = 100

Step 1:

$$
SE=\frac{10}{\sqrt{100}}=1
$$

Step 2:

$$
Z=\frac{32-30}{1}
$$

$$
Z=2
$$

The Z-statistic is 2.

For a two-tailed test at alpha = 0.05, the critical values are approximately -1.96 and +1.96.

Since 2 is greater than 1.96, reject H₀.

### Z-Test Decision Diagram

```text
     Reject H₀      Do Not Reject H₀      Reject H₀
         |                  |                  |
       -1.96                0                +1.96
_________|__________________|__________________|________
```

**Important:** A Z-test is not automatically required just because n is greater than 30. Whether the population SD is known and whether the test assumptions are satisfied also matter.

---

# 11. T-Test

A t-test is commonly used to test a population mean when the population standard deviation is unknown and the sample standard deviation is used.

### T-Test Formula

$$
t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

Where:

- x̄ = Sample mean
- μ₀ = Hypothesized mean
- s = Sample standard deviation
- n = Sample size

## 11.1 Degrees of Freedom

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

## 11.2 Worked Example

Given:

- Sample mean = 520
- Hypothesized mean = 500
- Sample SD = 80
- Sample size = 25

Step 1: Standard Error

$$
SE=\frac{80}{\sqrt{25}}=16
$$

Step 2: T-statistic

$$
t=\frac{520-500}{16}
$$

$$
t=1.25
$$

Degrees of freedom:

$$
df=25-1=24
$$

The final decision requires comparing this statistic with the appropriate t critical value or calculating its P-value.

### Z-Test vs T-Test

| Z-Test | T-Test |
|---|---|
| Population SD known | Population SD unknown |
| Uses σ | Uses s |
| Standard normal distribution | Student's t-distribution |
| Z-statistic | t-statistic |

**Memory Trick:**

Z → Known population SD.

T → Unknown population SD.

---

# 12. One-Sample Z-Test vs One-Sample T-Test

Both tests compare a sample mean with a hypothesized population mean.

### One-Sample Z-Test

Tests whether the sample provides evidence that the population mean differs from a specified value, using known population SD.

### One-Sample T-Test

Tests the same type of claim using sample SD when population SD is unknown.

### Test Selection

```text
       Compare One Sample Mean
                   |
                   v
       Is Population SD Known?
              /         \
            YES          NO
             |            |
             v            v
          Z-TEST        T-TEST
```

---

# 13. Chi-Square Test

The Chi-square test is used with categorical data and frequency counts.

Imagine a shop sells three product categories:

- Mobile phones
- Laptops
- Tablets

You want to check whether the actual sales distribution matches the expected distribution.

The Chi-square test compares observed and expected frequencies.

## 13.1 Formula

$$
\chi^2=\sum\frac{(O-E)^2}{E}
$$

Where:

- O = Observed frequency
- E = Expected frequency
- Σ = Add the values for all categories

## 13.2 Simple Example

Suppose you expect 100 customers in each of three categories.

But your actual observations are:

| Category | Observed | Expected |
|---|---:|---:|
| Mobile | 120 | 100 |
| Laptop | 90 | 100 |
| Tablet | 90 | 100 |
| Total | 300 | 300 |

Step 1: Calculate each contribution.

Mobile:

$$
\frac{(120-100)^2}{100}=4
$$

Laptop:

$$
\frac{(90-100)^2}{100}=1
$$

Tablet:

$$
\frac{(90-100)^2}{100}=1
$$

Step 2: Add all contributions.

$$
\chi^2=4+1+1=6
$$

Step 3: Degrees of freedom for this goodness-of-fit test.

$$
df=k-1
$$

There are three categories:

$$
df=3-1=2
$$

Step 4: Compare with the critical value or P-value.

For df = 2 and alpha = 0.05, the critical value is approximately 5.991.

Since:

$$
6>5.991
$$

Reject H₀.

### Conclusion

The observed frequencies provide evidence that the category distribution differs from the expected distribution.

### Chi-Square Workflow

```text
       Observed Frequencies
                |
                v
       Expected Frequencies
                |
                v
        Calculate (O - E)
                |
                v
        Square the Difference
                |
                v
             Divide by E
                |
                v
         Add All Contributions
                |
                v
           Chi-Square Value
                |
                v
           Statistical Decision
```

**Memory Trick:** Chi-Square = Observed vs Expected.

---

# 14. Covariance

Covariance measures how two variables change together.

Imagine two variables:

- Hours studied
- Exam marks

If students who study more hours generally get higher marks, the variables tend to move in the same direction.

## 14.1 Types of Covariance

| Covariance | Meaning |
|---|---|
| Positive | Variables tend to move in the same direction |
| Negative | Variables tend to move in opposite directions |
| Near zero | Little linear co-movement is indicated |

### Diagram

```text
Positive:
X increases → Y tends to increase

Negative:
X increases → Y tends to decrease
```

## 14.2 Sample Covariance Formula

$$
\operatorname{Cov}(X,Y)=
\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{n-1}
$$

**Remember:** Covariance shows direction of movement, but its magnitude depends on the measurement units.

---

# 15. Pearson Correlation

Pearson correlation measures the strength and direction of a linear relationship between two numerical variables.

Example:

- Hours studied
- Exam marks

### Formula

$$
r=\frac{\operatorname{Cov}(X,Y)}{s_Xs_Y}
$$

Where:

- r = Pearson correlation coefficient
- Cov(X,Y) = Sample covariance
- sX = Sample SD of X
- sY = Sample SD of Y

### Range

$$
-1\leq r\leq1
$$

| r Value | Meaning |
|---:|---|
| +1 | Perfect positive linear relationship |
| Close to +1 | Strong positive linear relationship |
| 0 | No linear relationship |
| Close to -1 | Strong negative linear relationship |
| -1 | Perfect negative linear relationship |

### Visual Diagram

```text
Positive Relationship        Negative Relationship

       *                           *
         *                       *
           *                   *
             *               *
               *           *
                 *       *

      X increases             X increases
      Y increases             Y decreases
```

**Important:** Correlation does not prove causation.

---

# 16. Spearman Rank Correlation

Spearman correlation measures the strength and direction of a monotonic relationship using ranks.

Example:

You want to compare:

- Students' ranks in Mathematics
- Students' ranks in Science

It uses ranking rather than the original numerical values.

### Formula

For data without tied ranks:

$$
\rho=1-\frac{6\sum d_i^2}{n(n^2-1)}
$$

Where:

- ρ = Spearman rank correlation
- d = Difference between paired ranks
- n = Number of observations

### Pearson vs Spearman

| Pearson | Spearman |
|---|---|
| Uses original numerical values | Uses ranks |
| Measures linear relationship | Measures monotonic relationship |
| More affected by extreme values | Often less affected by extreme values |
| Uses r | Uses ρ |

**Memory Trick:**

Pearson → Original values and linear relationship.

Spearman → Ranks and monotonic relationship.

---

# 17. F-Test and ANOVA

These topics appear in the statistical session outline of the PDF and are useful to study after the previous chapters.

## 17.1 F-Test

An F-test uses a ratio of variances in certain statistical procedures.

One important application is comparing group variability.

## 17.2 ANOVA

ANOVA stands for Analysis of Variance.

It is used to compare the means of three or more groups.

### Example

A company tests three training programs.

| Group | Average Performance |
|---|---:|
| Training A | 70 |
| Training B | 75 |
| Training C | 85 |

Question:

Are the population means of these groups all equal, or is there evidence that at least one differs?

### Hypotheses

$$
H_0:\mu_1=\mu_2=\mu_3
$$

$$
H_1:\text{At least one group mean differs}
$$

### Diagram

```text
             ANOVA
               |
       +-------+-------+
       |       |       |
       v       v       v
    Group A  Group B  Group C
       |       |       |
       +-------+-------+
               |
               v
       Compare Group Means
               |
               v
          F Statistic
               |
               v
       Statistical Decision
```

**Remember:** ANOVA compares group means. It does not tell you by itself exactly which groups differ; additional comparisons may be needed.

---

# 18. How to Select the Correct Statistical Test

This is one of the most important skills for interviews and practical Data Science.

```text
              WHAT DO YOU WANT TO TEST?
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      One Mean       Categorical     Relationship
          |              Data         Between Variables
          |              |              |
          v              v              v
    Population SD?   Chi-Square     +----+----+
      /       \                    |         |
    Known   Unknown              Linear    Rank-based
      |       |                    |         |
      v       v                    v         v
    Z-Test  T-Test              Pearson   Spearman

          Three or More Group Means
                     |
                     v
                    ANOVA
```

**Important:** This is a starting guide, not a substitute for checking test assumptions and study design.

---

# 19. Python Practical Examples

Install the required libraries:

```bash
pip install numpy pandas scipy statsmodels matplotlib
```

## 19.1 One-Sample T-Test

```python
from scipy.stats import ttest_1samp

# Sample data
marks = [85, 90, 88, 92, 87, 89, 91, 86]

# Test whether population mean is 80
t_stat, p_value = ttest_1samp(marks, popmean=80)

print("T-statistic:", t_stat)
print("P-value:", p_value)

alpha = 0.05

if p_value <= alpha:
    print("Reject Null Hypothesis")
else:
    print("Fail to Reject Null Hypothesis")
```

## 19.2 One-Sample Z-Test

```python
from statsmodels.stats.weightstats import ztest

data = [88, 92, 94, 96, 97, 99, 105, 109, 110, 112]

z_stat, p_value = ztest(data, value=100)

print("Z-statistic:", z_stat)
print("P-value:", p_value)
```

For a formal Z-test, confirm that the known population SD and the assumptions are appropriate. The function above uses the sample data to estimate the standard error, so it is not a substitute for every known-population-SD Z-test setup.

## 19.3 Chi-Square Goodness-of-Fit Test

```python
from scipy.stats import chisquare

observed = [120, 90, 90]
expected = [100, 100, 100]

chi_stat, p_value = chisquare(
    f_obs=observed,
    f_exp=expected
)

print("Chi-square:", chi_stat)
print("P-value:", p_value)
```

## 19.4 Pearson Correlation

```python
from scipy.stats import pearsonr

hours = [1, 2, 3, 4, 5, 6]
marks = [40, 45, 55, 60, 70, 80]

r, p_value = pearsonr(hours, marks)

print("Pearson Correlation:", r)
print("P-value:", p_value)
```

## 19.5 Spearman Correlation

```python
from scipy.stats import spearmanr

math_ranks = [1, 2, 3, 4, 5]
science_ranks = [2, 1, 3, 5, 4]

rho, p_value = spearmanr(math_ranks, science_ranks)

print("Spearman Correlation:", rho)
print("P-value:", p_value)
```

---

# 🎤 20. Beginner Interview Questions and Answers

## Basic Questions

**Q1. What is statistics?**

Statistics is the science of collecting, organizing, analyzing, and interpreting data.

**Q2. What is statistical inference?**

It is the process of using sample data to estimate or make conclusions about a population.

**Q3. What is a population?**

The entire group we want to study.

**Q4. What is a sample?**

A smaller group selected from a population.

**Q5. What is a parameter?**

A numerical measurement that describes a population.

**Q6. What is a statistic?**

A numerical measurement calculated from sample data.

## Hypothesis Testing Questions

**Q7. What is hypothesis testing?**

It is a statistical process used to test a claim about a population using sample evidence.

**Q8. What is the null hypothesis?**

The initial claim or assumption being tested.

**Q9. What is the alternative hypothesis?**

The competing claim that suggests a difference, effect, or relationship.

**Q10. What is Type I error?**

Rejecting a true null hypothesis. It is a false positive.

**Q11. What is Type II error?**

Failing to reject a false null hypothesis. It is a false negative.

**Q12. What is alpha?**

Alpha is the significance threshold selected before the test.

**Q13. What is a P-value?**

It is the probability, assuming H₀ is true, of obtaining a test statistic at least as extreme as the observed one.

**Q14. What is the difference between alpha and P-value?**

Alpha is selected before testing. P-value is calculated from the observed sample data.

**Q15. When do you reject H₀?**

When P-value is less than or equal to alpha.

## Test Selection Questions

**Q16. What is a Z-test?**

A test commonly used for a population mean when the population standard deviation is known.

**Q17. What is a T-test?**

A test commonly used for a population mean when the population standard deviation is unknown.

**Q18. What is the difference between Z-test and T-test?**

Z-test uses population SD; T-test uses sample SD to estimate variability.

**Q19. What is standard error?**

It measures the variability of a sample statistic across repeated samples.

**Q20. What are degrees of freedom?**

They represent the number of independent pieces of information available for estimating a statistical quantity.

**Q21. What is a Chi-square test?**

A statistical test that compares observed and expected categorical frequencies.

**Q22. What is ANOVA?**

ANOVA is a method used to compare means across three or more groups.

## Correlation Questions

**Q23. What is covariance?**

It measures how two variables vary together.

**Q24. What is correlation?**

It measures the strength and direction of a relationship between variables.

**Q25. What is Pearson correlation?**

It measures linear association between two numerical variables.

**Q26. What is Spearman correlation?**

It measures rank-based monotonic association between two variables.

**Q27. Does correlation mean causation?**

No. Two variables can be correlated without one causing the other.

---

# 🧮 21. Numerical Interview Practice

Try to solve these before checking the answers.

### Question 1

A sample has mean = 100, population SD = 20, and sample size = 100.

Calculate the standard error.

<details>
<summary>Show Answer</summary>

$$
SE=\frac{20}{\sqrt{100}}
$$

$$
SE=2
$$

</details>

### Question 2

A sample mean is 105, hypothesized mean is 100, population SD is 10, and sample size is 25.

Calculate the Z-statistic.

<details>
<summary>Show Answer</summary>

$$
Z=\frac{105-100}{10/\sqrt{25}}
$$

$$
Z=\frac{5}{2}=2.5
$$

</details>

### Question 3

A sample mean is 110, hypothesized mean is 100, sample SD is 20, and sample size is 25.

Calculate the t-statistic.

<details>
<summary>Show Answer</summary>

$$
t=\frac{110-100}{20/\sqrt{25}}
$$

$$
t=\frac{10}{4}=2.5
$$

Degrees of freedom:

$$
df=25-1=24
$$

</details>

### Question 4

Observed frequencies are [50, 30, 20]. Expected frequencies are [40, 30, 30].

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

$$
\chi^2\approx5.833
$$

</details>

### Question 5

A test has alpha = 0.05 and P-value = 0.01. What is the decision?

<details>
<summary>Show Answer</summary>

Since:

$$
0.01<0.05
$$

Reject H₀.

</details>

### Question 6

A test has alpha = 0.05 and P-value = 0.12. What is the decision?

<details>
<summary>Show Answer</summary>

Since:

$$
0.12>0.05
$$

Fail to reject H₀.

</details>

---

# ⚡ 22. Complete Formula Cheat Sheet

| Topic | Formula |
|---|---|
| Standard Error of Mean | \(SE=\frac{\sigma}{\sqrt{n}}\) |
| Z-Test | \(Z=\frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}\) |
| T-Test | \(t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}\) |
| T Degrees of Freedom | \(df=n-1\) |
| Z Confidence Interval | \(\bar{x}\pm Z_{\alpha/2}\frac{\sigma}{\sqrt{n}}\) |
| T Confidence Interval | \(\bar{x}\pm t_{\alpha/2,df}\frac{s}{\sqrt{n}}\) |
| Margin of Error | Critical Value × Standard Error |
| Chi-Square | \(\chi^2=\sum\frac{(O-E)^2}{E}\) |
| Sample Covariance | \(\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{n-1}\) |
| Pearson Correlation | \(r=\frac{\operatorname{Cov}(X,Y)}{s_Xs_Y}\) |
| Spearman Correlation | \(\rho=1-\frac{6\sum d_i^2}{n(n^2-1)}\) |

---

# 🧠 23. One-Line Memory Tricks

| Topic | Remember |
|---|---|
| Population | Entire group |
| Sample | Part of the group |
| Statistical Inference | Sample → Population |
| Estimation | Find an approximate value |
| Hypothesis Testing | Test a claim |
| H₀ | Starting assumption |
| H₁ | Competing claim |
| Type I | False alarm |
| Type II | Missed detection |
| Alpha | Significance threshold |
| P-value | Evidence measured assuming H₀ |
| One-Tailed | One direction |
| Two-Tailed | Both directions |
| Confidence Interval | Estimate ± Margin of Error |
| Standard Error | Variability of sample statistic |
| Z-Test | Population SD known |
| T-Test | Population SD unknown |
| Chi-Square | Observed vs Expected |
| Covariance | Variables move together |
| Pearson | Linear relationship |
| Spearman | Rank relationship |
| ANOVA | Compare group means |

---

# 📅 24. My Recommended 14-Day Beginner Study Plan

| Day | Topic | Practice Goal |
|---|---|---|
| 1 | Population, Sample, Inference | Identify population and sample |
| 2 | Hypothesis Testing | Write H₀ and H₁ |
| 3 | Type I and Type II Errors | Identify false positive/negative |
| 4 | Alpha and P-value | Make test decisions |
| 5 | One-Tailed and Two-Tailed | Write alternative hypotheses |
| 6 | Confidence Interval | Calculate lower and upper bounds |
| 7 | Standard Error | Practice sample-mean examples |
| 8 | Z-Test | Solve numerical problems |
| 9 | T-Test | Calculate t and degrees of freedom |
| 10 | Chi-Square | Calculate observed vs expected |
| 11 | Covariance | Understand variable movement |
| 12 | Pearson and Spearman | Compare relationships |
| 13 | F-Test and ANOVA | Understand group comparison |
| 14 | Python + Interview Revision | Run tests and explain results |

---

# 🎯 25. Final Revision — What You Must Remember

```text
       STATISTICAL INFERENCE
                 |
                 v
         SAMPLE → POPULATION
                 |
                 v
          HYPOTHESIS TESTING
                 |
           +-----+-----+
           |           |
           v           v
          H₀           H₁
           |           |
           +-----+-----+
                 |
                 v
          CALCULATE P-VALUE
                 |
                 v
          COMPARE WITH ALPHA
                 |
          +------+------+
          |             |
          v             v
       p ≤ α          p > α
          |             |
          v             v
      REJECT H₀     FAIL TO REJECT H₀
```

### The 10 Most Important Things

1. Statistical inference uses sample data to understand a population.
2. Hypothesis testing checks a claim.
3. H₀ is the starting assumption; H₁ is the competing claim.
4. Type I error is a false positive.
5. Type II error is a false negative.
6. P-value is compared with alpha.
7. Confidence intervals estimate population values.
8. Z-test and T-test are commonly used for testing means.
9. Chi-square tests compare categorical frequencies.
10. Pearson and Spearman measure different types of relationships.

### My Final Advice

Do not memorize all formulas on the first day.

Follow this learning order:

**Understand the question → Identify the data → Select the correct method → Understand the formula → Solve a small example → Explain the result in your own words.**

For Machine Learning and Data Science, understanding the meaning of P-value, confidence interval, hypothesis testing, and correlation is especially important.

**Your goal is not just to calculate a statistical value. Your goal is to explain what that value tells you about the data.**