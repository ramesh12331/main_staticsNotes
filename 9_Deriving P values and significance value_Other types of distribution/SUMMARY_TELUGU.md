# 📘 Statistics & Probability Distributions – Complete Summary

**Topics:** P-value, Significance Testing, Z-Test, Normal Distribution, Bernoulli Distribution, Binomial Distribution, Power Law, Central Limit Theorem, Poisson Distribution.

---

# PART 1: P-VALUE & SIGNIFICANCE TESTING

## 1. What is P-value?

P-value అనేది Null Hypothesis (H₀) నిజమని అనుకున్నప్పుడు, మనం observe చేసిన result లేదా దానికంటే extreme result వచ్చే probability.

**Why do we use it?**

- Hypothesis testing లో evidence ను అర్థం చేసుకోవడానికి.
- Null Hypothesis ను reject చేయాలా వద్దా నిర్ణయించడానికి.
- Statistical significance తెలుసుకోవడానికి.

## 2. Important Hypothesis Testing Concepts

| Concept | Meaning |
|---|---|
| H₀ – Null Hypothesis | Starting assumption |
| H₁ – Alternative Hypothesis | Competing statement |
| Alpha (α) | Predefined significance level |
| P-value | Evidence against H₀ |
| Significance | Result is statistically significant when p ≤ α |

### Decision Rule

| Condition | Decision |
|---|---|
| P-value ≤ Alpha | Reject H₀ |
| P-value > Alpha | Fail to Reject H₀ |

**Example:**

- Alpha = 0.05
- P-value = 0.0088

Since 0.0088 is less than 0.05, reject H₀.

**Remember:** P-value అనేది H₀ నిజమయ్యే probability కాదు.

---

## 3. Z-Test – Formula

Z-Test అనేది sample mean మరియు population mean మధ్య difference ను standard error తో పోల్చడానికి ఉపయోగించే statistical test.

### Z-Score Formula

$$
Z=\frac{\bar{x}-\mu}{\sigma/\sqrt{n}}
$$

| Symbol | Meaning |
|---|---|
| x̄ | Sample mean |
| μ | Population mean |
| σ | Population standard deviation |
| n | Sample size |
| Z | Z-score / Test statistic |

### When to Use Z-Test?

- Population standard deviation తెలిసినప్పుడు.
- Sample observations independent గా ఉన్నప్పుడు.
- Population normal గా ఉన్నప్పుడు లేదా sample size తగినంత పెద్దదిగా ఉన్నప్పుడు.

### Z-Test Critical Values

| Test Type | Alpha | Critical Z |
|---|---:|---:|
| Two-tailed | 0.05 | ±1.96 |
| Two-tailed | 0.01 | ±2.576 |
| One-tailed | 0.05 | 1.645 (upper tail) |

---

## 4. Numerical Example 1 – Bangalore Residents' Weight

**Given in PDF:**

- Population mean = 168 pounds
- Population standard deviation = 3.9
- Sample size = 36
- Sample mean = 169.5 pounds
- Alpha = 0.05
- Confidence level = 95%

### Step 1: Hypotheses

$$
H_0:\mu=168
$$

$$
H_1:\mu\neq168
$$

This is a two-tailed test.

### Step 2: Calculate Z-Score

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
Z\approx2.3077
$$

### Step 3: Decision

For a two-tailed test with α = 0.05:

$$
Z_{critical}=\pm1.96
$$

Since:

$$
|2.3077|>1.96
$$

Reject H₀.

### Step 4: P-value

For Z = 2.3077, the approximate two-tailed P-value is:

$$
p\approx0.0210
$$

Since:

$$
0.0210<0.05
$$

**Conclusion:** Reject H₀ at the 5% significance level.

**Important PDF clarification:** The handwritten notes show approximately 0.0088 as the P-value. That value does not match the displayed Z-score of 2.3077. The recalculated two-tailed P-value is approximately 0.0210.

---

## 5. Numerical Example 2 – College Students' Average Age

**Given in PDF:**

- Population mean = 24 years
- Population standard deviation = 1.5
- Sample size = 36
- Sample mean = 25 years
- Alpha = 0.05

### Step 1: Hypotheses

$$
H_0:\mu=24
$$

$$
H_1:\mu\neq24
$$

### Step 2: Calculate Z-Score

$$
Z=\frac{25-24}{1.5/\sqrt{36}}
$$

$$
Z=\frac{1}{1.5/6}
$$

