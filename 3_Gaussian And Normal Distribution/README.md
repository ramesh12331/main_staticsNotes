# 📊 Statistics for Machine Learning — README

> **Source:** `distribution.pdf` — 11 handwritten pages  
> **Purpose:** Beginner-friendly revision notes organized according to the PDF.  
> **Note:** Bernoulli Distribution and Central Limit Theorem (CLT) are listed in the PDF, but their explanations and formulas are not provided. They are marked for separate study.

---

# 📚 Topics Covered

1. Measures of Central Tendency
   - Mean
   - Median
   - Mode
2. Measures of Dispersion
   - Variance
   - Standard Deviation
3. Percentiles and Quartiles
4. Five-Number Summary
5. Interquartile Range (IQR) and Outliers
6. Box Plot
7. Distributions
   - Gaussian / Normal Distribution
   - Standard Normal Distribution
   - Z-Score
   - Standardization vs Normalization
   - Skewed Distribution
   - Log-Normal Distribution
   - Bernoulli Distribution (listed only)
8. Central Limit Theorem (listed only)

---

# 🧭 1. Statistics Learning Map

```text
              STATISTICS FOR ML
                      |
       +--------------+--------------+
       |              |              |
   CENTRAL         DISPERSION     DISTRIBUTIONS
  TENDENCY
       |              |              |
   +---+---+      +---+---+      +---+----------+
   |   |   |      |       |      |              |
 Mean Med Mode Variance  SD    Normal        Skewed
                                  |
                         +--------+--------+
                         |        |        |
                    Standard   Z-Score  Log-Normal
                     Normal
                         |
                  Standardization
                         |
                    Normalization

       PERCENTILES & QUARTILES
                  |
          FIVE-NUMBER SUMMARY
                  |
                 IQR
                  |
               OUTLIERS
                  |
               BOX PLOT
```

## 🔗 How the concepts connect

```text
Raw Dataset
    |
    +----> Mean / Median / Mode
    |
    +----> Variance / Standard Deviation
    |
    +----> Percentiles / Quartiles
                  |
             Five Numbers
                  |
                 IQR
                  |
            Outlier Fences
                  |
               Box Plot

Mean + Standard Deviation
          |
        Z-Score
          |
    Standardization

Minimum + Maximum
          |
    Normalization
```

---

# 2. Measures of Central Tendency

Central tendency describes the **central or typical position** of a dataset.

Three important measures:

| Measure | Meaning |
|---|---|
| Mean | Average of all values |
| Median | Middle value after sorting |
| Mode | Most frequently occurring value |

## 2.1 Mean

Mean is the sum of all values divided by the number of values.

### Population Mean

$$
\mu = \frac{\sum_{i=1}^{N}x_i}{N}
$$

- $\mu$ = Population mean
- $x_i$ = Each data value
- $N$ = Population size

### Sample Mean

$$
\bar{x} = \frac{\sum_{i=1}^{n}x_i}{n}
$$

- $\bar{x}$ = Sample mean
- $n$ = Sample size

### Example

Dataset:

```text
X = {1, 2, 2, 3, 4, 5, 6, 7, 8, 9}
```

$$
Mean = \frac{1+2+2+3+4+5+6+7+8+9}{10}
$$

$$
Mean = \frac{47}{10}=4.7
$$

<text>**Remember:** Mean uses every value. Unusually large or small values can affect it.</text>

### Simple diagram

```text
Dataset:
1   2   2   3   4   5   6   7   8   9
|---|---|---|---|---|---|---|---|---|

             Mean = 4.7
```

## 2.2 Median

Median is the middle value after arranging the data in ascending order.

### Odd number of values

Example:

```text
1, 2, 2, 3, 4, 5, 100
```

There are 7 values.

The middle value is the 4th value.

$$
Median=3
$$

```text
1   2   2   [3]   4   5   100
             |
          Median
```

### Even number of values

Example:

```text
1, 2, 2, 3, 4, 5
```

Take the average of the two middle values.

