# 🧠 One-Sample Z-Test in Python – IQ Example

## 1. 🎯 What is the purpose of this program?

ఈ programలో మనం ఒక కొత్త Drug వల్ల patients IQ levels మారాయా లేదా అని తెలుసుకోవడానికి ప్రయత్నిస్తున్నాం.

మన దగ్గర 20 మంది patients IQ values ఉన్నాయి.

ఇప్పుడు మనం తెలుసుకోవాల్సిన ప్రశ్న:

**ఈ patients average IQ, Population Mean 100తో significantly differentగా ఉందా?**

దీన్ని తెలుసుకోవడానికి One-Sample Z-Test ఉపయోగిస్తాం.

---

## 2. 📖 Problem Statement

ఒక Populationలో IQ values Normally Distributedగా ఉన్నాయని అనుకుందాం.

Population వివరాలు:

- Population Mean (μ) = 100
- Population Standard Deviation (σ) = 15
- Sample Size (n) = 20

ఒక researcher కొత్త Drugను 20 మంది patientsకు ఇచ్చి, వారి IQ levelsను record చేశాడు.

ఇప్పుడు ఈ Drug IQ levelsపై significant effect చూపించిందా లేదా అని తెలుసుకోవాలి.

### Sample IQ Data

```python
data = [
    88, 92, 94, 94, 96,
    97, 97, 97, 99, 99,
    105, 109, 109, 109, 110,
    112, 112, 113, 114, 115
]
```

---

## 3. 🧠 First Understand the Concepts

| Term | Meaning |
|---|---|
| Population Mean (μ) | Populationలో average IQ |
| Sample Mean (x̄) | 20 patients average IQ |
| Population SD (σ) | Population IQ spread |
| Sample Size (n) | మొత్తం patients సంఖ్య |
| Hypothesized Mean | మనం test చేయాలనుకుంటున్న mean |
| P-value | H₀ నిజమని అనుకున్నప్పుడు ఇంత extreme result వచ్చే probability |

### మనం ఏం పరీక్షిస్తున్నాం?

ముందుగా Hypothesized Mean = 100 తీసుకుందాం.

**Null Hypothesis (H₀)**

Population Mean 100తో సమానంగా ఉంది.

$$
H_0:\mu=100
$$

**Alternative Hypothesis (H₁)**

Population Mean 100తో భిన్నంగా ఉంది.

$$
H_1:\mu\neq100
$$

ఇక్కడ increase అయినా decrease అయినా differenceగానే పరిగణిస్తాం.

అందుకే ఇది Two-Tailed Test.

---

## 4. 📌 What is One-Sample Z-Test?

మన దగ్గర ఒకే Sample ఉంది.

ఆ Sample Meanను ఒక Hypothesized Population Meanతో compare చేయాలి.

అప్పుడు One-Sample Z-Test ఉపయోగించవచ్చు.

### ఎందుకు ఉపయోగిస్తాం?

ఉదాహరణకు:

- Company average product weight 100 grams అంటోంది.
- మనం కొన్ని products sample తీసుకున్నాం.
- Actual average 100 gramsతో భిన్నంగా ఉందా తెలుసుకోవాలి.

ఇలాంటి సందర్భంలో Z-Test ఉపయోగపడుతుంది.

ఈ exampleలో Population Standard Deviation తెలిసి ఉంది కాబట్టి, సరైన assumptionsతో classical One-Sample Z-Test ఉపయోగించవచ్చు.

### Formula

$$
Z=\frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}
$$

Where:

- x̄ = Sample Mean
- μ₀ = Hypothesized Mean
- σ = Population Standard Deviation
- n = Sample Size

---

# 5. 💻 Screenshot 1 – Hypothesized Mean = 100

### Python Code

```python
from statsmodels.stats.weightstats import ztest

# IQ levels of 20 patients
data = [
    88, 92, 94, 94, 96,
    97, 97, 97, 99, 99,
    105, 109, 109, 109, 110,
    112, 112, 113, 114, 115
]

# One-sample Z-test
ztest(data, value=100)
```

### Code Explanation

**1. Import Z-Test**

```python
from statsmodels.stats.weightstats import ztest
```

ఈ line ద్వారా `statsmodels` library నుంచి `ztest` functionను import చేస్తున్నాం.

**2. Enter IQ Data**

```python
data = [88, 92, 94, 94, 96, ...]
```

20 మంది patients IQ valuesను Listలో store చేస్తున్నాం.

**3. Perform Z-Test**

```python
ztest(data, value=100)
```

ఇక్కడ:

- `data` = Patient IQ values.
- `value=100` = Hypothesized Mean.

అంటే Sample Mean 100తో భిన్నంగా ఉందా అని test చేస్తున్నాం.

### Expected Result from statsmodels

సుమారుగా:

```text
(1.597, 0.110)
```

- Z Statistic ≈ 1.597
- P-value ≈ 0.110

### Result Interpretation

మన Alpha:

$$
\alpha=0.05
$$

P-value:

$$
0.110>0.05
$$

కాబట్టి H₀ను Reject చేయలేం.

**Conclusion:** ఈ testలో Sample Mean 100తో significantly differentగా ఉందని చెప్పడానికి సరిపడ evidence లేదు.

---

# 6. 💻 Screenshot 2 – Hypothesized Mean = 110

ఇప్పుడు అదే IQ Dataను ఉపయోగిస్తాం.

కానీ Hypothesized Meanను 100 నుంచి 110కి మార్చుతాం.

### Python Code

```python
from statsmodels.stats.weightstats import ztest

# IQ levels of 20 patients
data = [
    88, 92, 94, 94, 96,
    97, 97, 97, 99, 99,
    105, 109, 109, 109, 110,
    112, 112, 113, 114, 115
]

# One-sample Z-test
ztest(data, value=110)
```

