# 📊 Covariance, Pearson & Spearman Correlation – Telugu Notes

ఈ README ద్వారా రెండు variables మధ్య relationship ఎలా గుర్తించాలి, వాటిని Pythonలో ఎలా calculate చేయాలి, Machine Learning మరియు Data Analysisలో ఎక్కడ ఉపయోగించాలి అనేవి నేర్చుకుందాం.

## 📚 1. Covariance అంటే ఏమిటి?

**Covariance అనేది రెండు variables ఒకదానితో మరొకటి ఎలా మారుతున్నాయో తెలుసుకోవడానికి ఉపయోగించే statistical method.**

సులభంగా చెప్పాలంటే:

- X పెరిగినప్పుడు Y కూడా పెరుగుతుందా?
- X పెరిగినప్పుడు Y తగ్గుతుందా?
- రెండింటి మధ్య linear co-movement తక్కువగా ఉందా?

### Formula

$$
Cov(X,Y)=\frac{\sum_{i=1}^{n}(X_i-\bar X)(Y_i-\bar Y)}{n-1}
$$

### Covariance ఎప్పుడు ఉపయోగించాలి?

ఉదాహరణకు:

| X – Study Hours | Y – Marks |
|---:|---:|
| 2 | 40 |
| 3 | 50 |
| 4 | 60 |
| 5 | 70 |

ఇక్కడ Study Hours పెరిగే కొద్దీ Marks కూడా పెరుగుతున్నాయా అని తెలుసుకోవడానికి Covariance ఉపయోగించవచ్చు.

### Covariance Results

| Result | Meaning |
|---|---|
| Positive (+) | X పెరిగితే Y కూడా పెరిగే tendency |
| Negative (-) | X పెరిగితే Y తగ్గే tendency |
| Zero (≈ 0) | Linear co-movement కనిపించకపోవడం |

**ఎక్కడ ఉపయోగిస్తారు?**

- Data Analysis
- Finance – రెండు stocks returns కలిసి ఎలా మారుతున్నాయో తెలుసుకోవడానికి
- Machine Learning – Features మధ్య relationships అర్థం చేసుకోవడానికి
- Statistics – Variables మధ్య direction తెలుసుకోవడానికి

**గుర్తుంచుకోండి:** Covariance direction చెబుతుంది. కానీ దాని value ఆధారంగా relationship strength‌ను వేర్వేరు scales మధ్య నేరుగా compare చేయడం కష్టం.

---

## 📈 2. Pearson Correlation

**Pearson Correlation అనేది రెండు numerical variables మధ్య Linear Relationship ఎంత Strongగా ఉంది, ఏ Directionలో ఉంది అనేది కొలుస్తుంది.**

### Formula

$$
r=\frac{Cov(X,Y)}{\sigma_X \times \sigma_Y}
$$

### Range

$$
-1 \leq r \leq +1
$$

| Value | Meaning |
|---:|---|
| +1 | Perfect Positive Correlation |
| +0.7 | Strong Positive Correlation |
| +0.3 | Weak Positive Correlation |
| 0 | No Linear Correlation |
| -0.3 | Weak Negative Correlation |
| -0.7 | Strong Negative Correlation |
| -1 | Perfect Negative Correlation |

ఈ strength labels సాధారణ guidelines మాత్రమే.

### Pearson ఎప్పుడు ఉపయోగించాలి?

ఉదాహరణలు:

1. Study Hours మరియు Exam Marks మధ్య Linear Relationship తెలుసుకోవడానికి.
2. Height మరియు Weight మధ్య Linear Relationship తెలుసుకోవడానికి.
3. Advertising Cost మరియు Sales మధ్య Linear Relationship తెలుసుకోవడానికి.

### ఎక్కడ ఉపయోగిస్తారు?

- Exploratory Data Analysis (EDA)
- Feature Selection
- Machine Learning
- Business Analytics
- Financial Data Analysis

**గుర్తుంచుకోండి:** Pearson = Original Values + Linear Relationship.

---

## 📊 3. Spearman Rank Correlation

**Spearman Correlation అనేది Original Values బదులుగా వాటి Ranks ఉపయోగించి రెండు variables మధ్య Monotonic Relationship‌ను కొలుస్తుంది.**

### Formula

