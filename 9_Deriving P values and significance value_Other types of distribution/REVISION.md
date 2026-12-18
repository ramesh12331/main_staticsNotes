# 📘 Statistics & Probability Distributions – Final Summary

**Study Material:** `1(4).pdf` + `21(1).pdf`

## 1. Complete Topic Summary

| No. | Topic | Simple Definition | Why Do We Use It? |
|---:|---|---|---|
| 1 | P-value | Measures how extreme the observed result is, assuming H₀ is true. | To evaluate evidence against H₀. |
| 2 | Hypothesis Testing | A method of testing a claim using sample data. | To make statistical decisions. |
| 3 | Alpha (α) | Predefined significance level. | To set the threshold for rejecting H₀. |
| 4 | Z-Score | Measures distance from the mean in standard deviation units. | To standardize values. |
| 5 | Z-Test | Statistical test using a Z-statistic. | To test population means or proportions under suitable assumptions. |
| 6 | Normal Distribution | A symmetrical, bell-shaped continuous distribution. | To model continuous data. |
| 7 | Log-Normal Distribution | A distribution whose logarithm follows a normal distribution. | To model positive, right-skewed data. |
| 8 | Bernoulli Distribution | One trial with two possible outcomes. | To model success or failure. |
| 9 | Binomial Distribution | Counts successes in a fixed number of independent trials. | To calculate success probabilities. |
| 10 | Power Law | Describes relationships with heavy-tailed behavior. | To understand highly unequal distributions. |
| 11 | Pareto Principle | The approximate 80/20 rule. | To identify major contributors to results. |
| 12 | Central Limit Theorem | Explains the approximate normality of sample means. | To understand sampling distributions. |
| 13 | Standard Error | Measures variability of a sample statistic across samples. | To understand sampling uncertainty. |
| 14 | Poisson Distribution | Counts events in a fixed interval. | To calculate event-count probabilities. |

---

## 2. Important Formula Summary

| No. | Topic | Formula |
|---:|---|---|
| 1 | Z-Score | $Z=\frac{\bar{x}-\mu}{\sigma/\sqrt{n}}$ |
| 2 | Standard Error | $SE=\frac{\sigma}{\sqrt{n}}$ |
| 3 | Normal Distribution | $f(x)=\frac{1}{\sigma\sqrt{2\pi}}e^{-\frac{(x-\mu)^2}{2\sigma^2}}$ |
| 4 | Bernoulli PMF | $P(X=x)=p^x(1-p)^{1-x}$ |
| 5 | Bernoulli Mean | $p$ |
| 6 | Bernoulli Variance | $p(1-p)$ |
| 7 | Binomial PMF | $P(X=k)=\binom{n}{k}p^k(1-p)^{n-k}$ |
| 8 | Binomial Mean | $np$ |
| 9 | Binomial Variance | $np(1-p)$ |
| 10 | Power Law | $P(X=x)\propto x^{-\alpha}$ |
| 11 | Central Limit Theorem | $\bar{X}\approx N(\mu,\frac{\sigma^2}{n})$ |
| 12 | Poisson PMF | $P(X=k)=\frac{e^{-\lambda}\lambda^k}{k!}$ |
| 13 | Poisson Mean | $\lambda$ |
| 14 | Poisson Variance | $\lambda$ |
| 15 | Log-Normal | $\ln(X)\sim N(\mu,\sigma^2)$ |

---

## 3. Distribution Comparison Table

| Feature | Bernoulli | Binomial | Poisson | Normal | Log-Normal |
|---|---|---|---|---|---|
| Type | Discrete | Discrete | Discrete | Continuous | Continuous |
| Purpose | One trial | Count successes | Count events | Model continuous values | Model positive skewed values |
| Parameters | p | n, p | λ | μ, σ | μ, σ of log(X) |
| Possible Values | 0, 1 | 0 to n | 0, 1, 2, ... | Real numbers | Positive values |
| Mean | p | np | λ | μ | Depends on μ and σ |
| Variance | p(1-p) | np(1-p) | λ | σ² | Depends on μ and σ |
| Example | Coin toss | Heads in 10 tosses | Calls per hour | Heights | Income-like data |

