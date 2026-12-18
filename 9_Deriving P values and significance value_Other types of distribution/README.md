# 📘 Statistics & Probability Distributions – Complete Beginner's README

**Study Material:** `1(4).pdf` (20 pages) + `21(1).pdf` (14 pages)

## 📚 Topics Covered

### PDF 1 – P-value and Statistical Distributions
1. P-value and Significance Testing
2. Z-Test with Numerical Examples
3. Normal Distribution
4. Central Limit Theorem
5. Log-Normal Distribution

### PDF 2 – Probability Distributions
6. Bernoulli Distribution
7. Binomial Distribution
8. Power Law
9. Pareto Principle (80/20 Rule)
10. Poisson Distribution

---

# PART 1: P-VALUE AND SIGNIFICANCE TESTING

## 1. What is P-value?

A P-value is the probability of obtaining the observed result, or a result more extreme than it, assuming the Null Hypothesis (H₀) is true.

In simple words:

P-value helps us understand whether the sample result provides enough evidence against the Null Hypothesis.

### Why Do We Use P-value?

- To evaluate evidence against the Null Hypothesis.
- To make statistical decisions.
- To determine whether a result is statistically significant.
- To compare the P-value with the significance level.

### Important Terms

| Term | Meaning |
|---|---|
| Null Hypothesis (H₀) | The initial assumption being tested |
| Alternative Hypothesis (H₁) | The competing statement |
| P-value | Probability of the observed or more extreme result, assuming H₀ is true |
| Alpha (α) | Significance level selected before testing |
| Statistical Significance | A result is statistically significant when P-value is less than or equal to Alpha |

### Decision Rule

| Condition | Decision | Meaning |
|---|---|---|
| P-value ≤ Alpha | Reject H₀ | Statistically significant evidence against H₀ |
| P-value > Alpha | Fail to Reject H₀ | Insufficient evidence to reject H₀ |

### Example

Suppose:

- Alpha = 0.05
- P-value = 0.0088

Compare:

$$
0.0088<0.05
$$

**Decision: Reject H₀.**

The result is statistically significant at the 5% level.

### Important Points to Remember

1. Alpha is selected before conducting the test.
2. P-value is calculated using sample data.
3. P-value is not the probability that H₀ is true.
4. Failing to reject H₀ does not prove that H₀ is true.

---

# PART 2: Z-TEST

## 2. What is a Z-Test?

A Z-Test is a statistical hypothesis test used to determine whether a sample mean differs significantly from a population mean under suitable assumptions.

In the examples in the PDF, the population standard deviation is known.

### Z-Score Formula

$$
Z=\frac{\bar{x}-\mu}{\sigma/\sqrt{n}}
$$

### Explanation of Symbols

| Symbol | Meaning |
|---|---|
| Z | Z-score or test statistic |
| x̄ | Sample mean |
| μ | Population mean |
| σ | Population standard deviation |
| n | Sample size |
| σ/√n | Standard Error |

### What is a Z-Score?

A Z-score tells us how many standard errors a sample mean is away from the population mean.

- Positive Z-score: Sample mean is above the population mean.
- Negative Z-score: Sample mean is below the population mean.
- Zero Z-score: Sample mean equals the population mean.

### When Do We Use a Z-Test?

- Population standard deviation is known.
- Observations are independent.
- Population is normally distributed, or the sample size is sufficiently large under suitable conditions.

## 3. Important Z-Test Critical Values

| Test Type | Significance Level | Critical Z-Value |
|---|---:|---:|
| Two-tailed | 0.05 | ±1.96 |
| Two-tailed | 0.01 | ±2.576 |
| One-tailed | 0.05 | 1.645 (upper tail) |

### Understanding a Two-Tailed Test

For a 5% significance level:

- Left tail = 2.5%
- Central region = 95%
- Right tail = 2.5%

$$
2.5\%+95\%+2.5\%=100\%
$$

The critical values are approximately -1.96 and +1.96.

If the absolute Z-score is greater than 1.96, reject H₀.

---