$$
Median=\frac{2+3}{2}=2.5
$$

```text
1   2   [2   3]   4   5
          |
   Two middle values
```

### Mean vs Median with an outlier

```text
Without extreme value:
1, 2, 2, 3, 4, 5, 6

With extreme value:
1, 2, 2, 3, 4, 5, 100
```

An extreme value such as 100 can pull the mean upward, while the median remains at the center of the ordered data.

## 2.3 Mode

Mode is the value that occurs most frequently.

Example:

```text
1, 2, 3, 3, 3, 4, 5, 6
```

The number 3 occurs most frequently.

$$
Mode=3
$$

```text
Value:      1   2   3   4   5   6
Frequency:  1   1   3   1   1   1
                    |
                Highest
```

Mode is useful for categorical variables, where an average or median may not make sense.

## 2.4 Which measure should you use?

| Situation | Measure |
|---|---|
| Numerical data without strong outlier concern | Mean |
| Continuous values with outliers | Median |
| Categorical variables | Mode |
| Missing or unusual values in EDA | Consider median rather than relying only on mean |

### 🧠 Memory Trick

- Mean = Average
- Median = Middle
- Mode = Most frequent

---

# 3. Measures of Dispersion

Dispersion describes **how spread out the data is**.

Two datasets can have the same mean but different spreads.

The PDF covers:

1. Variance
2. Standard Deviation

## 3.1 Variance

Variance measures the average squared distance of values from the mean.

### Population Variance

$$
\sigma^2 =
\frac{\sum_{i=1}^{N}(x_i-\mu)^2}{N}
$$

### Sample Variance

$$
s^2 =
\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}
$$

| Symbol | Meaning |
|---|---|
| $\sigma^2$ | Population variance |
| $s^2$ | Sample variance |
| $\mu$ | Population mean |
| $\bar{x}$ | Sample mean |
| $N$ | Population size |
| $n$ | Sample size |

### Important Difference

```text
Population Variance
        |
     Divide by N

Sample Variance
        |
    Divide by n - 1
```

### Steps to Calculate Variance

```text
             DATASET
                |
                v
          Find the Mean
                |
                v
       Calculate Deviations
          (x - Mean)
                |
                v
       Square the Deviations
         (x - Mean)²
                |
                v
       Add Squared Deviations
                |
                v
          Divide by N
        or Sample n - 1
                |
                v
             VARIANCE
```

### Example from the PDF

Given:

- Mean ≈ 2.83
- Sum of squared deviations ≈ 10.84
- Sample size = 6

$$
s^2=\frac{10.84}{6-1}
$$

$$
s^2=\frac{10.84}{5}=2.168
$$

Sample variance = **2.168**

## 3.2 Standard Deviation

Standard deviation is the square root of variance.

### Population Standard Deviation

$$
\sigma=\sqrt{\sigma^2}
$$

### Sample Standard Deviation

$$
s=\sqrt{s^2}
$$

Using the previous example:

$$
s=\sqrt{2.168}
$$

$$
s\approx1.472
$$

### Interpretation

| Standard Deviation | Meaning |
|---|---|
| Lower SD | Values are generally closer to the mean |
| Higher SD | Values are more spread out |

**Important:**
- Variance is expressed in squared units.
- Standard deviation is expressed in the same unit as the original data.

### Variance to Standard Deviation

```text
       VARIANCE
           |
           v
      Square Root
           |
           v
  STANDARD DEVIATION
```

### 🧠 Memory Trick

**Variance = Squared spread**

**Standard Deviation = Square root of variance**

---

# 4. Percentiles and Quartiles

A percentile indicates the position of a value relative to the rest of the dataset.

The pth percentile is a value below which approximately p% of the observations lie.

Example:

```text
90th Percentile
       |
       v
Approximately 90% of observations
lie at or below that value.
```

## 4.1 Percentile Rank

The PDF gives this formula:

$$
PR =
\frac{\text{Number of values below }x}{n}
\times100
$$

### Example

Given:

- Total observations = 20
- Values below selected value = 17