$$
\rho=1-\frac{6\sum d_i^2}{n(n^2-1)}
$$

Where:

- $\rho$ = Spearman Correlation
- $d_i$ = రెండు ranks మధ్య difference
- $n$ = Number of observations

ఈ simplified formula tied ranks లేనప్పుడు ఉపయోగిస్తారు.

### Example

ఒక విద్యార్థికి రెండు పరీక్షల్లో వచ్చిన ranks:

| Student | Exam 1 Rank | Exam 2 Rank |
|---|---:|---:|
| A | 1 | 1 |
| B | 2 | 2 |
| C | 3 | 3 |
| D | 4 | 4 |

ఇక్కడ ranks ఒకే క్రమంలో ఉన్నాయి. కాబట్టి Spearman correlation +1 అవుతుంది.

### Spearman ఎప్పుడు ఉపయోగించాలి?

- Data Ranking రూపంలో ఉన్నప్పుడు.
- Customer Satisfaction Ratings విశ్లేషించేటప్పుడు.
- Students Performance Rankings compare చేసేటప్పుడు.
- Relationship Linear కాకపోయినా Monotonicగా ఉన్నప్పుడు.
- Outliers వల్ల Pearson బాగా ప్రభావితమయ్యే అవకాశం ఉన్నప్పుడు.

### ఎక్కడ ఉపయోగిస్తారు?

- Customer Feedback Analysis
- Ranking Systems
- Education Analytics
- Survey Data Analysis
- Data Science Projects

**గుర్తుంచుకోండి:** Spearman = Ranks + Monotonic Relationship.

---

## ⚖️ 4. Pearson vs Spearman

| Feature | Pearson | Spearman |
|---|---|---|
| Input | Original Values | Ranks |
| Relationship | Linear | Monotonic |
| Outliers | More sensitive | Often less sensitive |
| Purpose | Linear correlation | Rank-based correlation |
| Python Function | `pearsonr()` | `spearmanr()` |

**ఏది ఎప్పుడు ఉపయోగించాలి?**

- Linear relationship తెలుసుకోవాలంటే → Pearson.
- Rank-based లేదా Monotonic relationship తెలుసుకోవాలంటే → Spearman.

---

## 🧪 5. Hypothesis Testing

**Hypothesis Testing అనేది Sample Data ఉపయోగించి Population గురించి ఒక claim‌ను పరీక్షించే statistical method.**

### రెండు Hypotheses

**1. Null Hypothesis (H₀)**

ఇది మనం పరీక్షించే default assumption.

ఉదాహరణ:

$$
H_0:\text{X మరియు Y మధ్య correlation లేదు}
$$

**2. Alternative Hypothesis (H₁)**

ఇది Null Hypothesis‌కు వ్యతిరేకమైన claim.

$$
H_1:\text{X మరియు Y మధ్య correlation ఉంది}
$$

### ఎప్పుడు ఉపయోగిస్తారు?

ఉదాహరణలు:

- కొత్త medicine ప్రభావం ఉందా?
- Study Hours మరియు Marks మధ్య significant relationship ఉందా?
- Marketing మరియు Sales మధ్య relationship ఉందా?

### ఎక్కడ ఉపయోగిస్తారు?

- Medical Research
- Business Experiments
- Data Science
- A/B Testing
- Scientific Research

---

## 🎯 6. P-value & Statistical Significance

**P-value అనేది Null Hypothesis నిజమని అనుకున్నప్పుడు, మనకు వచ్చిన result లేదా అంతకంటే extreme result కనిపించే probability.**

### Significance Level

సాధారణంగా:

$$
\alpha=0.05
$$

అంటే 5% significance threshold.

### Decision Rule

| Condition | Decision |
|---|---|
| p-value ≤ 0.05 | Reject H₀ |
| p-value > 0.05 | Fail to Reject H₀ |

### Example 1

Suppose:

$$
p=0.02
$$

ఇక్కడ:

$$
0.02<0.05
$$

Decision: Reject Null Hypothesis.

### Example 2

Suppose:

$$
p=0.20
$$

ఇక్కడ:

$$
0.20>0.05
$$

Decision: Fail to Reject Null Hypothesis.