---

## 4. P-value and Hypothesis Testing Summary

| Concept | Meaning | Example |
|---|---|---|
| H₀ | Null Hypothesis | Population mean = 168 |
| H₁ | Alternative Hypothesis | Population mean ≠ 168 |
| Alpha | Predefined significance level | 0.05 |
| P-value | Evidence against H₀ | 0.021 |
| Reject H₀ | P-value ≤ Alpha | Statistically significant |
| Fail to Reject H₀ | P-value > Alpha | Insufficient evidence against H₀ |

### Decision Rule

| Condition | Decision |
|---|---|
| P-value ≤ 0.05 | Reject H₀ |
| P-value > 0.05 | Fail to Reject H₀ |

**Remember:**
- Alpha is decided before the test.
- P-value is calculated from the sample data.
- P-value is not the probability that H₀ is true.

---

## 5. Z-Test Quick Revision

| Item | Example 1 | Example 2 |
|---|---:|---:|
| Population Mean | 168 | 24 |
| Population Standard Deviation | 3.9 | 1.5 |
| Sample Mean | 169.5 | 25 |
| Sample Size | 36 | 36 |
| Alpha | 0.05 | 0.05 |
| Z-Score | 2.3077 | 4 |
| Critical Values | ±1.96 | ±1.96 |
| Decision | Reject H₀ | Reject H₀ |

**Z-Test Formula:**

$$
Z=\frac{\bar{x}-\mu}{\sigma/\sqrt{n}}
$$

Both examples are two-tailed tests.

---

## 6. Normal Distribution – 68–95–99.7 Rule

| Range | Approximate Data Coverage |
|---|---:|
| Mean ± 1 Standard Deviation | 68% |
| Mean ± 2 Standard Deviations | 95% |
| Mean ± 3 Standard Deviations | 99.7% |

### Normal vs Log-Normal

| Normal Distribution | Log-Normal Distribution |
|---|---|
| Symmetrical | Right-skewed |
| Bell-shaped | Long right tail |
| Can have negative values | Positive values only |
| Mean = Median = Mode | Mean, median and mode generally differ |

---

## 7. Bernoulli vs Binomial vs Poisson

| Feature | Bernoulli | Binomial | Poisson |
|---|---|---|---|
| Number of Trials | One | Fixed number | Event-count interval |
| Main Idea | Success or failure | Count successes | Count events |
| Parameters | p | n, p | λ |
| Example | One coin toss | 10 coin tosses | Calls per hour |
| Mean | p | np | λ |
| Variance | p(1-p) | np(1-p) | λ |

---

## 8. Power Law and Pareto Principle

| Concept | Meaning | Example |
|---|---|---|
| Power Law | A few values can dominate a large share of the total. | Popularity of websites |
| Pareto Principle | Approximate 80/20 relationship. | 80% of sales from 20% of products |
| Heavy Tail | Extreme values can occur more often than in a normal distribution. | Wealth distribution |
| Power-Law Formula | $P(X=x)\propto x^{-\alpha}$ | Heavy-tailed data |

**Important:** The 80/20 rule is an approximate observation, not a universal mathematical rule.

---

## 9. Central Limit Theorem – Quick Summary

| Concept | Meaning |
|---|---|
| Population | Entire group of data |
| Sample | Selected part of population |
| Sample Mean | Average of sample observations |
| Sampling Distribution | Distribution of a statistic across repeated samples |
| Central Limit Theorem | Sample means become approximately normally distributed under suitable conditions |
| Standard Error | Standard deviation of the sampling distribution |

### Formula

$$
SE=\frac{\sigma}{\sqrt{n}}
$$

### Example

| Parameter | Value |
|---|---:|
| Population Mean | 50 |
| Population Standard Deviation | 12 |
| Sample Size | 36 |
| Standard Error | 2 |

---

## 10. When Should We Use Each Distribution?