$$
PR=\frac{17}{20}\times100
$$

$$
PR=85
$$

Percentile rank = **85**

## 4.2 Finding a Value at a Percentile

The PDF shows this position formula:

$$
Index=\frac{p}{100}\times(n+1)
$$

Where:

- $p$ = Requested percentile
- $n$ = Number of observations

### Example

Find the index of the 25th percentile when n = 20.

$$
Index=\frac{25}{100}\times(20+1)
$$

$$
Index=0.25\times21=5.25
$$

The index is 5.25, between the 5th and 6th ordered observations.

The PDF does not explain an interpolation rule beyond this index calculation.

## 4.3 Quartiles

Quartiles divide ordered data into four parts.

| Quartile | Meaning | Percentile |
|---|---|---:|
| Q1 | First Quartile | 25th |
| Q2 | Second Quartile / Median | 50th |
| Q3 | Third Quartile | 75th |

### Quartile Diagram

```text
Ordered Dataset

|---------|---------|---------|---------|
0%       25%       50%       75%      100%
           |         |         |
           Q1        Q2        Q3

          25%       25%       25%       25%
```

### 🧠 Memory Trick

**Q1 = 25%**

**Q2 = 50%**

**Q3 = 75%**

---

# 5. Five-Number Summary

The five-number summary describes a dataset using five values.

1. Minimum — smallest value
2. Q1 — first quartile
3. Median — middle value
4. Q3 — third quartile
5. Maximum — largest value

### Example from the PDF

$$
Minimum=1
$$

$$
Q1=3
$$

$$
Median=5
$$

$$
Q3=7
$$

$$
Maximum=9
$$

### Simple Diagram

```text
Minimum       Q1       Median       Q3       Maximum
   |-----------|---------|----------|-----------|
   1           3         5          7           9
```

### 🧠 Memory Trick

**Min → Q1 → Median → Q3 → Max**

---

# 6. Interquartile Range (IQR) and Outliers

## 6.1 Interquartile Range

IQR measures the spread of the middle 50% of the data.

$$
IQR=Q3-Q1
$$

### Example

Given:

- Q1 = 3
- Q3 = 7

$$
IQR=7-3=4
$$

IQR = **4**

### Diagram

```text
Minimum       Q1       Median       Q3       Maximum
   |-----------[=========|===========]-----------|
               <--------- IQR -------->
                    Middle 50%
```

## 6.2 Lower and Upper Fences

The PDF uses the 1.5 × IQR rule to identify potential outliers.

### Lower Fence

$$
Lower\ Fence=Q1-1.5(IQR)
$$

### Upper Fence

$$
Upper\ Fence=Q3+1.5(IQR)
$$

### Example

Given:

- Q1 = 3
- Q3 = 7
- IQR = 4

Lower fence:

$$
3-1.5(4)=-3
$$

Upper fence:

$$
7+1.5(4)=13
$$

```text
Lower Fence                         Upper Fence
    -3                                   13
     |-----------------------------------|
     |            Normal Range           |
```

Values below -3 or above 13 are flagged as potential outliers by this rule.

**Important:** A potential outlier is not necessarily an error.

## 6.3 Box Plot

A box plot visually represents the five-number summary and helps identify possible outliers.

Main parts:

- Box extends from Q1 to Q3.
- Line inside the box marks the median.
- Box length represents IQR.
- Whiskers show the non-outlier range according to the plotting convention.
- Separate points beyond the whiskers may represent outliers.

### Simple Box Plot Diagram

```text
       Outlier
          *
          |
    |-----[=======|=======]-----|
    |      Q1   Median    Q3    |
  Whisker                 Whisker

    <--------- IQR --------->
```

### Q-Q Plot

The PDF also introduces the Q-Q plot as a way to compare distributions.

```text
Distribution A
      |
      |        *
      |      *
      |    *
      |  *
      |*
      +---------------- Distribution B
```

### 🧠 Memory Trick

**IQR = Q3 − Q1 = Middle 50% spread**

