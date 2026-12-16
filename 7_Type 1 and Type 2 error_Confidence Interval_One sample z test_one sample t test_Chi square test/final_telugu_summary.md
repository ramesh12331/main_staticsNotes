# 📚 STATISTICS – BEGINNER FRIENDLY TELUGU NOTES
## Complete Explanation Based on the Uploaded PDF

> **నా లక్ష్యం:** Statistics formulasను కంఠస్థం చేయడం మాత్రమే కాదు. ఏ problem వచ్చినప్పుడు ఏ method ఉపయోగించాలి? ఎందుకు ఉపయోగించాలి? Result ఎలా అర్థం చేసుకోవాలి? అనేది నేర్చుకోవడం.

---

# 📖 CONTENTS

1. Type I Error and Type II Error
2. One-Tailed and Two-Tailed Tests
3. Confidence Interval
4. Point Estimate and Margin of Error
5. Z-Test
6. T-Test
7. One-Sample Z-Test
8. One-Sample T-Test
9. Chi-Square Test
10. Covariance
11. Pearson Correlation
12. Spearman Rank Correlation
13. F-Test and ANOVA
14. Python Implementation
15. Quick Revision and Practice

---

# 1. ⚠️ Type I Error and Type II Error

## ముందుగా ఒక చిన్న కథ అర్థం చేసుకుందాం.

ఒక కంపెనీ కొత్త medicine తయారు చేసిందనుకుందాం.

ఆ medicine పనిచేస్తుందా లేదా అని తెలుసుకోవడానికి research చేస్తారు.

మనం Hypothesis Testing ద్వారా ఒక decision తీసుకుంటాం.

కానీ మన decision ఎప్పుడూ 100% correctగా ఉండకపోవచ్చు. కొన్ని సందర్భాల్లో తప్పు decision తీసుకోవచ్చు.

ఆ తప్పులనే Type I Error మరియు Type II Error అంటారు.

## Null Hypothesis (H₀) అంటే?

ముందుగా మనం తీసుకునే default assumption.

ఉదాహరణ:

ఈ medicine వల్ల ఎలాంటి improvement లేదు.

## Alternative Hypothesis (H₁) అంటే?

H₀కు వ్యతిరేకమైన claim.

ఉదాహరణ:

ఈ medicine వల్ల improvement ఉంది.

## Type I Error అంటే?

నిజానికి medicine పనిచేయడం లేదు. కానీ మనం పనిచేస్తుందని decision తీసుకున్నాం.

అంటే నిజమైన H₀ను తప్పుగా Reject చేశాం.

**Simple meaning:** లేని effect ఉందని చెప్పడం.

## Type II Error అంటే?

నిజానికి medicine పనిచేస్తోంది. కానీ మనం effect లేదని గుర్తించలేకపోయాం.

అంటే false H₀ను Reject చేయలేకపోయాం.

**Simple meaning:** ఉన్న effectను గుర్తించలేకపోవడం.

### Quick Comparison

| Error | మన decision | నిజమైన పరిస్థితి |
|---|---|---|
| Type I | H₀ Reject | H₀ నిజం |
| Type II | H₀ Reject చేయలేదు | H₀ తప్పు |

### PDFలో చూపించిన 4 outcomes

| Decision | Reality | Result |
|---|---|---|
| Reject H₀ | H₀ false | Correct decision |
| Reject H₀ | H₀ true | Type I Error |
| Fail to reject H₀ | H₀ false | Type II Error |
| Fail to reject H₀ | H₀ true | Correct decision |

### Confusion Matrixతో గుర్తుంచుకోండి

| Reality / Prediction | Positive | Negative |
|---|---|---|
| Positive | True Positive | False Negative |
| Negative | False Positive | True Negative |

- False Positive → Type I Error.
- False Negative → Type II Error.

**గుర్తుంచుకునే Trick:**

- Type I = False Alarm.
- Type II = Missed Detection.

---

# 2. 🎯 One-Tailed and Two-Tailed Tests

ఈ topicలో మనం ఒక Hypothesisను ఏ directionలో test చేయాలో నేర్చుకుంటాం.

ముందుగా ఒక example చూద్దాం.

ఒక కాలేజీకి 85% placement rate ఉందని అనుకుందాం.

కొత్తగా ప్రారంభమైన కాలేజీ placement rate 85%తో సమానంగా ఉందా లేదా తెలుసుకోవాలి.

