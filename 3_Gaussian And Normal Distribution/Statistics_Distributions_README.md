# Statistics for Machine Learning — README

> **Source:** `distribution.pdf` (11 handwritten pages)  
> **Purpose:** Organized study notes based on the PDF, keeping its topics, terminology, examples, and sequence.  
> **Scope note:** The PDF lists **Central Limit Theorem** in its opening checklist but does not explain it in the remaining pages. **Bernoulli Distribution** is also named, but no explanation or formula is provided. They are marked as listed topics rather than expanded with outside material.

---

## 📚 Topics Covered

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
   - Log-Normal Distribution
   - Skewed Distribution
   - Bernoulli Distribution (listed in source)
8. Central Limit Theorem (listed in source)

---

## 🧭 Visual Topic Navigation

Use these icons as quick revision cues:

| Icon | Topic | Quick action |
|---|---|---|
| 🎯 | Central tendency | Find the center |
| 📏 | Dispersion | Measure the spread |
| 📊 | Percentiles & quartiles | Locate a position |
| 📦 | Five-number summary | Summarize the dataset |
| 🚨 | IQR & outliers | Flag unusual values |
| 🔔 | Distributions | Recognize the data shape |
| 📐 | Z-score | Measure distance from mean |
| ⚖️ | Scaling | Put features on comparable scales |
| 🔄 | Log-normal | Apply the log relationship |
| 🧠 | CLT / Bernoulli | Review the listed topics |

### 🗺️ Statistics learning map

```mermaid
flowchart TD
    A["📚 Statistics for ML"] --> B["🎯 Central Tendency"]
    A --> C["📏 Dispersion"]
    A --> D["📊 Position & Quartiles"]
    A --> E["🔔 Distributions"]
    B --> B1["Mean"]
    B --> B2["Median"]
    B --> B3["Mode"]
    C --> C1["Variance"]
    C --> C2["Standard Deviation"]
    D --> D1["Percentiles"]
    D --> D2["Five-number summary"]
    D2 --> D3["IQR & Outliers"]
    D3 --> D4["Box Plot"]
    E --> E1["Normal / Gaussian"]
    E --> E2["Standard Normal & Z-score"]
    E --> E3["Standardization / Normalization"]
    E --> E4["Skewed & Log-normal"]
    E --> E5["Bernoulli*"]
    A --> F["🧠 Central Limit Theorem*"]
```

<sub>*Bernoulli Distribution and Central Limit Theorem are listed in the PDF, but their explanations are not included in its pages.</sub>

### 🔀 How the concepts connect

```mermaid
flowchart LR
    A["Raw dataset"] --> B["Mean / Median / Mode"]
    A --> C["Variance / Standard deviation"]
    A --> D["Quartiles"]
    D --> E["IQR"]
    E --> F["Outlier fences"]
    D --> G["Box plot"]
    B --> H["Z-score"]
    C --> H
    H --> I["Standardized values"]
    A --> J["Min-Max scaling"]
```

---

# 1. Measures of Central Tendency

Central tendency describes the **central or typical position** of a dataset. The three measures in the PDF are:

- **Mean** — average of the values.
- **Median** — middle value after sorting.
- **Mode** — most frequently occurring value.

## 1.1 Mean

The mean is the sum of all values divided by the number of values.

### Population mean

\[
\mu = \frac{\sum_{i=1}^{N} x_i}{N}
\]

- \(\mu\) = population mean
- \(x_i\) = each data value
- \(N\) = population size

### Sample mean

\[
\bar{x} = \frac{\sum_{i=1}^{n} x_i}{n}
\]

- \(\bar{x}\) = sample mean
- \(n\) = sample size

### Example from the notes

Dataset:

\[
X = \{1,2,2,3,4,5,6,7,8,9\}
\]

\[
\bar{x} = \frac{1+2+2+3+4+5+6+7+8+9}{10}
       = \frac{47}{10}
       = 4.7
\]

**Remember:** Mean uses every value, so unusually large or small values (outliers) can affect it.

## 1.2 Median

The median is the middle value after arranging the data in ascending order.

**Odd number of values:** choose the single middle value.

Example:

\[
\{1,2,2,3,4,5,100\}
\]

There are 7 values, so the 4th value is the median:

\[
\text{Median}=3
\]