**Outlier fences = 1.5 × IQR**

---

# 7. Distributions

A distribution describes how data values are spread or shaped.

The PDF covers or names:

- Gaussian / Normal Distribution
- Standard Normal Distribution
- Z-Score
- Standardization
- Normalization
- Skewed Distribution
- Log-Normal Distribution
- Bernoulli Distribution (listed only)

## 7.1 Gaussian / Normal Distribution

A Gaussian distribution is a bell-shaped, symmetric distribution.

Key points:

- The curve is centered around the mean.
- Mean, median, and mode coincide at the center.
- The PDF shows the empirical rule: 68%, 95%, and 99.7%.

### Normal Distribution Diagram

```text
                    Mean
                     |
                     v
                   .---.
                .-'     '-.
              .'           '.
             /               \
            /                 \
___________/___________________\___________
```

### Empirical Rule

| Distance from Mean | Approximate Observations |
|---|---:|
| Within 1 Standard Deviation | 68% |
| Within 2 Standard Deviations | 95% |
| Within 3 Standard Deviations | 99.7% |

### 68–95–99.7 Rule

```text
                 Mean
                  |
          68% within 1 SD
       95% within 2 SD
     99.7% within 3 SD

          -3σ  -2σ  -1σ   μ   +1σ  +2σ  +3σ
           |----|----|----|----|----|----|
```

### 🧠 Memory Trick

**Normal Distribution = Bell-shaped + Symmetric**

**68 – 95 – 99.7**

## 7.2 Standard Normal Distribution

A standard normal distribution is a normal distribution with:

$$
\mu=0
$$

$$
\sigma=1
$$

Where:

- Mean = 0
- Standard deviation = 1

### Diagram

```text
                 Mean = 0
                    |
                    v
                  .---.
               .-'     '-.
             .'           '.
____________/_______________\____________
       -3    -2   -1   0   +1   +2   +3

              SD = 1
```

## 7.3 Z-Score

A Z-score tells how many standard deviations a value is above or below the mean.

### Formula

$$
Z=\frac{x-\mu}{\sigma}
$$

Where:

- $x$ = Observed value
- $\mu$ = Mean
- $\sigma$ = Standard deviation

### Example from the PDF

Given:

- x = 1
- Mean = 3
- Standard deviation = 1

$$
Z=\frac{1-3}{1}
$$

$$
Z=-2
$$

Interpretation:

The value is **2 standard deviations below the mean**.

### Z-Score Position Diagram

```text
       -2σ       -1σ        μ        +1σ       +2σ
--------|---------|---------|---------|---------|--------
       Z=-2      Z=-1      Z=0      Z=+1      Z=+2
```

### Z-Score Interpretation

| Z-Score | Meaning |
|---|---|
| Negative | Below the mean |
| Zero | Equal to the mean |
| Positive | Above the mean |
| -2 | Two standard deviations below the mean |
| +2 | Two standard deviations above the mean |

### 🧠 Memory Trick

**Z-Score = Distance from Mean ÷ Standard Deviation**

---

# 8. Standardization vs Normalization

The PDF compares standardization and normalization as scaling methods used in machine-learning workflows.

## 8.1 Standardization

Standardization transforms values using the mean and standard deviation.

### Formula

$$
z=\frac{x-\mu}{\sigma}
$$

After standardization, the transformed data has:

- Mean approximately 0
- Standard deviation approximately 1

The PDF illustrates comparing measurements such as age, weight, and salary that use different units or scales.

### Diagram

```text
Original Values
      |
      v
Subtract Mean
      |
      v
Divide by Standard Deviation
      |
      v
Standardized Values
      |
      v
Mean ≈ 0
SD ≈ 1
```

## 8.2 Normalization (Min-Max Scaling)

Normalization rescales values to a fixed range, shown in the PDF as 0 to 1.

### Formula

$$
X_{norm}=
\frac{X-X_{min}}{X_{max}-X_{min}}
$$

Where:

- $X$ = Original value
- $X_{min}$ = Minimum value
- $X_{max}$ = Maximum value

### Example from the PDF

Given:

- Minimum = 1
- Maximum = 8
- Original value = 2

$$
X_{norm}=\frac{2-1}{8-1}
$$

$$
X_{norm}=\frac{1}{7}
$$

$$
X_{norm}\approx0.1429
$$

### Diagram

```text
Original Range                 Normalized Range

     1 ---------------- 8          0 ----------- 1
     |                  |          |             |
   Minimum           Maximum     Minimum       Maximum

              Value 2
                 |
                 v
              0.1429
```

The PDF also connects normalization with image pixel values and CNNs.

## 8.3 Comparison

| Standardization | Normalization |
|---|---|
| Uses mean and standard deviation | Uses minimum and maximum |
| Formula: (x - mean) / SD | Formula: (x - min) / (max - min) |
| Centers values around 0 | Maps values to a chosen range |
| Output is not restricted to 0–1 | Output is between 0 and 1 for values within the fitted min-max range |

### Simple Comparison Diagram

```text
             SCALING METHODS
                    |
          +---------+---------+
          |                   |
          v                   v
   STANDARDIZATION       NORMALIZATION
          |                   |
    Mean and SD           Min and Max
          |                   |
          v                   v
      Mean ≈ 0             Range 0–1
```

### 🧠 Memory Trick

- Standardization → Mean + Standard Deviation
- Normalization → Minimum + Maximum

---

# 9. Skewed Distribution

The PDF shows a skewed curve alongside a normal curve.

- Normal distribution is symmetric and bell-shaped.
- Skewed distribution is asymmetric, with a longer tail on one side.

### Normal vs Skewed Diagram

```text
NORMAL DISTRIBUTION

             /\
           /    \
         /        \
________/__________\________


SKEWED DISTRIBUTION

       /\
      /  \
     /    \________________
____/______________________
```

The PDF does not provide a detailed treatment of positive skew, negative skew, or their formulas, so they are not expanded here.

---

# 10. Log-Normal Distribution

The PDF illustrates log-normal distribution as a right-skewed distribution.

It connects the log-normal distribution to the Gaussian distribution through a logarithmic transformation.

### Formula

$$
Y=\ln(X)
$$

If Y follows a Gaussian (normal) distribution, then X follows a log-normal distribution.

### Inverse Relationship

$$
X=\exp(Y)=e^Y
$$

### Simple Diagram

```text
Original Variable X
        |
        v
 Natural Logarithm
       ln(X)
        |
        v
 Transformed Variable Y
        |
        v
 Normal Distribution
```

### Log-Normal Shape

```text
       /\
      /  \
     /    \
____/      \________________
```

**Remember:**

- Log-normal data is often right-skewed.
- Taking ln(X) connects it to a normal distribution when the log-normal assumption holds.

---

# 11. Bernoulli Distribution

**Bernoulli Distribution** appears in the distribution checklist in the PDF.

The supplied pages do not include its definition, formula, graph, or worked example.

Therefore, it is marked as a topic to study separately and is not expanded here.

---

# 12. Central Limit Theorem (CLT)

**Central Limit Theorem** appears in the opening topic checklist on page 1.

The remaining pages do not provide its explanation, formula, diagram, or example.

Therefore, it is marked as a topic to study separately and is not expanded here.

---

# ⚡ 13. Quick Revision Sheet

| Concept | One-Line Meaning / Formula |
|---|---|
| Mean | Average = Sum of values ÷ Number of values |
| Median | Middle value after sorting |
| Mode | Most frequent value |
| Population Variance | $\sum(x_i-\mu)^2/N$ |
| Sample Variance | $\sum(x_i-\bar{x})^2/(n-1)$ |
| Standard Deviation | Square root of variance |
| Percentile | Position of a value relative to the dataset |
| Percentile Rank | Values below x ÷ n × 100 |
| Quartiles | Q1 = 25%, Q2 = 50%, Q3 = 75% |
| Five-Number Summary | Min, Q1, Median, Q3, Max |
| IQR | Q3 − Q1 |
| Lower Fence | Q1 − 1.5 × IQR |
| Upper Fence | Q3 + 1.5 × IQR |
| Normal Distribution | Symmetric bell-shaped distribution |
| Empirical Rule | 68% – 95% – 99.7% |
| Standard Normal | Mean = 0, SD = 1 |
| Z-Score | (x − Mean) ÷ SD |
| Standardization | Uses mean and standard deviation |
| Normalization | Uses minimum and maximum |
| Log-Normal | If ln(X) is normal, X is log-normal |

