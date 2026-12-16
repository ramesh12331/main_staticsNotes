# 📊 P-value, Hypothesis Testing, Confidence Interval & Alpha
## Telugu Beginner-Friendly Complete README

ఈ READMEలో నాలుగు ముఖ్యమైన Statistics conceptsను real-life examples, formulas, Python code ద్వారా అర్థం చేసుకుందాం.

---

# 📚 1. ముందుగా ఒక Real-Life Example

ఒక schoolలో విద్యార్థుల సగటు మార్కులు 60 అని అనుకుందాం.

ఒక teacher కొత్త teaching method ఉపయోగించాడు.

ఆ method ఉపయోగించిన తర్వాత 25 మంది studentsను పరీక్షిస్తే వారి average marks 65 వచ్చాయి.

ఇప్పుడు మన ప్రశ్న:

**కొత్త teaching method వల్ల నిజంగానే marks పెరిగాయా? లేక ఈ 65 average కేవలం random variation వల్ల వచ్చిందా?**

ఈ ప్రశ్నకు సమాధానం తెలుసుకోవడానికి Hypothesis Testing ఉపయోగిస్తాం.

ఈ exampleలో:

| Information | Value |
|---|---:|
| Old average marks | 60 |
| New sample average | 65 |
| Sample size | 25 |
| Question | Marks నిజంగా పెరిగాయా? |

ఇప్పుడు నాలుగు conceptsను అర్థం చేసుకుందాం.

---

# 2. 🧪 Hypothesis Testing అంటే ఏమిటి?

**Hypothesis Testing అనేది మనం చేసే ఒక claimను sample data ఉపయోగించి పరీక్షించే statistical method.**

సులభంగా:

మనకు ఒక doubt ఉంది. ఆ doubtను data ఆధారంగా పరీక్షించడమే Hypothesis Testing.

### Real-Life Example

ఒక company తన కొత్త product వల్ల customer satisfaction పెరిగిందని చెబుతోంది.

మనం ఆ claimను పరీక్షించాలి.

అందుకోసం రెండు hypotheses తయారు చేస్తాం.

## 2.1 Null Hypothesis (H₀)

ఇది మనం మొదట assume చేసుకునే default statement.

మన exampleలో:

కొత్త teaching method వల్ల marks పెరగలేదు.

$$
H_0:\mu=60
$$

ఇక్కడ $\mu$ అంటే populationలో నిజమైన average marks.

## 2.2 Alternative Hypothesis (H₁)

ఇది Null Hypothesisకు వ్యతిరేకమైన claim.

మన exampleలో:

కొత్త teaching method వల్ల marks పెరిగాయి.

$$
H_1:\mu>60
$$

ఇది One-sided (right-tailed) hypothesis.

### Hypothesis Testing ఎలా జరుగుతుంది?

```text
       Define the Problem
               |
               v
       Create Hypotheses
               |
          +----+----+
          |         |
          v         v
         H0        H1
          |         |
          +----+----+
               |
               v
        Collect Sample Data
               |
               v
         Perform Test
               |
               v
          Find P-value
               |
               v
       Compare with Alpha
               |
          +----+----+
          |         |
          v         v
       Reject H0  Fail to Reject H0
```

### ఎప్పుడు ఉపయోగిస్తాం?

- కొత్త medicine ప్రభావం ఉందా?
- కొత్త teaching method పనిచేస్తుందా?
- కొత్త product వల్ల sales పెరిగాయా?
- కొత్త website design వల్ల conversions పెరిగాయా?

**గుర్తుంచుకోండి:** Hypothesis Testing = ఒక claimను dataతో పరీక్షించడం.

---

# 3. 🎯 Alpha (Significance Level) అంటే ఏమిటి?

**Alpha అనేది Hypothesis Testing ప్రారంభించే ముందే మనం నిర్ణయించుకునే significance threshold.**

సాధారణంగా:

$$
\alpha=0.05
$$

అంటే 5% significance level.

### Alpha ఎందుకు ఉపయోగిస్తాం?

ఒక testలో Null Hypothesisను తప్పుగా Reject చేసే ప్రమాదాన్ని ఎంతవరకు అనుమతించాలో ముందుగానే నిర్ణయించడానికి Alpha ఉపయోగిస్తాం.

దీనిని Type I Error అని అంటారు.

### Simple Example

ఒక వ్యక్తి ఆరోగ్యంగా ఉన్నాడని పరీక్షలో Null Hypothesisగా assume చేశాం.

Test ఫలితం ఆధారంగా అతనికి వ్యాధి ఉందని తప్పుడు నిర్ణయం తీసుకుంటే అది Type I Errorకు ఉదాహరణ.

Alpha = 0.05 అంటే, H₀ నిజంగా ఉన్నప్పుడు దాన్ని తప్పుగా reject చేసే long-run probabilityకి 5% threshold పెట్టుకున్నాం.