**Even number of values:** take the average of the two middle values.

Example:

\[
\{1,2,2,3,4,5\}
\]

\[
\text{Median}=\frac{2+3}{2}=2.5
\]

The notes also show that an extreme value such as 100 can pull the mean upward while the median remains at the center of the ordered data.

## 1.3 Mode

The mode is the value that occurs most frequently.

Example:

\[
\{1,2,3,3,3,4,5,6\}
\]

\[
\text{Mode}=3
\]

**Use the mode:** it is useful for categorical variables, where an average or median may not make sense.

## 1.4 Which measure should you use?

| Situation | Measure highlighted in the notes |
|---|---|
| Numerical data without a strong outlier concern | Mean |
| Continuous values with outliers | Median |
| Categorical variable | Mode |
| Missing values / unusual values in exploratory data analysis | Consider the median rather than relying only on the mean |

### 🖼️ Center of the data — visual cue

```text
Mean   → average of every value
Median → middle after sorting
Mode   → value appearing most often
```

**Quick memory trick:**  
**Mean = Average · Median = Middle · Mode = Most frequent**

---

# 2. Measures of Dispersion

Dispersion describes **how spread out the data is**. Two datasets can have the same mean but different spreads.

The PDF covers:

1. Variance
2. Standard deviation

## 2.1 Variance

Variance measures the average squared distance of values from the mean.

### Population variance

\[
\sigma^2 = \frac{\sum_{i=1}^{N}(x_i-\mu)^2}{N}
\]

### Sample variance

\[
s^2 = \frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}
\]

- \(\sigma^2\) = population variance
- \(s^2\) = sample variance
- \(\mu\) = population mean
- \(\bar{x}\) = sample mean
- \(N\) = population size
- \(n\) = sample size

**Important difference:**
- Population variance divides by \(N\).
- Sample variance divides by \(n-1\).

### Calculation structure shown in the PDF

For each value:

1. Find the mean.
2. Calculate \(x_i-\bar{x}\).
3. Square the difference: \((x_i-\bar{x})^2\).
4. Add all squared differences.
5. Divide by \(N\) for population variance or \(n-1\) for sample variance.

The handwritten example uses a dataset with mean approximately \(2.83\), a sum of squared deviations of approximately \(10.84\), and \(n=6\). Therefore, its sample variance is:

\[
s^2 = \frac{10.84}{6-1} = 2.168
\]

## 2.2 Standard Deviation

Standard deviation is the square root of variance.

### Population standard deviation

\[
\sigma = \sqrt{\sigma^2}
\]

### Sample standard deviation

\[
s = \sqrt{s^2}
\]

Using the sample variance in the example:

\[
s = \sqrt{2.168} \approx 1.472
\]

**Interpretation:**
- Lower standard deviation → values are generally closer to the mean.
- Higher standard deviation → values are more spread out.

Standard deviation is expressed in the **same unit as the original data**, while variance is expressed in squared units.

### 📐 Spread relationship

```mermaid
flowchart TD
    A["Find the mean"] --> B["Find each value's deviation"]
    B --> C["Square deviations"]
    C --> D["Average squared deviations"]
    D --> E["Variance"]
    E --> F["Take square root"]
    F --> G["Standard deviation"]
```

**Quick memory trick:**  
**Variance = squared spread · Standard deviation = square root of variance**

---

# 3. Percentiles and Quartiles

A percentile indicates the position of a value relative to the rest of the dataset.

**Definition:** The \(p\)th percentile is a value below which approximately \(p\%\) of the observations lie.

Example: the 90th percentile is a value at or below which approximately 90% of the observations lie.

## 3.1 Percentile rank

The PDF gives this percentile-rank calculation:

\[
\text{Percentile Rank of }x =
\frac{\text{Number of values below }x}{n}\times100
\]

Example structure from the notes:

- Number of observations: \(n=20\)
- Number of values below the selected value: 17

\[
\text{Percentile Rank}=\frac{17}{20}\times100=85
\]

So the selected value has an **85th percentile rank** under this formula.

## 3.2 Finding a value at a percentile

The notes show the position formula:

\[
\text{Index}=\frac{p}{100}\times(n+1)
\]

where:
- \(p\) = requested percentile
- \(n\) = number of observations

Example shown for the 25th percentile with \(n=20\):

