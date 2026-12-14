# **📘 Statistics for Machine Learning – Complete README**

Source-based notes · Original PDF: 11 pages · Organized in the same topic order

This README follows your handwritten PDF. It includes the original concepts, formulas, numerical examples, graph sketches and revision tricks. No unrelated topics are added.

## **📚 1. Topics Covered**

| No. | Topic                            |
| --- | -------------------------------- |
| 01  | Measures of Central Tendency     |
| 02  | Mean, Median and Mode            |
| 03  | Measures of Dispersion           |
| 04  | Variance                         |
| 05  | Standard Deviation               |
| 06  | Percentiles and Quartiles        |
| 07  | Five Number Summary              |
| 08  | IQR and Outliers                 |
| 09  | Box Plot                         |
| 10  | Distributions                    |
| 11  | Gaussian / Normal Distribution   |
| 12  | Standard Normal Distribution     |
| 13  | Z-Score                          |
| 14  | Standardization vs Normalization |
| 15  | Log-Normal Distribution          |
| 16  | Skewed Distribution              |
| 17  | Bernoulli Distribution           |
| 18  | Central Limit Theorem            |

*Note: Bernoulli Distribution and Central Limit Theorem appear in the PDF checklist, but their explanations are not present in the supplied pages.*

# **01. 🎯 Measures of Central Tendency**

Central tendency means finding the central position of a dataset.

Three methods:

1. Mean
2. Median
3. Mode

### **Graph – Central Position**

```
             Bell Curve
                  /\
                /    \
              /        \
            /            \
__________/_______|________\_________
                  |
            Mean / Median / Mode
```

## **1.1 Mean**

Mean is the average of all values.

**Population Mean**

\\[ \mu = \frac{\sum\_{i=1}^{N}x_i}{N} \\]

**Sample Mean**

\\[ \bar{x} = \frac{\sum\_{i=1}^{n}x_i}{n} \\]

- N = Population size
- n = Sample size
- μ = Population mean
- x̄ = Sample mean

**Example from the PDF**

\\[ X=\\{1,1,2,2,3,4,5,6,7,8\\} \\]

\\[ \bar{x}=\frac{1+1+2+2+3+4+5+6+7+8}{10} \\]

\\[ =\frac{39}{10}=3.9 \\]

## **1.2 Median**

Median is the middle value after arranging data in ascending order.

**Odd observations**

\\[ Median=\text{Middle value} \\]

Example:

```
1, 2, 2, 3, 4, 5, 100
          ↑
        Median
```

Median = 3

**Even observations**

\\[ Median=\frac{\text{Two middle values}}{2} \\]

Example:

```
1, 2, 2, 3, 4, 5
       |  |
       2  3
```

\\[ Median=\frac{2+3}{2}=2.5 \\]

### **Mean vs Median with Outliers**

```
Normal data:       1, 2, 2, 3, 4, 5
With outlier:      1, 2, 2, 3, 4, 100
```

The outlier pulls the mean upward, while the median is less affected.

## **1.3 Mode**

Mode is the value with the highest frequency.

Example:

```
1, 2, 3, 3, 3, 4, 5, 6
       ↑
      Mode
```

Mode = 3

**Use in EDA and Feature Engineering**

| Situation                       | Method                                 |
| ------------------------------- | -------------------------------------- |
| Continuous numerical values     | Mean                                   |
| Continuous values with outliers | Median                                 |
| Categorical variables           | Mode                                   |
| Missing values                  | Consider the distribution and outliers |

🧠 Remember: Mean = Average · Median = Middle · Mode = Most frequent

# **02. 📏 Measures of Dispersion**

Dispersion means how much data is spread out.

The PDF covers:

1. Variance
2. Standard Deviation

### **Graph – Data Spread**

```
Narrow Spread          Wide Spread

     /\                 ______
    /  \              /        \
   /    \            /          \
__/______\__       _/____________\_
```

- Narrow curve → values concentrated.
- Wide curve → values spread out.

## **2.1 Variance**

Variance measures the average squared distance from the mean.

**Population Variance**

\\[ \sigma^2 = \frac{\sum\_{i=1}^{N}(x_i-\mu)^2}{N} \\]

**Sample Variance**

\\[ s^2 = \frac{\sum\_{i=1}^{n}(x_i-\bar{x})^2}{n-1} \\]

### **Population vs Sample**

| Population             | Sample              |
| ---------------------- | ------------------- |
| Uses N                 | Uses n − 1          |
| Uses population mean μ | Uses sample mean x̄ |
| σ²                     | s²                  |

### **Example from PDF**

Dataset:

\\[ X=\\{1,2,2,3,4,5\\} \\]