## 4. Z-Test Numerical Example 1 – Average Weight of Bangalore Residents

**Problem from PDF:**

The average weight of residents in Bangalore is 168 pounds, with a population standard deviation of 3.9 pounds.

A sample of 36 individuals has an average weight of 169.5 pounds.

Test whether the average weight is different from 168 pounds at a 5% significance level.

### Given Values

| Parameter | Value |
|---|---:|
| Population Mean (μ) | 168 |
| Population Standard Deviation (σ) | 3.9 |
| Sample Mean (x̄) | 169.5 |
| Sample Size (n) | 36 |
| Alpha (α) | 0.05 |

### Step 1: State the Hypotheses

Null Hypothesis:

$$
H_0:\mu=168
$$

Alternative Hypothesis:

$$
H_1:\mu\neq168
$$

This is a two-tailed test because we are checking whether the mean is different in either direction.

### Step 2: Apply the Z-Test Formula

$$
Z=\frac{\bar{x}-\mu}{\sigma/\sqrt{n}}
$$

Substitute the values:

$$
Z=\frac{169.5-168}{3.9/\sqrt{36}}
$$

$$
Z=\frac{1.5}{3.9/6}
$$

$$
Z=\frac{1.5}{0.65}
$$

$$
Z=2.3077
$$

### Step 3: Find the Critical Value

For a two-tailed test with Alpha = 0.05:

$$
Z_{critical}=\pm1.96
$$

### Step 4: Make the Decision

$$
|2.3077|>1.96
$$

Therefore:

**Reject H₀.**

### Step 5: Calculate the P-value

For Z = 2.3077, the approximate two-tailed P-value is:

$$
P\text{-value}\approx0.0210
$$

Compare:

$$
0.0210<0.05
$$

**Final Conclusion:** There is statistically significant evidence that the population mean weight differs from 168 pounds.

**Calculation note:** The handwritten PDF appears to show a P-value of approximately 0.0088. That value does not match the displayed Z-score of 2.3077. The recalculated two-tailed P-value is approximately 0.0210.

---

## 5. Z-Test Numerical Example 2 – Average Age of College Students

**Problem from PDF:**

The average age of a college population is 24 years, with a standard deviation of 1.5 years.

A sample of 36 students has an average age of 25 years.

Test whether the average age is different from 24 years at a 5% significance level.

### Given Values

| Parameter | Value |
|---|---:|
| Population Mean (μ) | 24 |
| Population Standard Deviation (σ) | 1.5 |
| Sample Mean (x̄) | 25 |
| Sample Size (n) | 36 |
| Alpha (α) | 0.05 |

### Step 1: Hypotheses

$$
H_0:\mu=24
$$

$$
H_1:\mu\neq24
$$

### Step 2: Calculate Z-Score

$$
Z=\frac{\bar{x}-\mu}{\sigma/\sqrt{n}}
$$

$$
Z=\frac{25-24}{1.5/\sqrt{36}}
$$

$$
Z=\frac{1}{1.5/6}
$$

$$
Z=\frac{6}{1.5}
$$

$$
Z=4
$$

### Step 3: Compare with Critical Value

$$
|4|>1.96
$$

Therefore:

**Reject H₀.**

### Step 4: P-value

The approximate two-tailed P-value is:

$$
P\text{-value}\approx0.000063
$$

Since:

$$
0.000063<0.05
$$

**Final Conclusion:** There is strong statistical evidence that the population mean age differs from 24 years.

---

# PART 3: NORMAL DISTRIBUTION

## 6. What is Normal Distribution?

Normal Distribution is a continuous probability distribution with a symmetrical, bell-shaped curve.

In simple words, many observations are concentrated around the average, and fewer observations occur far away from the average.

### Normal Distribution Diagram

```text
                 Normal Distribution

                       Mean
                        |
                        |
                    .---|---.
                 .-'    |    '-.
               .'       |       '.
             .'         |         '.
           .'           |           '.
         .'             |             '.
  ______'_______________|_______________'______
                       |
```

### Main Characteristics