**Important:**
- Small P-value → H₀కు వ్యతిరేకంగా evidence ఎక్కువగా ఉంటుంది.
- Large P-value → H₀కు వ్యతిరేకంగా సరిపడ evidence లేదు.
- P-value అనేది H₀ నిజమయ్యే probability కాదు.
- Correlation ఉన్నంత మాత్రాన Causation నిరూపించబడదు.

---

# 💻 7. Python Implementation

## Step 1: Libraries Install చేయండి

VS Code Terminalలో:

```bash
pip install numpy pandas scipy matplotlib seaborn
```

## Step 2: Libraries Import చేయండి

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

from scipy.stats import pearsonr, spearmanr
```

## Step 3: Dataset Create చేయండి

```python
height = [170, 160, 150, 145, 180]
weight = [75, 62, 60, 55, 85]

df = pd.DataFrame({
    "Height": height,
    "Weight": weight
})

print(df)
```

## Step 4: Covariance Calculate చేయండి

```python
covariance = np.cov(height, weight)

print("Covariance Matrix:")
print(covariance)

print("Covariance:", covariance[0, 1])
```

**ఎందుకు ఉపయోగించాం?**

Height మరియు Weight ఒకే directionలో మారుతున్నాయా లేదా తెలుసుకోవడానికి.

## Step 5: Pearson Correlation Calculate చేయండి

```python
r, p_value = pearsonr(height, weight)

print("Pearson Correlation:", r)
print("P-value:", p_value)
```

**ఎందుకు ఉపయోగించాం?**

Height మరియు Weight మధ్య Linear Relationship strength తెలుసుకోవడానికి.

## Step 6: Spearman Correlation Calculate చేయండి

```python
rho, p_value = spearmanr(height, weight)

print("Spearman Correlation:", rho)
print("P-value:", p_value)
```

**ఎందుకు ఉపయోగించాం?**

Height మరియు Weight ranks మధ్య Monotonic Relationship తెలుసుకోవడానికి.

## Step 7: Scatter Plot

```python
plt.figure(figsize=(7, 5))

plt.scatter(height, weight)

plt.xlabel("Height")
plt.ylabel("Weight")
plt.title("Height vs Weight")

plt.grid(True)
plt.show()
```

**ఎందుకు ఉపయోగించాం?**

రెండు variables మధ్య relationship‌ను graph ద్వారా visually అర్థం చేసుకోవడానికి.

## Step 8: Correlation Heatmap

```python
plt.figure(figsize=(6, 4))

sns.heatmap(
    df.corr(),
    annot=True,
    cmap="coolwarm",
    vmin=-1,
    vmax=1
)

plt.title("Correlation Heatmap")
plt.show()
```

**ఎందుకు ఉపయోగించాం?**

Datasetలోని numerical features మధ్య correlations‌ను ఒకే చోట చూడటానికి.

## Step 9: Hypothesis Decision

```python
alpha = 0.05

r, p_value = pearsonr(height, weight)

print("Correlation:", r)
print("P-value:", p_value)

if p_value <= alpha:
    print("Reject Null Hypothesis")
    print("Statistically Significant")
else:
    print("Fail to Reject Null Hypothesis")
    print("Insufficient Evidence")