Mean:

\\[ \bar{x}=\frac{17}{6}\approx2.83 \\]

Sum of squared deviations:

\\[ \sum(x_i-\bar{x})^2\approx10.84 \\]

Sample variance:

\\[ s^2=\frac{10.84}{6-1} \\]

\\[ \boxed{s^2=2.168} \\]

## **2.2 Standard Deviation**

Standard deviation is the square root of variance.

\\[ \sigma=\sqrt{\sigma^2} \\]

\\[ s=\sqrt{s^2} \\]

Example:

\\[ s=\sqrt{2.168} \\]

\\[ \boxed{s\approx1.472} \\]

### **Variance vs Standard Deviation**

| Variance       | Standard Deviation  |
| -------------- | ------------------- |
| Squared spread | Actual spread scale |
| Square units   | Original units      |
| σ² or s²       | σ or s              |

🧠 Remember: Variance = Squared spread · Standard deviation = Square root of variance.

# **03. 📊 Percentiles and Quartiles**

Percentile tells us the relative position of a value in a dataset.

Examples:

- 25th percentile
- 50th percentile
- 75th percentile
- 90th percentile
- 99th percentile

## **3.1 Percentile Rank**

Formula shown in the PDF:

\\[ Percentile\ Rank = \frac{\text{Number of values below }x}{n}\times100 \\]

Example:

- Total observations = 20
- Values below selected value = 17

\\[ =\frac{17}{20}\times100 \\]

\\[ \boxed{85\\%} \\]

## **3.2 Finding Percentile Value**

Formula shown in the PDF:

\\[ Index=\frac{P}{100}\times(n+1) \\]

Example: Find the index of the 25th percentile.

\\[ =\frac{25}{100}\times(20+1) \\]

\\[ =5.25 \\]

The index is between the 5th and 6th observations.

## **3.3 Quartiles**

| Quartile | Meaning                  | Percentage |
| -------- | ------------------------ | ---------- |
| Q1       | First Quartile           | 25%        |
| Q2       | Second Quartile / Median | 50%        |
| Q3       | Third Quartile           | 75%        |

```
0%          25%          50%          75%         100%
|------------|------------|------------|------------|
             Q1           Q2           Q3
```

🧠 Remember: Q1 = 25 · Q2 = 50 · Q3 = 75.

# **04. 📦 Five Number Summary**

Five Number Summary consists of:

1. Minimum
2. First Quartile (Q1)
3. Median (Q2)
4. Third Quartile (Q3)
5. Maximum

Example from PDF:

| Measure | Value |
| ------- | ----- |
| Minimum | 1     |
| Q1      | 3     |
| Median  | 5     |
| Q3      | 7     |
| Maximum | 9     |

### **Visual Diagram**

```
Minimum       Q1       Median       Q3       Maximum
   |----------[==========|==========]----------|
              <-------- IQR -------->
```

# **05. 🚨 IQR and Outliers**

IQR means Interquartile Range.

It measures the spread of the middle 50% of the dataset.

## **5.1 IQR Formula**

\\[ IQR=Q3-Q1 \\]

Example:

\\[ IQR=7-3 \\]

\\[ \boxed{IQR=4} \\]

## **5.2 Outlier Detection**

The PDF uses the 1.5 × IQR method.

**Lower Fence**

\\[ LF=Q1-1.5(IQR) \\]

**Upper Fence**

\\[ UF=Q3+1.5(IQR) \\]

Example:

\\[ Q1=3,\quad Q3=7,\quad IQR=4 \\]

Lower Fence:

\\[ =3-1.5(4) \\]

\\[ \boxed{-3} \\]

Upper Fence:

\\[ =7+1.5(4) \\]

\\[ \boxed{13} \\]

```
       Lower Fence                   Upper Fence
           -3                            13
            |----------------------------|
         Potential normal range

Below -3 or above 13 = Potential outlier
```

# **06. 📦 Box Plot**

Box plot is used to visualize:

- Minimum
- Q1
- Median
- Q3
- Maximum
- Outliers

### **Graph – Box Plot (PDF page 7)**

```
                 Box Plot

  Min       Q1      Median      Q3       Max       Outlier
   |---------|========|=========|---------|           *
             <---------->
                  IQR
```

### **How to Read**

| Component | Meaning               |
| --------- | --------------------- |
| Minimum   | Lowest plotted value  |
| Q1        | 25th percentile       |
| Median    | 50th percentile       |
| Q3        | 75th percentile       |
| Maximum   | Highest plotted value |
| Outlier   | Unusual observation   |

### **Q-Q Plot**

The PDF also introduces a Q-Q plot.