\[
\text{Index}=\frac{25}{100}\times(20+1)=5.25
\]

The index is 5.25, between the 5th and 6th ordered observations. The PDF does not explain an interpolation rule beyond this index calculation.

## 3.3 Quartiles

Quartiles divide ordered data into four parts.

| Quartile | Meaning | Percentile |
|---|---|---:|
| Q1 | First quartile | 25th |
| Q2 | Second quartile / Median | 50th |
| Q3 | Third quartile | 75th |

**Remember:** Q1 = 25%, Q2 = 50%, Q3 = 75%.

---

# 4. Five-Number Summary

The five-number summary describes a dataset using five values:

1. **Minimum** — smallest value
2. **Q1** — first quartile
3. **Median (Q2)** — middle value
4. **Q3** — third quartile
5. **Maximum** — largest value

Example from the PDF:

\[
\text{Minimum}=1,\quad Q1=3,\quad
\text{Median}=5,\quad Q3=7,\quad
\text{Maximum}=9
\]

These five values provide a compact view of the center and spread of a dataset.

---

# 5. Interquartile Range (IQR) and Outliers

## 5.1 Interquartile Range

IQR measures the spread of the middle 50% of the data.

\[
IQR=Q3-Q1
\]

Using the five-number-summary example:

\[
IQR=7-3=4
\]

## 5.2 Lower and upper fences

The PDF uses the 1.5 × IQR rule to identify possible outliers.

\[
\text{Lower Fence}=Q1-1.5(IQR)
\]

\[
\text{Upper Fence}=Q3+1.5(IQR)
\]

For \(Q1=3\), \(Q3=7\), and \(IQR=4\):

\[
\text{Lower Fence}=3-1.5(4)=-3
\]

\[
\text{Upper Fence}=7+1.5(4)=13
\]

Values below -3 or above 13 are flagged as potential outliers by this rule.

**Important:** A fence is a cutoff for flagging potential outliers; it does not mean every flagged value is necessarily an error.

## 5.3 Box Plot

A box plot visually represents the five-number summary and helps identify possible outliers.

- The box extends from Q1 to Q3.
- The line inside the box marks the median.
- The box length represents the IQR.
- Whiskers show the non-outlier range according to the plotting convention.
- Separate points beyond the whiskers may represent outliers.

### 📦 Quartile and IQR diagram

```text
Minimum       Q1          Median          Q3        Maximum
   |-----------[============|=============]-----------|
               <----------- IQR --------->
                         middle 50%
```

**Quick memory trick:**  
**IQR = Q3 − Q1 = middle 50% spread.**

---

# 6. Distributions

A distribution describes how data values are spread or shaped.

The PDF names these distribution topics:
- Gaussian / Normal Distribution
- Standard Normal Distribution
- Z-Score
- Log-Normal Distribution
- Bernoulli Distribution

It also illustrates a skewed curve.

## 6.1 Gaussian / Normal Distribution

A Gaussian distribution is shown as a bell-shaped, symmetric curve.

Key points in the notes:

- The curve is centered around the mean.
- The mean, median, and mode coincide at the center for an ideal normal distribution.
- The empirical rule is shown:

| Distance from the mean | Approximate share of observations |
|---|---:|
| Within 1 standard deviation | 68% |
| Within 2 standard deviations | 95% |
| Within 3 standard deviations | 99.7% |

This is commonly remembered as the **68–95–99.7 rule**.

The PDF also illustrates a Gaussian curve using a bell-curve diagram.

## 6.2 Standard Normal Distribution

The standard normal distribution is a normal distribution with:

\[
\mu=0,\qquad \sigma=1
\]

The PDF illustrates transforming a normal distribution to a standard normal distribution so values can be expressed in standard-deviation units from the mean.

## 6.3 Z-Score

A Z-score tells how many standard deviations a value is above or below the mean.

\[
Z=\frac{x-\mu}{\sigma}
\]

- \(x\) = observed value
- \(\mu\) = mean
- \(\sigma\) = standard deviation

Example from the PDF:

\[
x=1,\quad \mu=3,\quad \sigma=1
\]

\[
Z=\frac{1-3}{1}=-2
\]

Interpretation: the value is **2 standard deviations below the mean**.

### 📍 Z-score position guide