1. Bell-shaped curve.
2. Symmetrical around the mean.
3. Mean = Median = Mode.
4. Total area under the curve equals 1.
5. The two tails extend indefinitely.
6. The left and right sides have equal area.

### Normal Distribution Formula

$$
f(x)=\frac{1}{\sigma\sqrt{2\pi}}
e^{-\frac{(x-\mu)^2}{2\sigma^2}}
$$

Where:

| Symbol | Meaning |
|---|---|
| x | Observation |
| μ | Mean |
| σ | Standard deviation |
| σ² | Variance |
| π | Mathematical constant |
| e | Euler's number |

### Empirical Rule – 68%, 95%, 99.7%

| Range | Percentage of Data |
|---|---:|
| Mean ± 1 Standard Deviation | 68% |
| Mean ± 2 Standard Deviations | 95% |
| Mean ± 3 Standard Deviations | 99.7% |

### Example

Suppose the average student score is 70 and the standard deviation is 10.

| Range | Approximate Score Range | Data Coverage |
|---|---|---:|
| μ ± 1σ | 60 to 80 | 68% |
| μ ± 2σ | 50 to 90 | 95% |
| μ ± 3σ | 40 to 100 | 99.7% |

### Normal Distribution Applications

- Heights and weights (when approximately normal).
- Examination scores (when approximately normal).
- Measurement errors.
- Statistical inference.
- Z-tests and confidence intervals.

---

# PART 4: LOG-NORMAL DISTRIBUTION

## 7. What is Log-Normal Distribution?

A Log-Normal Distribution is a continuous probability distribution in which the logarithm of a positive random variable follows a Normal Distribution.

In simple words:

If the logarithm of a variable is normally distributed, the original variable follows a Log-Normal Distribution.

### Formula Relationship

If:

$$
Y=\ln(X)
$$

and Y follows a Normal Distribution, then X follows a Log-Normal Distribution.

$$
\ln(X)\sim N(\mu,\sigma^2)
$$

Then:

$$
X\sim LogNormal(\mu,\sigma^2)
$$

### Characteristics

- Values are positive.
- Distribution is usually right-skewed.
- It has a long right tail.
- Mean, median and mode are generally different.

### Normal vs Log-Normal

| Normal Distribution | Log-Normal Distribution |
|---|---|
| Symmetrical | Right-skewed |
| Can contain negative values | Only positive values |
| Bell-shaped | Long right tail |
| Mean = Median = Mode | Mean, median and mode generally differ |

### Examples

- Income and wealth data.
- Certain biological measurements.
- Some financial variables.
- Product prices and sizes in suitable datasets.

**Remember:** Normal distribution describes a variable directly; Log-Normal describes a variable whose logarithm is normally distributed.

---

# PART 5: BERNOULLI DISTRIBUTION

## 8. What is Bernoulli Distribution?

Bernoulli Distribution is a discrete probability distribution that describes one experiment with only two possible outcomes.

These outcomes are commonly called:

- Success = 1
- Failure = 0

### Example: Tossing a Coin

A fair coin has two possible outcomes.

| Outcome | Value | Probability |
|---|---:|---:|
| Head | 1 | 0.5 |
| Tail | 0 | 0.5 |

### Bernoulli Probability Formula

$$
P(X=1)=p
$$

$$
P(X=0)=1-p
$$

Where:

- p = Probability of success.
- 1-p = Probability of failure.

### General PMF Formula

$$
P(X=x)=p^x(1-p)^{1-x}
$$

Where x can be 0 or 1.

### Example: Unfair Coin

Suppose the probability of getting a Head is 0.3.

Given:

$$
p=0.3
$$

Probability of Head:

$$
P(X=1)=0.3
$$

Probability of Tail:

$$
P(X=0)=1-0.3=0.7
$$

### Mean and Variance

$$
Mean=p
$$

$$
Variance=p(1-p)
$$

### When Do We Use Bernoulli Distribution?

| Situation | Success | Failure |
|---|---|---|
| Coin toss | Head | Tail |
| Customer purchase | Purchase | No purchase |
| Website click | Click | No click |
| Email classification | Spam | Not spam |
| Loan application | Default | No default |