$$
Z=\frac{6}{1.5}=4
$$

### Step 3: Decision

$$
|Z|=4>1.96
$$

Therefore, reject H₀.

The approximate two-tailed P-value is:

$$
p\approx0.000063
$$

**Conclusion:** The sample provides strong statistical evidence that the population mean age differs from 24 years.

---

# PART 2: NORMAL DISTRIBUTION

## 6. What is Normal Distribution?

Normal Distribution అనేది continuous probability distribution. దీని graph bell-shaped curve లాగా ఉంటుంది.

<text> </text>

### Main Characteristics

1. Bell-shaped curve.
2. Symmetrical around the mean.
3. Mean = Median = Mode.
4. Total area under the curve = 1.
5. Both tails extend indefinitely.

### Normal Distribution Formula

$$
f(x)=\frac{1}{\sigma\sqrt{2\pi}}
e^{-\frac{(x-\mu)^2}{2\sigma^2}}
$$

| Symbol | Meaning |
|---|---|
| x | Observation |
| μ | Mean |
| σ | Standard deviation |
| σ² | Variance |
| π | Mathematical constant |

### Empirical Rule

| Range | Approximate Data Coverage |
|---|---:|
| μ ± 1σ | 68% |
| μ ± 2σ | 95% |
| μ ± 3σ | 99.7% |

### Normal vs Skewed Distribution

| Normal Distribution | Skewed Distribution |
|---|---|
| Symmetrical | Asymmetrical |
| Bell-shaped | One tail is longer |
| Mean = Median = Mode | Mean, median and mode may differ |
| Equal tails | Unequal tails |

**Applications:**

- Measurement errors
- Heights and weights (when approximately normal)
- Examination scores (when approximately normal)
- Statistical inference
- Z-tests and confidence intervals

---

# PART 3: BERNOULLI DISTRIBUTION

## 7. What is Bernoulli Distribution?

Bernoulli Distribution అనేది ఒక single trial లో కేవలం రెండు possible outcomes ఉన్నప్పుడు ఉపయోగించే discrete probability distribution.

**Two outcomes:**

- Success = 1
- Failure = 0

### Example: Tossing a Fair Coin

| Outcome | Value | Probability |
|---|---:|---:|
| Head | 1 | 0.5 |
| Tail | 0 | 0.5 |

$$
P(X=1)=p
$$

$$
P(X=0)=1-p=q
$$

Where:

- p = Probability of success
- q = Probability of failure
- p + q = 1

### Bernoulli PMF

$$
P(X=x)=p^x(1-p)^{1-x}
$$

Where x = 0 or 1.

### Example: Unfair Coin

Suppose:

- Probability of Head = 0.3
- Probability of Tail = 0.7

$$
P(H)=0.3
$$

$$
P(T)=1-0.3=0.7
$$

### Mean and Variance

$$
Mean=p
$$

$$
Variance=p(1-p)
$$

### When to Use?

- Single coin toss
- Customer purchases or does not purchase
- User clicks or does not click
- Loan defaults or does not default
- Email is spam or not spam

---

# PART 4: BINOMIAL DISTRIBUTION

## 8. What is Binomial Distribution?

Binomial Distribution అనేది fixed number of independent Bernoulli trials లో success count యొక్క probability distribution.

### Conditions

1. Fixed number of trials (n).
2. Each trial has two outcomes.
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
| n | Number of trials |
| k | Number of successes |
| p | Probability of success |
| 1-p | Probability of failure |
| X | Number of successes |

### Combination Formula

$$
\binom{n}{k}=\frac{n!}{k!(n-k)!}
$$

### Example

A fair coin is tossed 3 times. Find the probability of getting exactly 2 Heads.

Given:

- n = 3
- k = 2
- p = 0.5

$$
P(X=2)=\binom{3}{2}(0.5)^2(0.5)^1
$$

$$
=3\times0.25\times0.5
$$

$$
=0.375
$$

**Answer = 37.5%**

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

### Bernoulli vs Binomial

| Bernoulli | Binomial |
|---|---|
| One trial | Multiple trials |
| Two outcomes | Two outcomes per trial |
| One success/failure result | Counts total successes |
| n = 1 | n can be greater than 1 |
| Example: One coin toss | Example: Ten coin tosses |

### When to Use Binomial Distribution?

- Number of customers who purchase.
- Number of successful sales calls.
- Number of defective products.
- Number of students who pass.
- Number of successful clicks.