ఈ problemలో రెండు విధాలుగా question అడగవచ్చు.

## 2.1 One-Tailed Test

ఒక particular directionలో మాత్రమే difference ఉందా అని test చేస్తే One-Tailed Test అంటాం.

ఉదాహరణ:

కొత్త కాలేజీ placement rate 85% కంటే ఎక్కువగా ఉందా?

ఇక్కడ మనకు కావాల్సింది increase మాత్రమే.

అందుకే Right-Tailed Test ఉపయోగిస్తాం.

### Right-Tailed Test

```text
                 Normal Curve
                      /\
                    /    \
                  /        \____
                /                \██
              /____________________\

                     Right Tail
```

## Left-Tailed Test

కొత్త కాలేజీ placement rate 85% కంటే తక్కువగా ఉందా?

ఇక్కడ మనకు కావాల్సింది decrease మాత్రమే.

అందుకే Left-Tailed Test ఉపయోగిస్తాం.

```text
        Left Tail
        ██
      __/\
        /  \
      /      \
_____/________\________
```

## 2.2 Two-Tailed Test

ఒక value పెరిగినా లేదా తగ్గినా differenceగా పరిగణిస్తే Two-Tailed Test ఉపయోగిస్తాం.

ఉదాహరణ:

కొత్త కాలేజీ placement rate 85%తో భిన్నంగా ఉందా?

ఇక్కడ:

- 85% కంటే ఎక్కువ ఉన్నా difference.
- 85% కంటే తక్కువ ఉన్నా difference.

అందుకే రెండు tailsను పరిశీలిస్తాం.

```text
       2.5%       95%       2.5%
         ██       /\         ██
           \     /  \       /
            \___/    \_____/
```

### Alpha = 0.05 అయితే

| Test | Significance Distribution |
|---|---|
| One-Tailed | మొత్తం 5% ఒక tailలో |
| Two-Tailed | ఒక్కో tailలో 2.5% |

### ఎప్పుడు ఉపయోగించాలి?

| Question | Test |
|---|---|
| Value పెరిగిందా? | Right-Tailed |
| Value తగ్గిందా? | Left-Tailed |
| Value మారిందా? | Two-Tailed |

**గుర్తుంచుకోండి:** Questionలో direction ఉంటే One-Tailed; ఏ direction అయినా difference కావాలంటే Two-Tailed.

---

# 3. 📊 Confidence Interval

ఇది PDFలో చాలా ముఖ్యమైన topic.

ఒక చిన్న example తీసుకుందాం.

CAT exam రాసిన 25 మంది students sample తీసుకున్నాం.

వారి average score 520 వచ్చింది.

ఇప్పుడు ఒక ప్రశ్న:

మొత్తం students populationలో average score ఖచ్చితంగా 520నా?

అని చెప్పలేం.

ఎందుకంటే మనం మొత్తం populationను పరిశీలించలేదు. Sample మాత్రమే తీసుకున్నాం.

అందుకే ఒక range calculate చేస్తాం.

దానినే Confidence Interval అంటారు.

## Confidence Interval అంటే?

Sample ఆధారంగా Population Parameterకు plausible values rangeను calculate చేయడం.

### 3.1 Point Estimate

Sample నుంచి వచ్చిన ఒక single valueను Point Estimate అంటారు.

ఉదాహరణ:

Sample Mean = 520.

ఇక్కడ 520 అనేది Population Meanకు Point Estimate.

PDFలో కూడా Sample Mean (x̄) ద్వారా Population Mean (μ)ను estimate చేయడాన్ని చూపించారు.

### 3.2 Margin of Error

మన Point Estimate నుంచి ఎంత distance వరకు range ఇవ్వాలో Margin of Error తెలియజేస్తుంది.

### Main Formula

$$
Confidence\ Interval = Point\ Estimate \pm Margin\ of\ Error
$$

### PDFలోని CAT Exam Example

ఇచ్చిన వివరాలు:

- Sample Mean = 520
- Population Standard Deviation = 100
- Sample Size = 25
- Significance Level = 0.05
- Confidence Level = 95%

**Step 1: Z Critical Value**

95% Confidence Levelకు:

$$
Z_{\alpha/2}=1.96
$$

**Step 2: Standard Error**

$$
SE=\frac{\sigma}{\sqrt{n}}
$$

$$
SE=\frac{100}{\sqrt{25}}=20
$$

**Step 3: Margin of Error**

$$
ME=1.96\times20=39.2
$$