**Remember:** Bernoulli = One trial + Two outcomes.

---

# PART 6: BINOMIAL DISTRIBUTION

## 9. What is Binomial Distribution?

Binomial Distribution is a discrete probability distribution that calculates the number of successes in a fixed number of independent trials.

It is based on repeated Bernoulli trials.

### Conditions of Binomial Distribution

1. Fixed number of trials (n).
2. Each trial has only two possible outcomes.
3. Trials are independent.
4. Probability of success (p) remains constant.
5. We count the number of successes.

### Binomial Formula

$$
P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}
$$

Where:

| Symbol | Meaning |
|---|---|
| n | Total number of trials |
| k | Number of successes |
| p | Probability of success |
| 1-p | Probability of failure |
| X | Number of successes |

### Combination Formula

$$
\binom{n}{k}=\frac{n!}{k!(n-k)!}
$$

### Example: Tossing a Coin Three Times

A fair coin is tossed 3 times. Find the probability of getting exactly 2 Heads.

Given:

- n = 3
- k = 2
- p = 0.5
- 1-p = 0.5

Apply the formula:

$$
P(X=2)=\binom{3}{2}(0.5)^2(0.5)^{3-2}
$$

Calculate the combination:

$$
\binom{3}{2}=\frac{3!}{2!1!}=3
$$

Substitute:

$$
P(X=2)=3\times0.25\times0.5
$$

$$
P(X=2)=0.375
$$

**Final Answer = 0.375 or 37.5%.**

### Mean and Variance

$$
Mean=np
$$

$$
Variance=np(1-p)
$$

$$
Standard\ Deviation=\sqrt{np(1-p)}
$$

### Real-World Applications

- Number of customers who purchase a product.
- Number of students who pass an exam.
- Number of defective products in a fixed sample.
- Number of successful sales calls.
- Number of users who click an advertisement.

### Bernoulli vs Binomial

| Bernoulli Distribution | Binomial Distribution |
|---|---|
| One trial | Fixed number of trials |
| Two possible outcomes | Two possible outcomes in each trial |
| Represents one success/failure | Counts total successes |
| Single-trial model | Repeated-trial model |
| Example: One coin toss | Example: Ten coin tosses |

**Remember:** Bernoulli = One trial. Binomial = Multiple trials and count successes.

---

# PART 7: POWER LAW AND PARETO PRINCIPLE

## 10. What is Power Law?

Power Law describes a relationship in which the frequency or probability of a value is proportional to a power of its size.

A small number of items can account for a large share of the total, while many other items contribute relatively little.

### General Power Law Formula

$$
P(X=x)\propto x^{-\alpha}
$$

Where:

| Symbol | Meaning |
|---|---|
| X | Value or size |
| α | Power-law exponent |
| ∝ | Proportional to |

### Characteristics

- Often produces a heavy-tailed distribution.
- A few values can be extremely large.
- Many values may be relatively small.
- The distribution can be highly unequal.

### Examples

- Wealth distribution.
- Popularity of products.
- Website traffic.
- Network connections.
- Sales concentration.

---

## 11. Pareto Principle – 80/20 Rule

The Pareto Principle is commonly known as the 80/20 Rule.

It suggests that, in some situations, approximately 80% of results may come from 20% of causes.

### Examples from the PDF

| Situation | 80/20 Example |
|---|---|
| Wealth | 80% of wealth may be held by 20% of people |
| Company Projects | 80% of impact may come from 20% of projects |
| Sales | 80% of sales may come from 20% of products |
| Team Contribution | 80% of work may be completed by 20% of the team |

### Simple Explanation

Imagine a company sells 100 different products.

- A small group of products generates most of the revenue.
- The remaining products generate a smaller share.

This illustrates the 80/20 principle.

### Power Law vs Normal Distribution

| Power Law | Normal Distribution |
|---|---|
| Often has a heavy tail | Has relatively thin tails |
| Extreme values may be more common | Extreme values are less common |
| Can be highly unequal | Symmetrical |
| A few values may dominate | Values cluster around the mean |