---

# PART 5: POWER LAW DISTRIBUTION

## 9. What is Power Law?

Power Law అనేది ఒక quantity యొక్క distribution లో చాలా చిన్న number of items ఎక్కువ contribution చేయడం, మిగతా చాలా items తక్కువ contribution చేయడం వంటి pattern ను వివరించే relationship.

### General Formula

$$
P(X=x)\propto x^{-\alpha}
$$

Where:

- x = Value or size
- α = Power-law exponent
- ∝ = Proportional to

### 80–20 Rule (Pareto Principle)

80–20 Rule ప్రకారం కొన్ని situations లో:

- 80% results come from 20% causes.
- 80% sales come from 20% products.
- 80% company revenue may come from 20% customers.

**These are illustrative patterns, not a universal mathematical law.**

### Examples from PDF

| Situation | Example |
|---|---|
| Wealth distribution | Small percentage of people hold a large share of wealth |
| Company revenue | A small number of products generate much of the sales |
| Sales | A small percentage of customers contribute much of the revenue |
| Team contribution | A small percentage of contributors complete much of the work |

### Power Law vs Normal Distribution

| Power Law | Normal Distribution |
|---|---|
| Heavy tail | Thin tails |
| Extreme values can occur more often | Extreme values are less common |
| Highly unequal distribution possible | Symmetrical distribution |
| 80–20 patterns may occur | Bell-shaped pattern |

### When to Use?

- Wealth and income analysis
- Website traffic analysis
- Popularity of products
- Network analysis
- Sales concentration analysis

**Remember:** Power Law = A small number of items may account for a large share of the total.

---

# PART 6: CENTRAL LIMIT THEOREM (CLT)

## 10. What is Central Limit Theorem?

Central Limit Theorem ప్రకారం, ఒక population నుండి sufficiently large independent random samples తీసుకొని వాటి sample means calculate చేస్తే, ఆ sample means యొక్క distribution approximately normal distribution అవుతుంది, even when the original population is not normal, under suitable conditions.

### Simple Explanation

1. Start with a population.
2. Take a random sample.
3. Calculate its sample mean.
4. Repeat this process many times.
5. Collect all sample means.
6. Their distribution becomes approximately normal under suitable conditions.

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
| σ/√n | Standard error of sample mean |

### Standard Error Formula

$$
SE=\frac{\sigma}{\sqrt{n}}
$$

### Important CLT Concepts

| Concept | Meaning |
|---|---|
| Population | Entire group |
| Sample | Selected subset of population |
| Sample Mean | Average of sample |
| Sampling Distribution | Distribution of a statistic across repeated samples |
| Standard Error | Standard deviation of the sampling distribution |

### Example

Suppose:

- Population mean = 50
- Population standard deviation = 12
- Sample size = 36

Standard Error:

$$
SE=\frac{12}{\sqrt{36}}
$$

$$
SE=\frac{12}{6}=2
$$

The sampling distribution of the sample mean has:

- Mean = 50
- Standard deviation = 2

### Why CLT is Important?

- Helps understand sampling distributions.
- Supports confidence interval calculations.
- Supports hypothesis testing.
- Helps approximate sampling distributions.
- Makes statistical inference possible in many situations.

### When to Use?

- Survey analysis
- Quality control
- Business analytics
- Sampling and estimation
- Machine Learning statistical foundations

**Remember:** CLT = Distribution of sample means becomes approximately normal under suitable conditions.

---

# PART 7: POISSON DISTRIBUTION

## 11. What is Poisson Distribution?

Poisson Distribution అనేది ఒక fixed interval of time, area, distance లేదా space లో జరిగే number of events యొక్క probability తెలుసుకోవడానికి ఉపయోగించే discrete distribution.

### Examples

- Number of calls received per hour.
- Number of website visits per minute.
- Number of customer arrivals per hour.
- Number of errors in a document.
- Number of accidents in a given period.

### Poisson Formula

$$
P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!}
$$

Where:

| Symbol | Meaning |
|---|---|
| X | Number of events |
| k | Exact number of events |
| λ | Average event rate in the interval |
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

### Example

A call center receives an average of 3 calls per minute.

Find the probability of receiving exactly 2 calls in one minute.

Given:

- λ = 3
- k = 2

$$
P(X=2)=\frac{e^{-3}\times3^2}{2!}
$$