**Step 4: Upper Bound**

$$
520+39.2=559.2
$$

**Step 5: Lower Bound**

$$
520-39.2=480.8
$$

<badge color="success">Final Answer</badge>

$$
CI=[480.8,\ 559.2]
$$

### దీని అర్థం ఏమిటి?

ఈ methodను అనేక సార్లు వేర్వేరు samplesపై ఉపయోగిస్తే, వచ్చే 95% Confidence Intervals నిజమైన Population Meanను contain చేస్తాయి.

**గుర్తుంచుకోండి:** Point Estimate ఒక value. Confidence Interval ఒక range.

---

# 4. 📏 Z-Based Confidence Interval vs T-Based Confidence Interval

PDFలో రెండు examples ఉన్నాయి.

వాటిని గమనిస్తే Z మరియు T మధ్య difference చాలా సులభంగా అర్థమవుతుంది.

## 4.1 Z-Based Confidence Interval

Population Standard Deviation తెలిసినప్పుడు Z critical value ఉపయోగిస్తాం.

### Formula

$$
CI=\bar{x}\pm Z_{\alpha/2}
\left(\frac{\sigma}{\sqrt{n}}\right)
$$

### PDF Example

- Sample Mean = 520
- Population SD = 100
- Sample Size = 25
- Confidence Level = 95%

Answer:

$$
CI=[480.8,\ 559.2]
$$

## 4.2 T-Based Confidence Interval

Population Standard Deviation తెలియనప్పుడు Sample Standard Deviation ఉపయోగించి T critical value తీసుకుంటాం.

### Formula

$$
CI=\bar{x}\pm t_{\alpha/2,df}
\left(\frac{s}{\sqrt{n}}\right)
$$

### PDF Example

- Sample Mean = 520
- Sample SD = 80
- Sample Size = 25
- Confidence Level = 95%

**Step 1: Degrees of Freedom**

$$
df=n-1
$$

$$
df=25-1=24
$$

**Step 2: T Critical Value**

$$
t_{0.025,24}\approx2.064
$$

**Step 3: Standard Error**

$$
SE=\frac{80}{\sqrt{25}}=16
$$

**Step 4: Margin of Error**

$$
ME=2.064\times16=33.024
$$

**Step 5: Upper Bound**

$$
520+33.024=553.024
$$

**Step 6: Lower Bound**

$$
520-33.024=486.976
$$

<badge color="success">Final Answer</badge>

$$
CI=[486.976,\ 553.024]
$$

### Z vs T Comparison

| Z-Based | T-Based |
|---|---|
| Population SD known | Population SD unknown |
| Uses σ | Uses s |
| Uses Z critical value | Uses T critical value |
| Normal distribution | Student's t-distribution |

**నా చిన్న Trick:**

- Sigma (σ) తెలిసి ఉంటే → Z.
- Sigma తెలియక Sample SD (s) వాడితే → T.

ఈ selectionకు అవసరమైన distribution మరియు sample assumptionsను కూడా పరిశీలించాలి.

---

# 5. 📐 One-Sample Z-Test

ఇప్పుడు Confidence Interval నుంచి Hypothesis Testingకు వెళ్దాం.

ఒక company product average weight 100 grams అని చెబుతోంది.

మనం ఒక sample తీసుకొని నిజంగా average weight 100 grams ఉందా అని test చేయాలనుకుంటున్నాం.

ఇక్కడ One-Sample Z-Test ఉపయోగించవచ్చు, Population Standard Deviation తెలిసి ఉండి అవసరమైన assumptions సరిపోతే.

### PDFలో చూపించిన One-Sample Z-Test Steps

1. Define Null Hypothesis.
2. Define Alternative Hypothesis.
3. State Alpha.
4. State Decision Rule.
5. Calculate Test Statistic.
6. State the final decision.

### Hypothesis Example

$$
H_0:\mu=100
$$

$$
H_1:\mu\neq100
$$

ఇక్కడ రెండు directionsలో difference చూడాలి కాబట్టి Two-Tailed Test.

### Formula

$$
Z=\frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}
$$

Where:

- x̄ = Sample Mean
- μ₀ = Hypothesized Population Mean
- σ = Population Standard Deviation
- n = Sample Size

### PDFలోని IQ Example

PDFలో ఇచ్చిన వివరాలు:

- Population Mean = 100
- Population SD = 15
- Sample Size = 30
- Alpha = 0.05
- Sample Mean = 140