---

# 🧠 14. Memory Tricks

| Topic | Easy Trick |
|---|---|
| Mean | Average |
| Median | Middle |
| Mode | Most frequent |
| Dispersion | How spread out is the data? |
| Variance | Squared spread |
| Standard Deviation | Square root of variance |
| Quartiles | 25 – 50 – 75 |
| Five-Number Summary | Min – Q1 – Median – Q3 – Max |
| IQR | Q3 − Q1 |
| Outlier Fences | 1.5 × IQR |
| Normal Curve | 68 – 95 – 99.7 |
| Standard Normal | Mean 0, SD 1 |
| Z-Score | Standard deviations from the mean |
| Standardization | Mean + SD |
| Normalization | Min + Max |
| Log-Normal | Natural logarithm ln(X) |

---

# 📝 15. Suggested Revision Order

1. Understand Mean, Median, and Mode.
2. Practice population and sample variance.
3. Calculate standard deviation from variance.
4. Practice percentile rank and percentile index.
5. Understand quartiles.
6. Learn the five-number summary.
7. Calculate IQR and outlier fences.
8. Understand box plots.
9. Learn the normal distribution and empirical rule.
10. Practice Z-score calculations.
11. Compare standardization and normalization.
12. Understand skewed and log-normal distributions.
13. Study Bernoulli Distribution separately.
14. Study Central Limit Theorem separately.

---

# 🎮 16. Icon-Based Quick Revision

| Icon | Concept | Quick Action |
|---|---|---|
| 🎯 | Mean, Median, Mode | Find the center |
| 📏 | Variance, SD | Measure the spread |
| 📊 | Percentiles, Quartiles | Find the position |
| 📦 | Five-Number Summary | Summarize the dataset |
| 🚨 | IQR, Outliers | Identify unusual values |
| 🔔 | Distributions | Understand data shape |
| 📐 | Z-Score | Measure distance from mean |
| ⚖️ | Scaling | Put features on comparable scales |
| 🔄 | Log-Normal | Understand log transformation |
| 🧠 | CLT, Bernoulli | Study separately |

### One-Minute Concept Path

```text
🎯 CENTER
   |
   v
📏 SPREAD
   |
   v
📊 POSITION
   |
   v
📦 FIVE NUMBERS
   |
   v
🚨 OUTLIERS
   |
   v
🔔 DISTRIBUTION SHAPE
   |
   v
📐 Z-SCORE
   |
   v
⚖️ SCALING
```

---

# ✅ 17. Source Coverage Checklist

- [x] Mean
- [x] Median
- [x] Mode
- [x] Population and sample mean
- [x] Population and sample variance
- [x] Standard deviation
- [x] Percentiles
- [x] Percentile rank
- [x] Quartiles
- [x] Five-number summary
- [x] IQR
- [x] Outlier fences
- [x] Box plot
- [x] Q-Q plot introduction
- [x] Gaussian / Normal distribution
- [x] 68–95–99.7 empirical rule
- [x] Standard normal distribution
- [x] Z-score
- [x] Standardization
- [x] Normalization
- [x] Skewed distribution
- [x] Log-normal distribution
- [ ] Bernoulli Distribution — listed only in PDF
- [ ] Central Limit Theorem — listed only in PDF

---

## 🎯 Final Study Reminder

**Understand the concept → Learn the formula → Follow the diagram → Solve a small numerical example → Revise using memory tricks.**