$$
P(X=2)=\frac{e^{-3}\times9}{2}
$$

$$
P(X=2)\approx0.2240
$$

**Answer = 22.40%**

### Poisson Distribution Assumptions

1. Events occur independently.
2. Average event rate is constant over the interval.
3. Events occur one at a time in the standard Poisson process.
4. The number of events is counted over a specified interval.

### When to Use?

- Call center traffic
- Website requests
- Customer arrivals
- Equipment failures
- Defect counts
- Error counts

### Applications Mentioned in PDF

- Machine Learning algorithms
- Deep Learning algorithms
- Flask and Django applications
- MongoDB and SQL
- Blockchain systems

These are areas where event-count modeling or Poisson-related ideas may be useful; they are not all direct implementations of the Poisson distribution.

---

# PART 8: DISTRIBUTION COMPARISON

## 12. Complete Distribution Comparison Table

| Distribution | Type | Main Purpose | Example |
|---|---|---|---|
| Bernoulli | Discrete | One trial with two outcomes | One coin toss |
| Binomial | Discrete | Number of successes in fixed trials | Heads in 10 tosses |
| Poisson | Discrete | Number of events in a fixed interval | Calls per hour |
| Normal | Continuous | Bell-shaped data distribution | Heights, measurement errors |
| Power Law | Usually continuous or discrete | Heavy-tailed relationships | Wealth, popularity |

### Bernoulli vs Binomial vs Poisson

| Feature | Bernoulli | Binomial | Poisson |
|---|---|---|---|
| Trials | One | Fixed number | Event-count interval |
| Outcomes | Success / Failure | Success count | Event count |
| Parameters | p | n, p | λ |
| Mean | p | np | λ |
| Variance | p(1-p) | np(1-p) | λ |
| Example | One coin toss | 10 coin tosses | Calls per hour |

### Normal vs Power Law

| Feature | Normal | Power Law |
|---|---|---|
| Shape | Bell-shaped | Heavy-tailed |
| Symmetry | Symmetrical | Often highly skewed |
| Extreme values | Relatively rare | Can be more common |
| Example | Measurement errors | Wealth distribution |

---

# PART 9: PYTHON IMPLEMENTATION

## 13. Bernoulli Distribution

```python
from scipy.stats import bernoulli
import matplotlib.pyplot as plt

p = 0.3

x = [0, 1]
probabilities = bernoulli.pmf(x, p)

plt.bar(x, probabilities)
plt.xticks([0, 1], ["Failure", "Success"])
plt.xlabel("Outcome")
plt.ylabel("Probability")
plt.title("Bernoulli Distribution")
plt.show()
```

## 14. Binomial Distribution

```python
from scipy.stats import binom
import matplotlib.pyplot as plt

n = 10
p = 0.5

x = range(n + 1)
probabilities = binom.pmf(x, n, p)

plt.bar(x, probabilities)
plt.xlabel("Number of Successes")
plt.ylabel("Probability")
plt.title("Binomial Distribution")
plt.show()
```

## 15. Poisson Distribution

```python
from scipy.stats import poisson
import matplotlib.pyplot as plt

lam = 3

x = range(0, 11)
probabilities = poisson.pmf(x, lam)

plt.bar(x, probabilities)
plt.xlabel("Number of Events")
plt.ylabel("Probability")
plt.title("Poisson Distribution")
plt.show()
```

## 16. Normal Distribution

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import norm

mean = 50
std = 10

x = np.linspace(mean - 4*std, mean + 4*std, 100)

y = norm.pdf(x, mean, std)

plt.plot(x, y)
plt.xlabel("Values")
plt.ylabel("Probability Density")
plt.title("Normal Distribution")
plt.show()
```

## 17. Z-Test using SciPy

```python
from scipy.stats import norm

population_mean = 168
population_std = 3.9
sample_mean = 169.5
sample_size = 36

alpha = 0.05

z_score = (
    (sample_mean - population_mean)
    / (population_std / sample_size**0.5)
)

p_value = 2 * norm.sf(abs(z_score))

print("Z Score:", z_score)
print("P Value:", p_value)

if p_value <= alpha:
    print("Reject H0")
else:
    print("Fail to Reject H0")