**Step 1: Hypotheses**

$$
H_0:\mu=100
$$

$$
H_1:\mu\neq100
$$

**Step 2: Alpha**

$$
\alpha=0.05
$$

**Step 3: Critical Values**

Two-Tailed Testకు:

$$
Z_{critical}=\pm1.96
$$

**Step 4: Calculate Z**

$$
Z=\frac{140-100}{15/\sqrt{30}}
$$

$$
Z\approx14.61
$$

**Step 5: Decision**

$$
14.61>1.96
$$

కాబట్టి H₀ను Reject చేస్తాం.

### Result

ఈ sample ఆధారంగా Population Mean 100 అని చెప్పే H₀కు వ్యతిరేకంగా బలమైన evidence ఉంది.

**గుర్తుంచుకోండి:** Z calculated value critical boundary దాటి ఉంటే H₀ను Reject చేస్తాం.

---

# 6. 📏 One-Sample T-Test

ఇప్పుడు Population Standard Deviation తెలియని situation తీసుకుందాం.

ఒక medicine వల్ల intelligence మారిందా లేదా తెలుసుకోవాలనుకుంటున్నాం.

PDFలోని example:

- Population Mean = 100
- Sample Size = 30
- Sample Mean = 140
- Sample Standard Deviation = 20
- Alpha = 0.05

ఇక్కడ Population SD తెలియదు. Sample SD మాత్రమే ఇచ్చారు.

కాబట్టి One-Sample T-Test ఉపయోగిస్తాం.

### Step 1: Hypotheses

$$
H_0:\mu=100
$$

$$
H_1:\mu\neq100
$$

### Step 2: Alpha

$$
\alpha=0.05
$$

### Step 3: Degrees of Freedom

$$
df=n-1=30-1=29
$$

### Step 4: T Critical Value

Two-Tailed Testకు:

$$
t_{critical}\approx\pm2.045
$$

### Step 5: Calculate T

$$
t=\frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

$$
t=\frac{140-100}{20/\sqrt{30}}
$$

$$
t\approx10.95
$$

### Step 6: Decision

$$
10.95>2.045
$$

అందువల్ల H₀ను Reject చేస్తాం.

### Result

ఈ sample ఆధారంగా medicine తర్వాత వచ్చిన Mean 100తో భిన్నంగా ఉందని statistical evidence సూచిస్తోంది.

### Z-Test vs T-Test – Final Comparison

| Z-Test | T-Test |
|---|---|
| Population SD తెలిసినప్పుడు | Population SD తెలియనప్పుడు |
| σ ఉపయోగిస్తాం | s ఉపయోగిస్తాం |
| Z statistic | T statistic |
| Standard Normal distribution | Student's t-distribution |
| Z critical value | T critical value |

---

# 7. 📦 Chi-Square Test

ఇప్పుడు మనం Numerical Data కాకుండా Categorical Data గురించి మాట్లాడుకుందాం.

ఉదాహరణకు:

ఒక పట్టణంలో ప్రజల Age Groups distributionను 2000 Censusలో నమోదు చేశారు.

| Age Group | Population Percentage |
|---|---:|
| Below 18 | 20% |
| 18–35 | 30% |
| Above 35 | 50% |

2010లో 500 మంది individualsను sampleగా తీసుకున్నారు.

Observed Data:

| Age Group | Observed Frequency |
|---|---:|
| Below 18 | 121 |
| 18–35 | 288 |
| Above 35 | 91 |
| Total | 500 |

ఇప్పుడు ప్రశ్న:

2010లో Age Distribution, 2000 Census Distributionతో భిన్నంగా మారిందా?

ఈ ప్రశ్నకు Chi-Square Goodness-of-Fit Test ఉపయోగిస్తాం.

## Chi-Square అంటే ఏమిటి?

Observed Frequency మరియు Expected Frequency మధ్య differenceను measure చేసే statistical test.

### Step 1: Expected Frequencies

Expected Frequency అంటే పాత Population Percentages ప్రకారం మనం ఆశించే సంఖ్య.

Below 18:

$$
E=500\times0.20=100
$$

18–35:

$$
E=500\times0.30=150
$$

Above 35:

$$
E=500\times0.50=250
$$

### Observed vs Expected

| Age Group | Observed (O) | Expected (E) |
|---|---:|---:|
| Below 18 | 121 | 100 |
| 18–35 | 288 | 150 |
| Above 35 | 91 | 250 |