```
Observed
Quantiles
   |
   |                  *
   |              *
   |           *
   |        *
   |     *
   |  *
   |________________________
       Theoretical Quantiles
```

The PDF shows a Q-Q plot as a distribution comparison diagram, without a numerical worked example.

# **07. 🔔 Distributions**

Distribution topics listed in the PDF:

1. Gaussian / Normal Distribution
2. Standard Normal Distribution
3. Z-Score
4. Log-Normal Distribution
5. Bernoulli Distribution

## **7.1 Gaussian / Normal Distribution**

A Gaussian distribution is a bell-shaped curve.

### **Graph from PDF concept**

```
                  Frequency
                      |
                      |          /\
                      |        /    \
                      |      /        \
                      |    /            \
______________________|______________________ 
                      |
                    Mean
```

### **Empirical Rule**

The PDF gives the empirical rule:

| Standard deviation | Approximate data |
| ------------------ | ---------------- |
| μ ± 1σ             | 68%              |
| μ ± 2σ             | 95.4%            |
| μ ± 3σ             | 99.7%            |

### **Graph – 68-95-99.7 Rule**

```
                 Normal Curve

                      /\
                   .-'  '-.
                .-'        '-.
_____________.-'______|______'-._____________
             -3σ -2σ -1σ μ +1σ +2σ +3σ

               68% = ±1σ
             95.4% = ±2σ
            99.7% = ±3σ
```

## **7.2 Standard Normal Distribution**

A standard normal distribution has:

\\[ \mu=0 \\]

\\[ \sigma=1 \\]

### **PDF Diagram**

```
Original Normal Distribution

             /\
           /    \
_________/___|____\_________
             μ = 3


Standard Normal Distribution

             /\
           /    \
_________/___|____\_________
             μ = 0

             σ = 1
```

# **08. 📐 Z-Score**

Z-score measures how many standard deviations a value is away from the mean.

Formula:

\\[ Z=\frac{x-\mu}{\sigma} \\]

Where:

- x = Observation
- μ = Mean
- σ = Standard deviation

### **Example from PDF**

\\[ x=1,\quad \mu=3,\quad \sigma=1 \\]

\\[ Z=\frac{1-3}{1} \\]

\\[ \boxed{Z=-2} \\]

### **Z-Score Interpretation**

```
 -3       -2       -1        0       +1       +2       +3
  |--------|--------|--------|--------|--------|--------|
           ↑                 ↑
        Example             Mean
         Z=-2
```

- Negative Z-score → Below mean.
- Zero Z-score → Equal to mean.
- Positive Z-score → Above mean.

🧠 Remember: Z-score = Distance from mean / Standard deviation.

# **09. ⚖️ Standardization vs Normalization**

The PDF compares these two scaling methods.

## **9.1 Standardization**

Standardization transforms data using mean and standard deviation.

\\[ Z=\frac{x-\mu}{\sigma} \\]

The PDF illustrates different feature scales, such as:

- Age
- Weight
- Salary

These features have different units and scales.

### **Visual Concept**

```
Before Scaling                 After Standardization

Age       Weight    Salary       Common scale
 |          |         |             |
 |          |         |         -2 -1 0 1 2
```

## **9.2 Normalization**

Normalization transforms values into a fixed range.

The PDF uses Min-Max Scaling.

\\[ X\_{norm}= \frac{X-X\_{min}}{X\_{max}-X\_{min}} \\]

Where:

- X = Original value
- Xmin = Minimum value
- Xmax = Maximum value

### **Example from PDF**

Original values:

\\[ 1,\ 2,\ 5,\ 6,\ 8 \\]

For X = 2:

\\[ X\_{norm}=\frac{2-1}{8-1} \\]

\\[ =\frac{1}{7} \\]

\\[ \boxed{0.1429} \\]

### **Min-Max Scaling Graph**

```
Original scale

1       2       5       6       8
|-------|-------|-------|-------|
Min                         Max


Normalized scale

0      0.14    0.57    0.71     1
|-------|-------|-------|-------|
0                              1
```

### **Comparison**

| Standardization         | Normalization   |
| ----------------------- | --------------- |
| Uses Mean               | Uses Minimum    |
| Uses Standard Deviation | Uses Maximum    |
| Mean approximately 0    | Range 0 to 1    |
| Z-score formula         | Min-Max formula |

The PDF also connects normalization with image pixel values and CNNs.

# **10. 📉 Log-Normal Distribution**

The PDF illustrates a log-normal distribution with a right-skewed curve.

### **Log-Normal Graph**

```
Frequency
   |
   |    /\
   |   /  \____
   |  /        \________
   |_/________________________
              Values
```

The PDF shows the relationship between Gaussian and log-normal distributions.