### Alpha Values

| Alpha | Meaning |
|---|---|
| 0.01 | 1% significance level |
| 0.05 | 5% significance level |
| 0.10 | 10% significance level |

### Alpha = 0.05 అంటే ఏమిటి?

```text
Total Probability = 100%

       Central Region
            95%
      <------------->
         /       \
        /         \
_______/___________\_______
     2.5%         2.5%

Left Tail + Right Tail = 5%
```

ఈ diagram two-tailed test కోసం చూపించబడింది.

### Alpha ఎప్పుడు ఉపయోగిస్తాం?

P-valueతో compare చేసి statistical decision తీసుకోవడానికి.

**గుర్తుంచుకోండి:** Alpha = ముందుగా నిర్ణయించిన threshold.

---

# 4. 📉 P-value అంటే ఏమిటి?

ఇది చాలా ముఖ్యమైన concept.

**P-value అనేది Null Hypothesis నిజమని అనుకున్నప్పుడు, మనకు వచ్చిన result లేదా అంతకంటే extreme result వచ్చే probability.**

సులభంగా:

మనకు వచ్చిన result, H₀ నిజమైతే ఎంత surprisingగా ఉందో P-value తెలియజేస్తుంది.

### మన Exampleను గుర్తుచేసుకోండి

- Old average = 60
- Sample average = 65
- Sample size = 25

ఇప్పుడు మనం పరీక్షించేది:

ఈ 65 average నిజంగా marks పెరిగినందుకే వచ్చిందా? లేక సాధారణ random variation వల్ల కూడా రావచ్చా?

ఈ ప్రశ్నకు P-value సహాయం చేస్తుంది.

### రెండు పరిస్థితులు

**Situation 1: Small P-value**

Suppose:

$$
p=0.02
$$

ఇది 2%.

H₀ నిజమైతే ఇంత extreme result రావడానికి probability తక్కువగా ఉందని అర్థం.

కాబట్టి H₀కు వ్యతిరేకంగా evidence ఉంది.

**Situation 2: Large P-value**

Suppose:

$$
p=0.30
$$

ఇది 30%.

H₀ నిజమైతే ఇలాంటి result రావడం అసాధారణం కాదని అర్థం.

కాబట్టి H₀కు వ్యతిరేకంగా సరిపడ evidence లేదు.

### P-value Interpretation

| P-value | Meaning |
|---:|---|
| 0.001 | Very strong evidence against H₀ |
| 0.01 | Strong evidence against H₀ |
| 0.03 | Evidence against H₀ |
| 0.05 | Threshold వద్ద |
| 0.20 | Insufficient evidence against H₀ |
| 0.50 | Insufficient evidence against H₀ |

ఇవి సాధారణ interpretation guidelines మాత్రమే.

### ముఖ్యమైన విషయం

P-value = H₀ నిజమయ్యే probability కాదు.

P-value = Result రావడానికి ఉన్న probability, H₀ నిజమని assume చేసినప్పుడు.

---

# 5. ⚖️ P-value vs Alpha – అసలు Difference

ఈ రెండింటి మధ్య తేడా అర్థం చేసుకుంటే confusion తగ్గిపోతుంది.

| Alpha | P-value |
|---|---|
| ముందుగానే నిర్ణయిస్తాం | Data నుంచి calculate అవుతుంది |
| Decision threshold | Observed evidence measure |
| సాధారణంగా 0.05 | 0.02, 0.20 వంటి value రావచ్చు |
| మన rule | మన test result |

### Simple Example

మనము ముందుగా నిర్ణయించుకున్నాం:

$$
\alpha=0.05
$$

Test చేసిన తర్వాత వచ్చింది:

$$
p=0.02
$$

Compare చేయాలి:

$$
0.02<0.05
$$

**Decision: Reject H₀**

మరో example:

$$
p=0.20
$$

$$
0.20>0.05
$$

**Decision: Fail to Reject H₀**

### Decision Table

| Condition | Decision |
|---|---|
| P-value ≤ Alpha | Reject H₀ |
| P-value > Alpha | Fail to Reject H₀ |

### Memory Trick

- Alpha = Rule.
- P-value = Result.
- Compare both = Decision.

---

# 6. 📊 Confidence Interval అంటే ఏమిటి?

**Confidence Interval అనేది Populationలోని నిజమైన parameterకు సంబంధించిన plausible valuesను ఒక range రూపంలో అంచనా వేయడం.**

సులభంగా:

ఒక average value మాత్రమే చెప్పకుండా, నిజమైన population average ఏ rangeలో ఉండవచ్చో estimate చేయడం.

### Example

ఒక schoolలో విద్యార్థుల population average marks తెలుసుకోవాలి.