### Step 2: Hypotheses

H₀: 2010 Age Distribution పాత Distributionతో సరిపోతుంది.

H₁: 2010 Age Distribution పాత Distributionతో సరిపోదు.

### Step 3: Alpha

$$
\alpha=0.05
$$

### Step 4: Degrees of Freedom

Goodness-of-Fitలో parameters estimate చేయనప్పుడు:

$$
df=k-1
$$

ఇక్కడ k = 3 categories.

$$
df=3-1=2
$$

### Step 5: Chi-Square Formula

$$
\chi^2=\sum\frac{(O-E)^2}{E}
$$

Values substitute చేద్దాం:

$$
\chi^2=
\frac{(121-100)^2}{100}
+
\frac{(288-150)^2}{150}
+
\frac{(91-250)^2}{250}
$$

$$
\chi^2=4.41+126.96+101.12
$$

$$
\chi^2\approx232.49
$$

### Step 6: Decision

df = 2 మరియు α = 0.05 వద్ద Critical Value సుమారు 5.991.

$$
232.49>5.991
$$

కాబట్టి H₀ను Reject చేస్తాం.

### Result

2010 Sample Age Distribution, 2000 Census Distributionతో సరిపోవడం లేదని evidence సూచిస్తోంది.

**గుర్తుంచుకోండి:** Chi-Square → Observed vs Expected.

---

# 8. 🔗 Covariance

PDFలో Covariance topicను పరిచయం చేశారు.

ఇప్పుడు ఒక సులభమైన exampleతో అర్థం చేసుకుందాం.

ఒక company Advertising Budget పెంచితే Sales కూడా పెరుగుతున్నాయా అని తెలుసుకోవాలి.

రెండు variables:

- X = Advertising Budget
- Y = Sales

ఈ రెండు variables కలిసి ఎలా మారుతున్నాయో Covariance ద్వారా తెలుసుకోవచ్చు.

### Covariance Result

| Covariance | Meaning |
|---|---|
| Positive | రెండు variables సాధారణంగా ఒకే directionలో మారుతాయి |
| Negative | రెండు variables సాధారణంగా opposite directionsలో మారుతాయి |
| Near Zero | Linear co-variation తక్కువగా ఉంటుంది |

### Sample Covariance Formula

$$
Cov(X,Y)=
\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{n-1}
$$

### ఎందుకు ఉపయోగిస్తాం?

- రెండు variables మధ్య joint variation direction తెలుసుకోవడానికి.
- Data Analysisలో relationshipsను పరిశీలించడానికి.
- Correlation అర్థం చేసుకోవడానికి foundationగా.

**గుర్తుంచుకోండి:** Covariance = Variables కలిసి ఎలా మారుతున్నాయి?

---

# 9. 📈 Pearson Correlation

Covariance ద్వారా direction తెలుసుకోవచ్చు.

కానీ రెండు variables మధ్య Linear Relationship ఎంత strongగా ఉందో తెలుసుకోవడానికి Pearson Correlation ఉపయోగిస్తాం.

ఉదాహరణ:

- Study Hours
- Exam Marks

Study Hours పెరిగే కొద్దీ Marks కూడా పెరుగుతున్నాయా?

ఈ relationshipను measure చేయడానికి Pearson Correlation ఉపయోగించవచ్చు.

### Formula

$$
r=\frac{Cov(X,Y)}{s_Xs_Y}
$$

### Result Interpretation

| Correlation | Meaning |
|---|---|
| +1 | Perfect Positive Relationship |
| 0 | No Linear Relationship |
| -1 | Perfect Negative Relationship |

### ఎందుకు ఉపయోగిస్తాం?

- Numerical variables మధ్య Linear Relationship తెలుసుకోవడానికి.
- Feature Analysis చేయడానికి.
- Dataలో patterns గుర్తించడానికి.

**గుర్తుంచుకోండి:** Pearson = Linear Relationship.

---

# 10. 🏅 Spearman Rank Correlation

ఇప్పుడు ఇద్దరు judges ఒక competitionలో studentsకు rankings ఇచ్చారనుకుందాం.

Judge A ఇచ్చిన ranks, Judge B ఇచ్చిన ranksతో ఎంతవరకు match అవుతున్నాయి?

ఇది తెలుసుకోవడానికి Spearman Rank Correlation ఉపయోగిస్తాం.

### Formula