### ఏం మారింది?

మొదటి programలో:

```python
ztest(data, value=100)
```

ఇప్పుడు:

```python
ztest(data, value=110)
```

మిగతా Data అంతా అలాగే ఉంది.

Hypothesized Mean మాత్రమే మారింది.

### Expected Result from statsmodels

సుమారుగా:

```text
(-3.640, 0.00027)
```

- Z Statistic ≈ -3.640
- P-value ≈ 0.00027

### Result Interpretation

$$
0.00027<0.05
$$

కాబట్టి H₀ను Reject చేస్తాం.

**Conclusion:** Sample Mean 110తో significantly differentగా ఉందని statistical evidence సూచిస్తోంది.

---

# 7. 📊 Screenshot 1 vs Screenshot 2

| Particulars | Screenshot 1 | Screenshot 2 |
|---|---:|---:|
| Sample Size | 20 | 20 |
| Hypothesized Mean | 100 | 110 |
| Z Statistic | ≈ 1.597 | ≈ -3.640 |
| P-value | ≈ 0.110 | ≈ 0.00027 |
| Alpha | 0.05 | 0.05 |
| Decision | Fail to Reject H₀ | Reject H₀ |

### ఎందుకు Results మారాయి?

మనం Sample Dataను మార్చలేదు.

కేవలం Hypothesized Mean మాత్రమే మార్చాం.

Sample Mean సుమారుగా 103.05.

- 100కు ఇది దగ్గరగా ఉంది.
- 110కు ఇది మరింత దూరంగా ఉంది.

అందుకే రెండో testలో P-value చాలా చిన్నగా వచ్చింది.

---

# 8. ⚠️ Important: One Technical Difference in This Code

ఈ Problem Statementలో Population Standard Deviation:

$$
\sigma=15
$$

అని ఇచ్చారు.

కానీ `statsmodels`లోని ఈ function:

```python
ztest(data, value=100)
```

Population SD = 15ను నేరుగా తీసుకోదు.

ఇది Sample Standard Deviation ఆధారంగా standard error estimate చేస్తుంది.

అందువల్ల screenshot code result మరియు Population SD తెలిసిన classical Z-Test result ఒకేలా ఉండవు.

### Classical Z-Test Using Given Population SD

ఈ Problemలో ఇచ్చిన σ = 15ను నేరుగా ఉపయోగించాలంటే:

```python
import numpy as np
from scipy.stats import norm

data = [
    88, 92, 94, 94, 96,
    97, 97, 97, 99, 99,
    105, 109, 109, 109, 110,
    112, 112, 113, 114, 115
]

population_mean = 100
population_std = 15
n = len(data)

sample_mean = np.mean(data)

z_stat = (
    sample_mean - population_mean
) / (population_std / np.sqrt(n))

p_value = 2 * (1 - norm.cdf(abs(z_stat)))

print("Sample Mean:", sample_mean)
print("Z Statistic:", z_stat)
print("P-value:", p_value)

alpha = 0.05

if p_value <= alpha:
    print("Reject H0")
else:
    print("Fail to Reject H0")
```

### Result

```text
Sample Mean: 103.05
Z Statistic: 0.91
P-value: 0.36
Fail to Reject H0
```

ఈ calculationలో Population SD = 15ను నేరుగా ఉపయోగించాం.

**గమనిక:** పై result Two-Tailed Z-Testకు సంబంధించినది.

---

# 9. 🧠 What Did We Learn?

ఈ ఒక్క example ద్వారా మనం నేర్చుకున్నవి:

1. One-Sample Z-Test అంటే ఏమిటి?
2. Population Mean మరియు Sample Mean మధ్య difference.
3. Hypothesized Mean అంటే ఏమిటి?
4. Null Hypothesis మరియు Alternative Hypothesis.
5. Two-Tailed Test ఎందుకు ఉపయోగిస్తాం?
6. Z Statistic అంటే ఏమిటి?
7. P-value ఎలా interpret చేయాలి?
8. Alphaతో P-value ఎలా compare చేయాలి?
9. Pythonలో `ztest()` ఎలా ఉపయోగించాలి?
10. Known Population SD ఉన్నప్పుడు classical Z-Test ఎలా చేయాలి?

---

# 10. ⚡ Quick Revision

| Concept | Remember |
|---|---|
| One-Sample Z-Test | One sample mean vs one hypothesized mean |
| H₀ | Default assumption |
| H₁ | Alternative claim |
| Hypothesized Mean | Test చేయాలనుకునే Population Mean |
| Z Statistic | Differenceను Standard Errorతో scale చేసిన value |
| P-value | H₀ కింద observed result ఎంత extremeగా ఉందో తెలిపే probability |
| Alpha | Significance threshold |
| P ≤ 0.05 | Reject H₀ |
| P > 0.05 | Fail to reject H₀ |

### Final Memory Trick

```text
ONE SAMPLE
     |
     v
SET HYPOTHESIZED MEAN
     |
     v
DEFINE H0 AND H1
     |
     v
CALCULATE Z STATISTIC
     |
     v
CALCULATE P-VALUE
     |
     v
COMPARE WITH ALPHA
     |
     v
MAKE DECISION
```

**Final Takeaway:**

One-Sample Z-Test ఉపయోగించి ఒక Sample Mean, మనం ముందుగా అనుకున్న Population Meanతో significantly differentగా ఉందా లేదా తెలుసుకోవచ్చు.

P-valueను Alphaతో compare చేసి statistical decision తీసుకుంటాం.

**Remember: Statistical significance does not automatically prove that the drug caused the change.** ఈ exampleలో test differenceను పరిశీలిస్తుంది; drug వల్లే ఆ difference వచ్చిందని నిరూపించదు.