```text
       -2σ       -1σ        μ        +1σ       +2σ
--------|---------|---------|---------|---------|--------
       Z=-2      Z=-1      Z=0      Z=+1      Z=+2
```

- Negative Z-score → below the mean.
- Zero Z-score → equal to the mean.
- Positive Z-score → above the mean.

**Quick memory trick:**  
**Z-score = distance from mean ÷ standard deviation.**

---

# 7. Standardization vs Normalization

The PDF compares standardization and normalization and connects scaling with machine-learning workflows.

## 7.1 Standardization

Standardization transforms values using the mean and standard deviation.

\[
z=\frac{x-\mu}{\sigma}
\]

After standardization, the transformed data has mean approximately 0 and standard deviation approximately 1 when the same data and corresponding standard-deviation convention are used.

The PDF illustrates comparing measurements such as age, weight, and salary that use different units or scales.

## 7.2 Normalization (Min-Max Scaling)

Normalization rescales values to a fixed range, shown in the PDF as 0 to 1.

\[
X_{\text{norm}}=
\frac{X-X_{\min}}{X_{\max}-X_{\min}}
\]

- \(X\) = original value
- \(X_{\min}\) = minimum value
- \(X_{\max}\) = maximum value

### Example from the notes

For values ranging from 1 to 8, normalize the value 2:

\[
X_{\text{norm}}=\frac{2-1}{8-1}
=\frac{1}{7}\approx0.1429
\]

The PDF also illustrates min-max scaling as mapping values into a 0-to-1 range.

## 7.3 Comparison

| Standardization | Normalization |
|---|---|
| Uses mean and standard deviation | Uses minimum and maximum |
| Formula: \((x-\mu)/\sigma\) | Formula: \((x-x_{\min})/(x_{\max}-x_{\min})\) |
| Centers values around 0 | Maps values to a chosen range, shown as 0 to 1 |
| Output is not restricted to 0–1 | Output is between 0 and 1 for values within the fitted min-max range |

The PDF associates normalization with examples such as image pixel values and convolutional neural networks (CNNs). It also shows standardization and normalization as preprocessing/scaling ideas in an ML context.

### ⚖️ Scaling visual comparison

```mermaid
flowchart TD
    A["Original feature values"] --> B["Which scaling method?"]
    B --> C["Standardization"]
    B --> D["Min-Max normalization"]
    C --> E["Subtract mean, divide by standard deviation"]
    D --> F["Subtract minimum, divide by range"]
    E --> G["Centered around 0"]
    F --> H["Scaled to 0–1"]
```

**Quick memory trick:**  
**Standardization → mean and standard deviation. Normalization → min and max.**

---

# 8. Skewed Distribution

The PDF shows a skewed curve alongside the normal curve.

- A normal distribution is illustrated as symmetric and bell-shaped.
- A skewed distribution is asymmetric, with a longer tail on one side.

The notes do not provide a detailed treatment of positive skew, negative skew, or their formulas; those are not expanded here.

---

# 9. Log-Normal Distribution

The PDF illustrates a log-normal distribution as a right-skewed distribution and connects it to the Gaussian distribution through a logarithmic transformation.

If:

\[
Y=\ln(X)
\]

and \(Y\) follows a Gaussian (normal) distribution, then \(X\) follows a log-normal distribution.

The inverse relationship is:

\[
X=\exp(Y)=e^Y
\]

The notes show that taking the natural logarithm of a log-normal variable produces a normal-distribution-shaped variable.

**Remember:**
- Log-normal data → often right-skewed.
- Apply \(\ln(X)\) → the transformed values can follow a normal distribution when the log-normal assumption holds.

---

# 10. Bernoulli Distribution

**Bernoulli Distribution** appears in the distribution checklist in the PDF. The supplied pages do not include its definition, formula, graph, or worked example, so no additional explanation is added here.

---

# 11. Central Limit Theorem (CLT)

**Central Limit Theorem** appears in the opening topic checklist on page 1. The remaining pages do not provide its explanation, formula, diagram, or example. It is therefore recorded as a topic to study separately, not expanded in this source-based README.

---

# ⚡ Quick Revision Sheet