```

---

# PART 10: QUICK REVISION TABLE

## 18. One-Line Memory Tricks

| Concept | Remember This |
|---|---|
| P-value | Evidence against H₀ |
| Alpha | Pre-decided significance threshold |
| Z-Test | Compare sample mean with population mean using known σ |
| Normal Distribution | Bell-shaped curve |
| Bernoulli | One trial, two outcomes |
| Binomial | Fixed trials, count successes |
| Power Law | Few items may dominate the total |
| CLT | Sample means become approximately normal |
| Poisson | Count events in a fixed interval |

## 19. Formula Cheat Sheet

| Topic | Formula |
|---|---|
| Z-Score | $Z=\frac{\bar{x}-\mu}{\sigma/\sqrt{n}}$ |
| Normal Distribution | $f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ |
| Bernoulli PMF | $P(X=x)=p^x(1-p)^{1-x}$ |
| Bernoulli Mean | $p$ |
| Bernoulli Variance | $p(1-p)$ |
| Binomial PMF | $P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$ |
| Binomial Mean | $np$ |
| Binomial Variance | $np(1-p)$ |
| Power Law | $P(X=x)\propto x^{-\alpha}$ |
| CLT | $\bar{X}\approx N(\mu,\sigma^2/n)$ |
| Standard Error | $\frac{\sigma}{\sqrt{n}}$ |
| Poisson PMF | $P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!}$ |
| Poisson Mean | $\lambda$ |
| Poisson Variance | $\lambda$ |

---

# PART 11: INTERVIEW QUESTIONS

## 20. Important Questions and Answers

**1. What is P-value?**

P-value is the probability of observing a result at least as extreme as the observed result, assuming the null hypothesis is true.

**2. What is Alpha?**

Alpha is the predefined significance level used to make a statistical decision.

**3. What is the difference between P-value and Alpha?**

Alpha is selected before testing. P-value is calculated from sample data.

**4. What is a Z-Test?**

A statistical test used to test a population mean or proportion under suitable assumptions, often when population standard deviation is known for a mean test.

**5. What is Normal Distribution?**

A continuous, symmetrical, bell-shaped probability distribution.

**6. What is Bernoulli Distribution?**

A discrete distribution representing one trial with two possible outcomes.

**7. What is Binomial Distribution?**

A discrete distribution representing the number of successes in a fixed number of independent Bernoulli trials.

**8. What is Power Law?**

A relationship where the frequency or probability of a quantity follows a power of its size, often producing a heavy tail.

**9. What is Central Limit Theorem?**

The sampling distribution of the sample mean approaches a normal distribution under suitable conditions as sample size increases.

**10. What is Poisson Distribution?**

A discrete probability distribution used to model the number of events in a fixed interval under specified assumptions.

**11. Difference between Bernoulli and Binomial?**

Bernoulli models one trial. Binomial models the number of successes across multiple fixed trials.

**12. Difference between Binomial and Poisson?**

Binomial counts successes in a fixed number of trials. Poisson counts events in a fixed interval.

---

# PART 12: FINAL LEARNING FLOW

## 21. Recommended Study Order

```text
STATISTICS & PROBABILITY
          |
          v
    NORMAL DISTRIBUTION
          |
          v
       Z-SCORE
          |
          v
      Z-TEST
          |
          v
   HYPOTHESIS TESTING
          |
          v
       P-VALUE
          |
          v
   SIGNIFICANCE LEVEL
          |
          v
  PROBABILITY DISTRIBUTIONS
          |
     +----+-----+----------------+
     |          |                |
     v          v                v
 BERNOULLI   BINOMIAL          POISSON
     |          |                |
     +----------+----------------+
                |
                v
         POWER LAW
                |
                v
  CENTRAL LIMIT THEOREM
                |
                v
       MACHINE LEARNING
```

---

## 🎯 Final Takeaway

- **P-value:** Helps evaluate evidence against a null hypothesis.
- **Z-Test:** Tests a statistical claim using a Z-score under suitable assumptions.
- **Normal Distribution:** Describes a symmetrical, bell-shaped distribution.
- **Bernoulli:** One trial with two outcomes.
- **Binomial:** Counts successes across fixed independent trials.
- **Power Law:** Describes heavy-tailed relationships where a few values can dominate.
- **CLT:** Explains why sample means often become approximately normally distributed.
- **Poisson:** Models event counts over a fixed interval.

**My Revision Advice:** For every distribution, remember these five things:

1. What is it?
2. What type of data does it handle?
3. What is its formula?
4. When should we use it?
5. What is one real-world example?

If you understand these five points for every topic, you can connect Statistics to Machine Learning much more easily.