\\[ Y=\ln(X) \\]

\\[ X=\exp(Y)=e^Y \\]

### **Transformation Diagram**

```
Log-Normal Distribution
        |
        | Apply Natural Log
        ↓
    Y = ln(X)
        |
        ↓
Gaussian / Normal Distribution
```

The handwritten notes illustrate that applying the natural logarithm to log-normal values produces a Gaussian-shaped distribution.

# **11. 📊 Skewed Distribution**

The PDF compares Gaussian and skewed curves.

### **Gaussian Distribution**

```
             /\
           /    \
         /        \
________/__________\________
```

### **Skewed Distribution**

```
          /\
         /  \____
        /        \__________
_______/____________________
```

The second curve has a longer tail to the right.

# **12. 🪙 Bernoulli Distribution**

Listed only in source PDF

Bernoulli Distribution appears in the distribution checklist on page 7 and again on page 11.

However, the supplied PDF does not contain its explanation, formula, graph or worked example.

This section is reserved for the next lesson.

# **13. 🧠 Central Limit Theorem**

Listed only in source PDF

Central Limit Theorem appears in the introductory checklist on page 1.

The PDF does not provide further explanation, formula or diagram.

This section is reserved for the next lesson.

# **⚡ Quick Revision Table**

| Topic               | One-line revision                      |
| ------------------- | -------------------------------------- |
| Mean                | Average of all observations            |
| Median              | Middle value                           |
| Mode                | Highest frequency                      |
| Variance            | Average squared deviation              |
| Standard Deviation  | Square root of variance                |
| Percentile          | Relative position of a value           |
| Quartile            | Divides data into four parts           |
| Five Number Summary | Min, Q1, Median, Q3, Max               |
| IQR                 | Q3 − Q1                                |
| Outlier             | Value outside the fences               |
| Box Plot            | Visual summary of five numbers         |
| Normal Distribution | Bell-shaped symmetric curve            |
| Empirical Rule      | 68%, 95.4%, 99.7%                      |
| Standard Normal     | Mean 0, SD 1                           |
| Z-Score             | Standard deviation distance            |
| Standardization     | Mean and standard deviation            |
| Normalization       | Minimum and maximum                    |
| Log-Normal          | Natural log relationship with Gaussian |
| Skewed Distribution | Asymmetric distribution                |

# **🧠 Memory Tricks**

| Icon   | Remember                            |
| ------ | ----------------------------------- |
| 🎯     | Mean = Average                      |
| 📍     | Median = Middle                     |
| 🔝     | Mode = Most frequent                |
| 📏     | Variance = Spread                   |
| √      | Standard deviation = Square root    |
| 📊     | Percentile = Position               |
| 📦     | Five numbers = Min, Q1, Q2, Q3, Max |
| 🚨     | IQR = Q3 − Q1                       |
| 🔔     | Normal = Bell curve                 |
| 📐     | Z-score = Distance from mean        |
| ⚖️     | Standardization = Mean + SD         |
| 0️⃣1️⃣ | Normalization = Min-Max             |
| 🔄     | Log-normal = ln(X)                  |

# **📚 PDF Page-wise Revision**

| PDF Page | Main topics                                  |
| -------- | -------------------------------------------- |
| 1        | Introduction, Mean, Population and Sample    |
| 2        | Median, Mode, EDA and Feature Engineering    |
| 3        | Measures of Dispersion, Variance             |
| 4        | Variance, Standard Deviation, Gaussian Curve |
| 5        | Percentages and Percentiles                  |
| 6        | Percentile Rank, Quartiles, IQR and Fences   |
| 7        | Five Number Summary, Box Plot, Q-Q Plot      |
| 8        | Distributions, Standard Normal, Z-Score      |
| 9        | Standardization and Normalization            |
| 10       | Log-Normal and Skewed Distribution           |
| 11       | Log Transformation, Bernoulli checklist      |

## **✅ Final Revision Checklist**

- Mean
- Median
- Mode
- Population Variance
- Sample Variance
- Standard Deviation
- Percentile Rank
- Percentile Index
- Quartiles
- Five Number Summary
- IQR
- Outlier Detection
- Box Plot
- Q-Q Plot
- Gaussian Distribution
- Standard Normal Distribution
- Z-Score
- Standardization
- Normalization
- Log-Normal Distribution
- Skewed Distribution

**Study order:** Understand the concept → Learn the formula → Draw the graph → Solve the numerical example → Revise.

Source fidelity: This README is based on the supplied 11-page handwritten PDF. Graphs above are text redraws of the source sketches, not original image reproductions. Where the PDF only lists a topic, that limitation is explicitly stated.