| Concept | One-line meaning / formula |
|---|---|
| Mean | Average = sum of values ÷ number of values |
| Median | Middle value after sorting |
| Mode | Most frequent value |
| Population variance | \(\sum(x_i-\mu)^2/N\) |
| Sample variance | \(\sum(x_i-\bar{x})^2/(n-1)\) |
| Standard deviation | Square root of variance |
| Percentile | Position of a value relative to the dataset |
| Percentile rank (PDF formula) | Values below \(x\) ÷ \(n\) × 100 |
| Quartiles | Q1 = 25%, Q2 = 50%, Q3 = 75% |
| Five-number summary | Minimum, Q1, Median, Q3, Maximum |
| IQR | Q3 − Q1 |
| Lower fence | Q1 − 1.5 × IQR |
| Upper fence | Q3 + 1.5 × IQR |
| Normal distribution | Symmetric bell-shaped distribution |
| Empirical rule | 68% – 95% – 99.7% |
| Standard normal | Mean = 0, standard deviation = 1 |
| Z-score | (x − mean) ÷ standard deviation |
| Standardization | Uses mean and standard deviation |
| Min-max normalization | (x − min) ÷ (max − min) |
| Log-normal relationship | If ln(X) is normal, X is log-normal |

---

# 🧠 Memory Tricks

- **Mean – Median – Mode:** Average – Middle – Most frequent.
- **Dispersion:** asks, “How spread out is the data?”
- **Variance → Standard deviation:** square → square root.
- **Quartiles:** 25 – 50 – 75.
- **Five-number summary:** Min – Q1 – Median – Q3 – Max.
- **IQR:** Q3 minus Q1.
- **Outlier fences:** 1.5 × IQR below Q1 and above Q3.
- **Normal curve:** 68 – 95 – 99.7.
- **Standard normal:** 0 mean, 1 standard deviation.
- **Z-score:** how many standard deviations from the mean?
- **Standardization:** mean + standard deviation.
- **Normalization:** minimum + maximum.
- **Log-normal:** take natural log to connect it to a normal distribution.

---

# 📝 Suggested Revision Order

1. Learn Mean, Median, and Mode with small datasets.
2. Practice population and sample variance.
3. Calculate standard deviation from variance.
4. Practice percentile rank and percentile index.
5. Learn quartiles and the five-number summary.
6. Calculate IQR and outlier fences.
7. Read and interpret a box plot.
8. Understand the normal curve and 68–95–99.7 rule.
9. Practice Z-score calculations.
10. Compare standardization and min-max normalization.
11. Review skewed and log-normal distribution.
12. Mark Bernoulli Distribution and CLT for a separate lesson because the PDF only lists these topics.

---

## 🎮 Icon-Based Quick Revision

Use the icons as memory triggers while revising:

- 🎯 **Center:** Mean, Median, Mode
- 📏 **Spread:** Variance, Standard Deviation
- 📊 **Position:** Percentile, Quartile, Rank
- 📦 **Summary:** Minimum, Q1, Median, Q3, Maximum
- 🚨 **Outliers:** IQR and 1.5 × IQR fences
- 🔔 **Shape:** Normal, skewed, log-normal
- 📐 **Distance:** Z-score
- ⚖️ **Scaling:** Standardization vs normalization
- 🧠 **Further topics listed in source:** CLT and Bernoulli

### 🧩 One-minute concept path

```mermaid
flowchart LR
    A["🎯 Center"] --> B["📏 Spread"]
    B --> C["📊 Position"]
    C --> D["📦 Five numbers"]
    D --> E["🚨 Outliers"]
    E --> F["🔔 Distribution shape"]
    F --> G["📐 Z-score"]
    G --> H["⚖️ Scaling"]
```

---

## 📌 Source Coverage Checklist

- [x] Mean, Median, Mode
- [x] Population and sample mean notation
- [x] Variance and standard deviation
- [x] Percentiles and quartiles
- [x] Five-number summary
- [x] IQR, fences, and outliers
- [x] Box plot
- [x] Gaussian / normal distribution and empirical rule
- [x] Standard normal distribution
- [x] Z-score
- [x] Standardization and normalization
- [x] Skewed distribution
- [x] Log-normal distribution
- [ ] Bernoulli Distribution — listed only in the PDF
- [ ] Central Limit Theorem — listed only in the PDF

**Study reminder:** Understand the meaning first, then memorize the formula, and finally solve a small numerical example.