మొత్తం విద్యార్థులను పరీక్షించడం కష్టం.

కాబట్టి 25 మందిని sampleగా తీసుకున్నాం.

Sample average:

$$
\bar{x}=65
$$

ఒక 95% Confidence Interval:

$$
(62,\ 68)
$$

అంటే మన estimation method ప్రకారం population averageకు 62 నుంచి 68 వరకు plausible valuesగా లభించాయి.

### Confidence Interval ఎందుకు ఉపయోగిస్తాం?

ఒకే sample averageపై ఆధారపడకుండా population valueకు సంబంధించిన uncertaintyని range రూపంలో అర్థం చేసుకోవడానికి.

### 95% Confidence Interval అంటే ఏమిటి?

దీని సరైన అర్థం:

అదే sampling methodను చాలాసార్లు repeat చేసి ప్రతిసారీ interval నిర్మిస్తే, ఆ intervalsలో సుమారు 95% నిజమైన population parameterను contain చేస్తాయి.

ఇది మనం తయారు చేసిన ఒక్క intervalలో parameter ఉండే probability 95% అని అర్థం కాదు.

### Confidence Interval Formula

Population standard deviation తెలియనప్పుడు one-sample mean కోసం:

$$
CI=\bar{x}\pm t_{\alpha/2,df}\times\frac{s}{\sqrt{n}}
$$

Where:

- $\bar{x}$ = Sample Mean
- $t_{\alpha/2,df}$ = Critical t-value
- $s$ = Sample Standard Deviation
- $n$ = Sample Size
- $df=n-1$

### Confidence Level Examples

| Confidence Level | Total Outside Area | Each Tail |
|---|---:|---:|
| 90% | 10% | 5% |
| 95% | 5% | 2.5% |
| 99% | 1% | 0.5% |

### Diagram

```text
          95% Confidence Interval

                   /\
                  /  \
                /      \
_______________/________\_______________
             2.5%       2.5%

             Central 95%
```

### ఎక్కడ ఉపయోగిస్తాం?

- Medical Research – Average recovery time estimate.
- Business – Average customer spending estimate.
- Education – Average student marks estimate.
- Surveys – Population opinion estimate.
- Data Science – Statistical uncertainty analysis.

**గుర్తుంచుకోండి:** Confidence Interval = Estimated Range.

---

# 7. 🔗 ఈ నాలుగు Concepts ఎలా Connect అవుతాయి?

ఇప్పుడు అన్నింటినీ ఒకే exampleతో అర్థం చేసుకుందాం.

ఒక schoolలో కొత్త teaching method ఉపయోగించారు.

పాత population average = 60 marks.

కొత్త method ఉపయోగించిన 25 మంది students sample average = 65.

### Step 1: Hypothesis Testing

Claimను పరీక్షిస్తాం.

$$
H_0:\mu=60
$$

$$
H_1:\mu>60
$$

### Step 2: Alpha

ముందుగానే నిర్ణయించుకుంటాం.

$$
\alpha=0.05
$$

### Step 3: P-value

Sample data ఉపయోగించి P-value calculate చేస్తాం.

Suppose:

$$
p=0.02
$$

### Step 4: Compare

$$
0.02<0.05
$$

Decision:

Reject H₀.

### Step 5: Confidence Interval

Sample data ఆధారంగా population meanకు Confidence Interval calculate చేస్తాం.

ఉదాహరణకు, 95% CI:

$$
(62,\ 68)
$$

ఈ intervalలో 60 లేదు. ఇది two-sided testతో అనుసంధానమైన ఫలితం అయితే, 5% significance level వద్ద 60 అనే meanను reject చేసే నిర్ణయానికి అనుగుణంగా ఉంటుంది.

**Important:** ఈ exampleలో P-value, Confidence Interval values అర్థం కోసం మాత్రమే ఇచ్చిన hypothetical values. Actual valuesను calculate చేయడానికి sample standard deviation మరియు పూర్తి sample data అవసరం.

---

# 8. 💻 Python Practical Implementation

ఇప్పుడు Pythonలో ఈ conceptsను ఎలా calculate చేయాలో చూద్దాం.

## Step 1: Import Libraries

```python
import numpy as np
from scipy import stats
import matplotlib.pyplot as plt
```

## Step 2: Create Sample Data

```python
marks = [
    65, 67, 62, 70, 64,
    68, 66, 63, 69, 65,
    67, 64, 71, 62, 66,
    68, 65, 63, 70, 67,
    64, 66, 69, 65, 68
]

print("Sample Size:", len(marks))
print("Sample Mean:", np.mean(marks))
```

## Step 3: Define Hypotheses

```text
H0: Population Mean = 60
H1: Population Mean > 60
```

ఇక్కడ మనకు right-tailed One-Sample T-Test అవసరం.

## Step 4: Set Alpha