| Situation | Distribution |
|---|---|
| One coin toss | Bernoulli |
| Number of Heads in 10 tosses | Binomial |
| Number of calls per hour | Poisson |
| Heights of people (approximately normal data) | Normal |
| Positive right-skewed data | Log-Normal |
| Wealth or popularity concentration | Power Law |
| Distribution of repeated sample means | Central Limit Theorem |

---

## 11. Python Library Summary

| Library | Function | Purpose |
|---|---|---|
| NumPy | `np.mean()` | Calculate mean |
| NumPy | `np.std()` | Calculate standard deviation |
| SciPy | `norm.pdf()` | Normal probability density |
| SciPy | `norm.cdf()` | Normal cumulative probability |
| SciPy | `norm.sf()` | Normal survival probability |
| SciPy | `bernoulli.pmf()` | Bernoulli probability |
| SciPy | `binom.pmf()` | Binomial probability |
| SciPy | `poisson.pmf()` | Poisson probability |
| SciPy | `lognorm.pdf()` | Log-normal probability density |
| Matplotlib | `plt.plot()` | Plot continuous distributions |
| Matplotlib | `plt.bar()` | Plot discrete distributions |

**Installation:**

```bash
pip install numpy pandas scipy matplotlib seaborn
```

---

## 12. One-Line Memory Tricks

| Topic | Easy Way to Remember |
|---|---|
| P-value | Evidence against H₀ |
| Alpha | Pre-decided threshold |
| Z-Score | Distance from mean in standard error units |
| Z-Test | Test a claim using a Z-statistic |
| Normal | Bell-shaped distribution |
| Log-Normal | Logarithm follows normal distribution |
| Bernoulli | One trial, two outcomes |
| Binomial | Fixed trials, count successes |
| Power Law | Few values may dominate |
| Pareto | Approximate 80/20 rule |
| CLT | Sample means become approximately normal |
| Standard Error | Variation of sample statistics |
| Poisson | Events in a fixed interval |

---

## 13. Final Interview Revision Table

| Interview Question | Short Answer |
|---|---|
| What is P-value? | Probability of an observed or more extreme result, assuming H₀ is true. |
| What is Alpha? | Predefined significance level. |
| What is a Z-Test? | A statistical test using a Z-statistic. |
| What is a Z-Score? | Standardized distance from a reference mean. |
| What is Normal Distribution? | Symmetrical, bell-shaped continuous distribution. |
| What is Log-Normal Distribution? | A distribution whose logarithm is normal. |
| What is Bernoulli Distribution? | One trial with two possible outcomes. |
| What is Binomial Distribution? | Number of successes in fixed independent trials. |
| What is Power Law? | A heavy-tailed relationship following a power function. |
| What is Pareto Principle? | Approximate 80/20 rule. |
| What is CLT? | Sampling distribution of means becomes approximately normal under suitable conditions. |
| What is Standard Error? | Standard deviation of a sampling distribution. |
| What is Poisson Distribution? | Number of events in a fixed interval. |

---

## 14. Final Learning Flow

```text
                 STATISTICS
                     |
                     v
          HYPOTHESIS TESTING
                     |
             +-------+-------+
             |               |
             v               v
          P-VALUE          Z-TEST
                             |
                             v
                     NORMAL DISTRIBUTION
                             |
                             v
                      LOG-NORMAL
                             |
                             v
                  PROBABILITY DISTRIBUTIONS
                             |
             +---------------+---------------+
             |               |               |
             v               v               v
         BERNOULLI         BINOMIAL         POISSON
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

---

## 🎯 Final Takeaway

| Topic Group | What You Must Remember |
|---|---|
| Statistical Testing | P-value, Alpha, H₀, H₁, Z-Test |
| Continuous Distributions | Normal and Log-Normal |
| Discrete Distributions | Bernoulli, Binomial and Poisson |
| Heavy-Tailed Patterns | Power Law and Pareto Principle |
| Sampling Theory | Central Limit Theorem and Standard Error |

**Beginner Revision Strategy:** For every concept, learn its definition, purpose, formula, conditions, and one real-world example. Then practise the numerical problems and Python implementation.

This table summary covers the main concepts from both PDFs in a quick revision format.