**Important:** The 80/20 Rule is an approximate observation, not a fixed rule that applies to every dataset. The Pareto Principle is related to Pareto distributions and power-law-like behavior, but the terms are not mathematically identical in every context.

---

# PART 8: CENTRAL LIMIT THEOREM (CLT)

## 12. What is Central Limit Theorem?

The Central Limit Theorem states that when we repeatedly take sufficiently large independent random samples from a population and calculate their sample means, the distribution of those sample means becomes approximately normal under suitable conditions.

This can happen even when the original population is not normally distributed.

### Simple Explanation

Imagine a population containing thousands of people.

1. Select a random sample.
2. Calculate its average.
3. Select another random sample.
4. Calculate its average.
5. Repeat this process many times.
6. Collect all the sample averages.

The distribution of these sample averages becomes approximately normal under suitable conditions.

### CLT Process

```text
             ORIGINAL POPULATION
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Sample 1   Sample 2   Sample 3
          |          |          |
          v          v          v
       Mean 1     Mean 2     Mean 3
          |          |          |
          +----------+----------+
                     |
                     v
           SAMPLING DISTRIBUTION
                     |
                     v
          APPROXIMATELY NORMAL
             DISTRIBUTION
```

### CLT Formula

$$
\bar{X}\approx N\left(\mu,\frac{\sigma^2}{n}\right)
$$

Where:

| Symbol | Meaning |
|---|---|
| X̄ | Sample mean |
| μ | Population mean |
| σ² | Population variance |
| n | Sample size |
| σ/√n | Standard Error |

### Standard Error Formula

$$
SE=\frac{\sigma}{\sqrt{n}}
$$

### Example

Suppose:

- Population mean = 50
- Population standard deviation = 12
- Sample size = 36

Calculate the Standard Error:

$$
SE=\frac{12}{\sqrt{36}}
$$

$$
SE=\frac{12}{6}
$$

$$
SE=2
$$

The sampling distribution of the sample mean has:

| Parameter | Value |
|---|---:|
| Mean | 50 |
| Standard Error | 2 |
| Variance | 4 |

### Important CLT Concepts

| Concept | Meaning |
|---|---|
| Population | Entire group of observations |
| Sample | Selected subset of a population |
| Sample Mean | Average of a sample |
| Sampling Distribution | Distribution of a statistic across repeated samples |
| Standard Error | Standard deviation of a sampling distribution |

### Why Is CLT Important?

- Helps understand sampling distributions.
- Supports confidence interval calculations.
- Supports hypothesis testing.
- Helps approximate the distribution of sample means.
- Provides a foundation for statistical inference.

### When Do We Use CLT?

- Survey analysis.
- Business analytics.
- Quality control.
- Statistical estimation.
- Machine Learning foundations.

**Remember:** CLT = Distribution of sample means becomes approximately normal under suitable conditions.

---

# PART 9: POISSON DISTRIBUTION

## 13. What is Poisson Distribution?

Poisson Distribution is a discrete probability distribution used to calculate the probability of a particular number of events occurring in a fixed interval of time, space, distance or area.

### Simple Examples

- Number of calls received per hour.
- Number of customers arriving per minute.
- Number of website requests per second.
- Number of errors in a document.
- Number of machine failures in a month.

### Poisson Formula

$$
P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!}
$$

Where:

| Symbol | Meaning |
|---|---|
| X | Number of events |
| k | Exact number of events |
| λ | Average number of events per interval |
| e | Euler's number (approximately 2.71828) |
| k! | Factorial of k |

### Mean and Variance

$$
Mean=\lambda
$$

$$
Variance=\lambda
$$

$$
Standard\ Deviation=\sqrt{\lambda}
$$

### Example: Calls Received by a Call Center

A call center receives an average of 3 calls per minute.

Find the probability of receiving exactly 2 calls in one minute.

Given:

- λ = 3
- k = 2

Apply the formula:

$$
P(X=2)=\frac{e^{-3}\times3^2}{2!}
$$