```

**ఎందుకు ఉపయోగించాం?**

మనకు వచ్చిన correlation statistically significantగా ఉందా లేదా తెలుసుకోవడానికి.

---

# 🎤 8. Interview Questions & Answers

## Basic Level

**Q1. What is Covariance?**

Answer: Covariance measures how two variables change together. It identifies whether they move in the same or opposite directions.

తెలుగులో: రెండు variables ఒకే directionలో మారుతున్నాయా లేదా opposite directionలో మారుతున్నాయా తెలుసుకోవడానికి ఉపయోగిస్తాం.

**Q2. What are the types of Covariance?**

Answer:
1. Positive Covariance
2. Negative Covariance
3. Zero Covariance

**Q3. What is Positive Covariance?**

Answer: When one variable increases, the other variable also tends to increase.

**Q4. What is Negative Covariance?**

Answer: When one variable increases, the other variable tends to decrease.

**Q5. What is the limitation of Covariance?**

Answer: Its magnitude depends on the units and scales of the variables.

**Q6. What is Correlation?**

Answer: Correlation measures the strength and direction of the relationship between two variables.

## Intermediate Level

**Q7. What is Pearson Correlation?**

Answer: Pearson correlation measures the strength and direction of a linear relationship between two numerical variables.

**Q8. What is the range of Pearson Correlation?**

Answer: -1 to +1.

**Q9. What does +1 correlation mean?**

Answer: Perfect positive linear correlation.

**Q10. What does -1 correlation mean?**

Answer: Perfect negative linear correlation.

**Q11. What does zero correlation mean?**

Answer: It indicates no linear correlation, but a nonlinear relationship may still exist.

**Q12. What is Spearman Correlation?**

Answer: Spearman correlation measures the strength and direction of a monotonic relationship using ranks.

**Q13. Difference between Pearson and Spearman?**

Answer: Pearson uses original values to measure linear relationships, while Spearman uses ranks to measure monotonic relationships.

**Q14. When do we use Spearman Correlation?**

Answer: When data is ordinal, rank-based, or when the relationship is monotonic but not necessarily linear.

## Hypothesis Testing

**Q15. What is Hypothesis Testing?**

Answer: It is a statistical method used to test a claim about a population using sample data.

**Q16. What is Null Hypothesis?**

Answer: The default assumption that there is no effect, difference, or relationship being tested.

**Q17. What is Alternative Hypothesis?**

Answer: The competing claim that an effect, difference, or relationship exists.

**Q18. What is P-value?**

Answer: It is the probability of observing the result, or a more extreme result, assuming the null hypothesis is true.

**Q19. What is Significance Level?**

Answer: It is the threshold used to make a statistical decision. A common value is 0.05.

**Q20. What happens when P-value is less than 0.05?**

Answer: We reject the null hypothesis at the 5% significance level.

**Q21. What happens when P-value is greater than 0.05?**

Answer: We fail to reject the null hypothesis because there is insufficient evidence against it.

**Q22. Does Correlation mean Causation?**

Answer: No. Correlation shows an association, but it does not prove that one variable causes the other.

## Python Interview Questions

**Q23. Which NumPy function calculates Covariance?**

Answer: `np.cov()`

**Q24. Which SciPy function calculates Pearson Correlation?**

Answer: `pearsonr()`

**Q25. Which SciPy function calculates Spearman Correlation?**

Answer: `spearmanr()`

**Q26. How do you calculate a correlation matrix using Pandas?**

Answer:

```python
df.corr()
```

**Q27. What does `pearsonr()` return?**

Answer: Pearson correlation coefficient and its two-sided p-value.

**Q28. What does `spearmanr()` return?**

Answer: Spearman correlation coefficient and its two-sided p-value.

---

# 🧠 9. Quick Revision – Memory Tricks

| Concept | Remember |
|---|---|
| Covariance | Direction |
| Positive Covariance | Same direction |
| Negative Covariance | Opposite direction |
| Pearson | Original Values + Linear |
| Spearman | Ranks + Monotonic |
| H₀ | Default Assumption |
| H₁ | Alternative Claim |
| P-value | Evidence against H₀ |
| α = 0.05 | Significance Threshold |
| Correlation | Not Causation |

# 🚀 10. Where Do We Use These Concepts?

| Real-world situation | Method |
|---|---|
| Height and Weight relationship | Pearson |
| Student performance rankings | Spearman |
| Stock returns moving together | Covariance |
| Customer satisfaction rankings | Spearman |
| Advertising and Sales linear relationship | Pearson |
| Testing whether a correlation is significant | Hypothesis Testing |
| Understanding numerical feature relationships | Correlation Matrix |

# 🔄 11. Complete Learning Flow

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

# 🎯 12. Final Revision

- Covariance = Variables ఏ directionలో మారుతున్నాయి?
- Pearson = Linear relationship ఎంత strongగా ఉంది?
- Spearman = Ranks ఆధారంగా relationship ఎలా ఉంది?
- Hypothesis Testing = ఒక claim‌ను test చేయడం.
- P-value = H₀ నిజమైతే observed result ఎంత surprisingగా ఉంది?
- p-value ≤ 0.05 = Reject H₀.
- Correlation ≠ Causation.

**Practice Goal:** ప్రతి concept‌ను మీ మాటల్లో explain చేయండి. తర్వాత Pythonలో Covariance, Pearson, Spearman మరియు P-value calculate చేయండి.