$$
\rho=1-\frac{6\sum d^2}{n(n^2-1)}
$$

Where:

- d = రెండు Ranks మధ్య Difference.
- n = Number of Observations.

ఈ simplified formula tied ranks లేనప్పుడు వర్తిస్తుంది.

### ఎందుకు ఉపయోగిస్తాం?

- Ranking Dataను compare చేయడానికి.
- Rank-based relationship తెలుసుకోవడానికి.
- Monotonic relationshipను measure చేయడానికి.

**గుర్తుంచుకోండి:** Spearman = Ranking Relationship.

---

# 11. ⚖️ F-Test and ANOVA

PDFలో Day 6 topic listలో F-Test (ANOVA)ను పేర్కొన్నారు.

ఈ topicకు సంబంధించిన పూర్తి worked explanation ఈ PDFలో కనిపించడం లేదు. Beginner understanding కోసం చిన్న పరిచయం ఇస్తున్నాను.

## ANOVA అంటే ఏమిటి?

మూడు లేదా అంతకంటే ఎక్కువ groups మధ్య Meansలో significant difference ఉందా అని పరీక్షించడానికి ANOVA ఉపయోగిస్తాం.

### Example

మూడు teaching methods ఉన్నాయి:

- Method A
- Method B
- Method C

ఈ మూడు methodsలో students average marks ఒకేలా ఉన్నాయా లేదా తెలుసుకోవాలి.

అప్పుడు One-Way ANOVA ఉపయోగించవచ్చు.

### Formula

$$
F=\frac{MS_{between}}{MS_{within}}
$$

### Result

ANOVA significant అయితే కనీసం ఒక group Mean భిన్నంగా ఉందని అర్థం. ఏ groups మధ్య difference ఉందో తెలుసుకోవడానికి Post-hoc Tests ఉపయోగిస్తాం.

**గుర్తుంచుకోండి:** ANOVA = Multiple Group Means Comparison.

---

# 12. 🐍 Python Implementation – PDFలోని Z-Test Example

PDF చివర్లో Pythonలో Z-Test implementation చూపించారు.

ఇక్కడ `statsmodels` ఉపయోగించారు.

### Installation

```bash
pip install numpy scipy statsmodels
```

### Example

```python
from statsmodels.stats.weightstats import ztest

# Sample IQ values
data = [
    88, 92, 94, 94, 95, 97, 97, 97, 99, 99,
    105, 109, 109, 109, 110, 112, 112, 113, 114, 115
]

# One-sample test against hypothesized mean 100
z_stat, p_value = ztest(data, value=100)

print("Z Statistic:", z_stat)
print("P-value:", p_value)

alpha = 0.05

if p_value <= alpha:
    print("Reject H0")
else:
    print("Fail to reject H0")
```

### Code Explanation

- `ztest` → Z-test function.
- `data` → Sample observations.
- `value=100` → Test చేయాల్సిన hypothesized mean.
- `z_stat` → Calculated test statistic.
- `p_value` → Statistical test result.
- `alpha` → Significance threshold.

**Important:** ఈ `ztest` function సాధారణంగా sample variability ఆధారంగా standard error estimate చేస్తుంది. కాబట్టి Population SD తెలిసిన classic Z-testతో దీన్ని ఒకటిగా భావించకూడదు. Known Population SD ఉపయోగించే test కావాలంటే దానికి తగిన implementation ఎంచుకోవాలి.

---

# 13. 🧭 ఏ Problemకు ఏ Test ఉపయోగించాలి?

| Problem | Method |
|---|---|
| ఒక claimను test చేయాలి | Hypothesis Testing |
| ఒక directionలో difference చూడాలి | One-Tailed Test |
| రెండు directionsలో difference చూడాలి | Two-Tailed Test |
| Population Meanకు range కావాలి; σ తెలిసి ఉంది | Z Confidence Interval |
| Population Meanకు range కావాలి; σ తెలియదు | T Confidence Interval |
| Population SD తెలిసి Mean test చేయాలి | One-Sample Z-Test |
| Population SD తెలియక Mean test చేయాలి | One-Sample T-Test |
| Categorical frequencies expected distributionతో match అవుతున్నాయా? | Chi-Square Goodness-of-Fit |
| రెండు categorical variables association ఉందా? | Chi-Square Independence |
| Variables కలిసి ఎలా మారుతున్నాయి? | Covariance |
| Numerical variables Linear Relationship | Pearson |
| Ranking Relationship | Spearman |
| Multiple Group Means | ANOVA |