$$
P(X=2)=\frac{e^{-3}\times9}{2}
$$

$$
P(X=2)\approx0.2240
$$

**Final Answer = 0.2240 or 22.40%.**

### Assumptions of Poisson Distribution

1. Events occur independently.
2. The average event rate is constant over the interval.
3. Events occur one at a time in the standard Poisson process.
4. We count the number of events in a specified interval.

### When Do We Use Poisson Distribution?

| Situation | Example |
|---|---|
| Customer service | Calls per hour |
| Website analytics | Requests per minute |
| Retail | Customer arrivals per hour |
| Manufacturing | Defects per product batch |
| Healthcare | Patient arrivals per time period |
| Technology | System errors per day |

### Applications Mentioned in the PDF

The PDF lists areas such as:

- Machine Learning algorithms.
- Deep Learning algorithms.
- Flask and Django.
- MongoDB and SQL.
- Blockchain systems.

These are possible application areas for event-count analysis or related statistical modeling. They do not all directly use the Poisson distribution.

**Remember:** Poisson = Number of events in a fixed interval.

---

# PART 10: COMPLETE DISTRIBUTION COMPARISON

## 14. Bernoulli vs Binomial vs Poisson vs Normal

| Feature | Bernoulli | Binomial | Poisson | Normal |
|---|---|---|---|---|
| Type | Discrete | Discrete | Discrete | Continuous |
| Main Purpose | One trial | Count successes | Count events | Model continuous values |
| Parameters | p | n, p | λ | μ, σ |
| Outcomes | 0 or 1 | 0 to n | 0, 1, 2, ... | Any real value |
| Mean | p | np | λ | μ |
| Variance | p(1-p) | np(1-p) | λ | σ² |
| Example | One coin toss | Heads in 10 tosses | Calls per hour | Heights |

## 15. Normal vs Log-Normal vs Power Law

| Feature | Normal | Log-Normal | Power Law |
|---|---|---|---|
| Shape | Bell-shaped | Right-skewed | Heavy-tailed |
| Symmetry | Symmetrical | Asymmetrical | Often asymmetrical |
| Values | Can be positive or negative | Positive only | Depends on support |
| Main Characteristic | Values cluster around mean | Logarithm is normal | A few values can dominate |
| Example | Measurement errors | Income-like data | Wealth or popularity patterns |

---

# PART 11: PYTHON IMPLEMENTATION

These examples are additional beginner practice to help you understand the distributions in the PDFs.

## 16. Install Required Libraries

```bash
pip install numpy pandas scipy matplotlib seaborn
```

## 17. Bernoulli Distribution

```python
from scipy.stats import bernoulli
import matplotlib.pyplot as plt

# Probability of success
p = 0.3

# Possible outcomes
x = [0, 1]

# Calculate probabilities
probabilities = bernoulli.pmf(x, p)

# Plot distribution
plt.bar(x, probabilities)

plt.xticks([0, 1], ["Failure", "Success"])
plt.xlabel("Outcome")
plt.ylabel("Probability")
plt.title("Bernoulli Distribution")

plt.show()
```

## 18. Binomial Distribution

```python
from scipy.stats import binom
import matplotlib.pyplot as plt

# Number of trials
n = 10

# Probability of success
p = 0.5

# Possible number of successes
x = range(n + 1)

# Calculate probabilities
probabilities = binom.pmf(x, n, p)

# Plot distribution
plt.bar(x, probabilities)

plt.xlabel("Number of Successes")
plt.ylabel("Probability")
plt.title("Binomial Distribution")

plt.show()
```

## 19. Poisson Distribution

```python
from scipy.stats import poisson
import matplotlib.pyplot as plt

# Average number of events
lam = 3

# Possible event counts
x = range(0, 11)

# Calculate probabilities
probabilities = poisson.pmf(x, lam)

# Plot distribution
plt.bar(x, probabilities)

plt.xlabel("Number of Events")
plt.ylabel("Probability")
plt.title("Poisson Distribution")

plt.show()
```

## 20. Normal Distribution

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