```python
alpha = 0.05
```

Alpha ముందుగానే నిర్ణయించబడుతుంది.

## Step 5: Perform One-Sample T-Test

```python
t_statistic, p_two_sided = stats.ttest_1samp(
    marks,
    popmean=60
)

# Convert two-sided p-value to right-sided p-value
if t_statistic >= 0:
    p_value = p_two_sided / 2
else:
    p_value = 1 - (p_two_sided / 2)

print("T-statistic:", t_statistic)
print("P-value:", p_value)
```

## Step 6: Make Decision

```python
if p_value <= alpha:
    print("Reject H0")
    print("Evidence that the population mean is greater than 60")
else:
    print("Fail to Reject H0")
    print("Insufficient evidence that the population mean is greater than 60")
```

## Step 7: Calculate 95% Confidence Interval

```python
sample_mean = np.mean(marks)
sample_std = np.std(marks, ddof=1)
sample_size = len(marks)

confidence_level = 0.95
degrees_freedom = sample_size - 1

standard_error = sample_std / np.sqrt(sample_size)

critical_value = stats.t.ppf(
    1 - (1 - confidence_level) / 2,
    degrees_freedom
)

margin_of_error = critical_value * standard_error

lower_limit = sample_mean - margin_of_error
upper_limit = sample_mean + margin_of_error

print("95% Confidence Interval:")
print(lower_limit, upper_limit)
```

**ఎందుకు ఉపయోగించాం?**

Sample average ఆధారంగా population averageకు ఒక uncertainty range estimate చేయడానికి.

---

# 9. 🧠 Quick Revision Table

| Concept | ఒక లైన్‌లో అర్థం |
|---|---|
| Hypothesis Testing | Claimను sample dataతో పరీక్షించడం |
| H₀ | Default assumption |
| H₁ | Alternative claim |
| Alpha | ముందుగా నిర్ణయించిన threshold |
| P-value | H₀ నిజమైతే result ఎంత extremeగా ఉంటుందో తెలిపే probability |
| Confidence Interval | Population parameterకు estimated range |

# 10. 🎯 Memory Tricks

**Hypothesis Testing** = ఏది నిజమో పరీక్షించు.

**Alpha** = ముందుగా పెట్టుకున్న rule.

**P-value** = Data ఇచ్చిన evidence.

**Confidence Interval** = అంచనా వేసిన range.

```text
        HYPOTHESIS TESTING
                 |
                 v
          Set Alpha = 0.05
                 |
                 v
           Collect Data
                 |
                 v
          Calculate P-value
                 |
                 v
         Compare P-value
            with Alpha
                 |
          +------+------+
          |             |
       p <= α         p > α
          |             |
          v             v
       Reject H0   Fail to Reject H0

         CONFIDENCE INTERVAL
                 |
                 v
        Estimate Population
          Parameter Range
```

# 11. 🎤 Beginner Interview Questions

**Q1. What is Hypothesis Testing?**

Answer: It is a statistical method used to test a claim about a population using sample data.

**Q2. What is Null Hypothesis?**

Answer: It is the default assumption that we test using sample data.

**Q3. What is Alpha?**

Answer: Alpha is the significance threshold selected before conducting a hypothesis test.

**Q4. What is P-value?**

Answer: It is the probability of obtaining the observed result or a more extreme result, assuming the null hypothesis is true.

**Q5. What is the difference between Alpha and P-value?**

Answer: Alpha is decided before testing, while P-value is calculated from the sample data.

**Q6. What happens when P-value is less than Alpha?**

Answer: We reject the null hypothesis.

**Q7. What happens when P-value is greater than Alpha?**

Answer: We fail to reject the null hypothesis.

**Q8. What is Confidence Interval?**

Answer: It is a range of plausible values used to estimate a population parameter.

**Q9. What does a 95% Confidence Interval mean?**

Answer: If we repeatedly take samples and construct intervals using the same method, approximately 95% of those intervals will contain the true population parameter.

**Q10. Does a small P-value prove that the alternative hypothesis is true?**

Answer: No. It provides evidence against the null hypothesis, but does not prove the alternative hypothesis.

---

# 12. ✅ Final Revision – Just Remember These Four

1. **Hypothesis Testing:** మన claimను test చేస్తాం.
2. **Alpha:** ముందుగానే decision threshold fix చేస్తాం.
3. **P-value:** Sample result ఎంత surprisingగా ఉందో చూస్తాం.
4. **Confidence Interval:** Population valueకు ఒక estimated range కనుగొంటాం.

**Learning Rule:** ఈ నాలుగు conceptsను ఒకే teaching-method exampleతో మళ్లీ మళ్లీ explain చేసుకోండి. అప్పుడు వాటి మధ్య సంబంధం స్పష్టంగా అర్థమవుతుంది.