---

# 14. 🧠 One-Minute Quick Revision

| Concept | గుర్తుంచుకోవాల్సిన విషయం |
|---|---|
| Type I Error | True H₀ను Reject చేయడం |
| Type II Error | False H₀ను Reject చేయలేకపోవడం |
| One-Tailed | ఒక direction |
| Two-Tailed | రెండు directions |
| Point Estimate | ఒక single estimated value |
| Margin of Error | Estimate చుట్టూ uncertainty amount |
| Confidence Interval | Plausible range |
| Standard Error | Sample estimate variability |
| Z-Test | Population SD known |
| T-Test | Population SD unknown |
| Chi-Square | Observed vs Expected Frequencies |
| Covariance | Joint variation direction |
| Pearson | Linear relationship |
| Spearman | Rank relationship |
| ANOVA | Multiple group means |

---

# 15. 📝 Self-Practice Questions

ఈ ప్రశ్నలకు సమాధానాలు మీరే ప్రయత్నించండి.

1. Type I Error మరియు Type II Error మధ్య difference ఏమిటి?
2. ఒక company sales పెరిగాయా అని మాత్రమే తెలుసుకోవాలంటే ఏ-tailed test ఎంచుకుంటారు?
3. ఒక company average salary మారిందా అని రెండు directionsలో test చేయాలంటే ఏ test ఎంచుకుంటారు?
4. Confidence Interval ఎందుకు ఉపయోగిస్తాం?
5. Population SD తెలిసినప్పుడు Z-Test ఎందుకు ఉపయోగిస్తాం?
6. Population SD తెలియనప్పుడు T-Test ఎందుకు ఉపయోగిస్తాం?
7. Chi-Square Test ఏ రకమైన Dataకు ఉపయోగిస్తాం?
8. Covariance ఏమి తెలియజేస్తుంది?
9. Pearson మరియు Spearman మధ్య difference ఏమిటి?
10. మూడు teaching methods average marks compare చేయడానికి ఏ test ఉపయోగిస్తాం?

---

# 🎯 FINAL TAKEAWAY

Statistics నేర్చుకునేటప్పుడు formulasను మాత్రమే గుర్తుపెట్టుకోవద్దు.

ప్రతి Problem చూసినప్పుడు ముందుగా ఈ ప్రశ్నలు వేసుకోండి:

1. మనం ఏ విషయాన్ని తెలుసుకోవాలనుకుంటున్నాం?
2. Data Numericalనా, Categoricalనా?
3. Population Standard Deviation తెలుసా?
4. ఒక groupనా, రెండు groupsనా, మూడు లేదా అంతకంటే ఎక్కువ groupsనా?
5. మనం range కావాలనుకుంటున్నామా, hypothesis test చేయాలనుకుంటున్నామా?

ఈ ప్రశ్నలకు సమాధానాలు తెలిస్తే సరైన Statistical Method ఎంచుకోవడం సులభమవుతుంది.

**CONCEPT → PURPOSE → WHEN TO USE → FORMULA → NUMERICAL EXAMPLE → PYTHON → INTERPRETATION**

> 🧠 Statistics అనేది formulas కంఠస్థం చేయడం కాదు. Data చూసి సరైన question అడగడం, సరైన method ఎంచుకోవడం, వచ్చిన resultను అర్థం చేసుకోవడం.

---

## 📌 PDF Coverage Note

ఈ READMEలో PDFలోని ముఖ్యమైన topics మరియు examplesను beginner-friendly Teluguలో వివరించాను.

- Pages 1–10: Type I/II Errors, One-Tailed and Two-Tailed Tests.
- Pages 11–24: Confidence Intervals, Z-Based and T-Based Intervals.
- Pages 25–39: One-Sample Z-Test and One-Sample T-Test.
- Pages 40–51: Chi-Square Test and Census Age Distribution example.
- Pages 40 and 53–55: Covariance, correlation topics, and Python Z-test demonstration.
- F-Test and ANOVA: PDF topic listలో ఉన్నాయి; పూర్తి worked lesson మాత్రం ఈ PDFలో కనిపించలేదు.

**గమనిక:** Covariance, Pearson, Spearman, F-Test, ANOVAలకు ఇచ్చిన beginner explanations పరిచయ స్థాయి వివరణలు. PDFలో వీటికి పూర్తి numerical worked examples అందుబాటులో లేవు.