# Mean and standard deviation
mean = 50
std = 10

# Generate values
x = np.linspace(mean - 4 * std, mean + 4 * std, 100)

# Calculate probability density
y = norm.pdf(x, mean, std)

# Plot distribution
plt.plot(x, y)

plt.xlabel("Values")
plt.ylabel("Probability Density")
plt.title("Normal Distribution")

plt.show()
```

## 21. Z-Test using Python

```python
from scipy.stats import norm

# Given values
population_mean = 168
population_std = 3.9
sample_mean = 169.5
sample_size = 36

alpha = 0.05

# Calculate Z-score
z_score = (
    (sample_mean - population_mean)
    / (population_std / sample_size**0.5)
)

# Calculate two-tailed P-value
p_value = 2 * norm.sf(abs(z_score))

print("Z-Score:", z_score)
print("P-Value:", p_value)

# Decision
if p_value <= alpha:
    print("Reject H0")
else:
    print("Fail to Reject H0")
```

---

# PART 12: FORMULA CHEAT SHEET

## 22. All Important Formulas in One Table

| Topic | Formula |
|---|---|
| Z-Score | $Z=\frac{\bar{x}-\mu}{\sigma/\sqrt{n}}$ |
| Standard Error | $SE=\frac{\sigma}{\sqrt{n}}$ |
| Normal Distribution | $f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ |
| Bernoulli PMF | $P(X=x)=p^x(1-p)^{1-x}$ |
| Bernoulli Mean | $p$ |
| Bernoulli Variance | $p(1-p)$ |
| Binomial PMF | $P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$ |
| Binomial Mean | $np$ |
| Binomial Variance | $np(1-p)$ |
| Power Law | $P(X=x)\propto x^{-\alpha}$ |
| CLT | $\bar{X}\approx N(\mu,\sigma^2/n)$ |
| Poisson PMF | $P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!}$ |
| Poisson Mean | $\lambda$ |
| Poisson Variance | $\lambda$ |
| Log-Normal Relationship | $\ln(X)\sim N(\mu,\sigma^2)$ |

---

# PART 13: QUICK REVISION AND MEMORY TRICKS

## 23. One-Line Concept Revision

| Concept | Remember This |
|---|---|
| P-value | Evidence against H₀ |
| Alpha | Pre-decided significance level |
| Z-Test | Compare sample mean with population mean using known σ |
| Z-Score | Number of standard errors from the reference mean |
| Normal Distribution | Bell-shaped and symmetrical |
| Log-Normal Distribution | Logarithm of the variable is normally distributed |
| Bernoulli | One trial, two outcomes |
| Binomial | Fixed trials, count successes |
| Power Law | A few values can dominate the total |
| Pareto Principle | Approximate 80/20 pattern |
| CLT | Sample means become approximately normal |
| Poisson | Count events in a fixed interval |

## 24. Important Differences to Remember

| Comparison | Difference |
|---|---|
| P-value vs Alpha | P-value is calculated; Alpha is predefined |
| Z-Test vs Z-Score | Z-Test is a statistical test; Z-score is a standardized value |
| Bernoulli vs Binomial | One trial vs fixed multiple trials |
| Binomial vs Poisson | Fixed number of trials vs event count in an interval |
| Normal vs Log-Normal | Directly normal variable vs normally distributed logarithm |
| Population vs Sample | Entire group vs selected subset |
| Sample Mean vs Population Mean | Average of sample vs average of population |
| Standard Deviation vs Standard Error | Data spread vs sampling-distribution spread |

---

# PART 14: INTERVIEW QUESTIONS

## 25. Beginner Interview Questions and Answers

**1. What is P-value?**

P-value is the probability of observing a result at least as extreme as the observed result, assuming the Null Hypothesis is true.

**2. What is Alpha?**

Alpha is the significance level selected before performing a hypothesis test.

**3. What is the difference between P-value and Alpha?**

Alpha is predefined, while P-value is calculated from sample data.

**4. What is a Z-Test?**

A statistical test used to test a population mean or proportion under suitable assumptions.

**5. What is a Z-Score?**

A standardized value that tells us how far an observation or sample statistic is from a reference mean in standard deviation or standard error units.

**6. What is Normal Distribution?**

A continuous, symmetrical, bell-shaped probability distribution.

**7. What is Log-Normal Distribution?**

A distribution in which the logarithm of a positive random variable follows a Normal Distribution.

**8. What is Bernoulli Distribution?**

A discrete probability distribution with one trial and two possible outcomes.

**9. What is Binomial Distribution?**

A discrete probability distribution that calculates the number of successes in a fixed number of independent trials.

**10. What is Power Law?**

A relationship in which probability or frequency is proportional to a power of the value.

**11. What is the Pareto Principle?**

The 80/20 Rule, which describes situations where approximately 80% of results may come from 20% of causes.

**12. What is Central Limit Theorem?**

It states that the sampling distribution of the sample mean becomes approximately normal under suitable conditions as sample size increases.

**13. What is Standard Error?**

Standard Error measures the variability of a sample statistic across repeated samples.

**14. What is Poisson Distribution?**

A discrete distribution used to model the number of events occurring in a fixed interval under specified assumptions.

**15. What is the difference between Bernoulli and Binomial?**

Bernoulli represents one trial. Binomial represents the number of successes across multiple fixed trials.

**16. What is the difference between Binomial and Poisson?**

Binomial counts successes in a fixed number of trials. Poisson counts events in a fixed interval.

---

# PART 15: FINAL LEARNING ROADMAP

## 26. Recommended Learning Sequence

```text
STATISTICS
    |
    v
P-VALUE
    |
    v
HYPOTHESIS TESTING
    |
    v
Z-SCORE
    |
    v
Z-TEST
    |
    v
NORMAL DISTRIBUTION
    |
    v
LOG-NORMAL DISTRIBUTION
    |
    v
PROBABILITY DISTRIBUTIONS
    |
    +---------------------------+
    |             |             |
    v             v             v
BERNOULLI      BINOMIAL       POISSON
    |             |             |
    +-------------+-------------+
                  |
                  v
            POWER LAW
                  |
                  v
          PARETO PRINCIPLE
                  |
                  v
      CENTRAL LIMIT THEOREM
                  |
                  v
       MACHINE LEARNING
```

## 27. Final Study Checklist

- [ ] Understand P-value and Alpha.
- [ ] Understand Null and Alternative Hypotheses.
- [ ] Practice both Z-Test numerical examples.
- [ ] Understand critical Z-values.
- [ ] Understand Normal Distribution.
- [ ] Learn the 68–95–99.7 Rule.
- [ ] Understand Log-Normal Distribution.
- [ ] Understand Bernoulli Distribution.
- [ ] Practice Binomial Distribution numerical problems.
- [ ] Understand Power Law.
- [ ] Understand the Pareto 80/20 Rule.
- [ ] Understand Central Limit Theorem.
- [ ] Practice Standard Error calculations.
- [ ] Understand Poisson Distribution.
- [ ] Practice Python implementations.

---

## 🎯 FINAL TAKEAWAY

| Topic | Main Idea |
|---|---|
| P-value | Evaluates evidence against the Null Hypothesis |
| Z-Test | Tests a statistical claim using a Z-score |
| Normal Distribution | Bell-shaped continuous distribution |
| Log-Normal Distribution | Logarithm follows a normal distribution |
| Bernoulli Distribution | One trial with two outcomes |
| Binomial Distribution | Number of successes in fixed trials |
| Power Law | A few values may dominate the total |
| Pareto Principle | Approximate 80/20 pattern |
| Central Limit Theorem | Sampling distribution of means becomes approximately normal |
| Poisson Distribution | Number of events in a fixed interval |

**Final Advice:** Do not memorize only the formulas. For every topic, understand:

1. What is the concept?
2. Why do we use it?
3. When should we use it?
4. What is the formula?
5. How do we solve a numerical example?
6. How do we implement it using Python?

Understanding these six points will help you build a strong foundation in Statistics and prepare for Machine Learning.