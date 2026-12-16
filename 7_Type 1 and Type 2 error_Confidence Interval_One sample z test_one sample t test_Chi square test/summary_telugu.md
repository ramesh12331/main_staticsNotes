# 📚 STATISTICS – WHAT IS THE USE & HOW TO USE (తెలుగులో)

> **Goal:** Statisticsలో ప్రతి concept ఎందుకు ఉపయోగిస్తాం? ఎప్పుడు ఉపయోగించాలి? Real-worldలో ఎలా ఉపయోగించాలి? అనే విషయాలను సులభమైన తెలుగులో అర్థం చేసుకోవడం.

---

# 1. 📌 Introduction to Statistics

## What is Statistics?

Statistics అంటే Dataను collect చేయడం, organize చేయడం, analyze చేయడం, interpret చేయడం ద్వారా సరైన నిర్ణయాలు తీసుకోవడం.

**ఉదాహరణ:**

ఒక కంపెనీలో 1,000 మంది employees ఉన్నారు. అందరి salaries పరిశీలించడం కష్టం. అందులో 100 మంది salaries తీసుకొని average salary తెలుసుకోవచ్చు.

ఇక్కడ Statistics ఉపయోగపడుతుంది.

### What is the use?

- పెద్ద మొత్తంలో Dataను అర్థం చేసుకోవడానికి.
- Dataలో patterns గుర్తించడానికి.
- సరైన decisions తీసుకోవడానికి.
- Machine Learningలో Dataను అర్థం చేసుకోవడానికి.
- Predictions మరియు analysisకు పునాది అందించడానికి.

### How to use?

1. Data collect చేయాలి.
2. Dataను organize చేయాలి.
3. Statistical methods ఉపయోగించాలి.
4. Resultsను interpret చేయాలి.
5. సరైన conclusions తీసుకోవాలి.

---

# 2. 👥 Population and Sample

## Population అంటే ఏమిటి?

మనము study చేయాలనుకునే మొత్తం groupను Population అంటారు.

## Sample అంటే ఏమిటి?

Population నుంచి select చేసుకున్న చిన్న groupను Sample అంటారు.

### Example

ఒక కాలేజీలో 1,000 మంది students ఉన్నారు.

- Population = 1,000 students
- Sample = 100 students

### What is the use?

మొత్తం Populationను పరిశీలించడం కష్టమైనప్పుడు Sample ఉపయోగిస్తాం.

### How to use?

ఉదాహరణకు, ఒక కాలేజీ students average marks తెలుసుకోవాలనుకుంటే:

1. 1,000 మంది studentsను Populationగా తీసుకోవాలి.
2. అందులో 100 మందిని Sampleగా select చేయాలి.
3. వారి marks calculate చేయాలి.
4. Sample results ఆధారంగా Population గురించి అంచనా వేయాలి.

**Real-world applications:**
- Customer surveys
- Medical research
- Employee salary analysis
- Student performance analysis

---

# 3. 🎯 Estimation

## What is Estimation?

Sample data ఉపయోగించి Populationలో తెలియని valueను అంచనా వేయడాన్ని Estimation అంటారు.

### Example

ఒక కంపెనీలో 5,000 మంది employees ఉన్నారు. అందరి average salary తెలియదు.

100 మంది employees sample తీసుకొని average salary calculate చేస్తాం.

ఆ Sample Mean ఉపయోగించి Population Meanను estimate చేస్తాం.

### What is the use?

- తెలియని Population Meanను అంచనా వేయడానికి.
- Customer spending అంచనా వేయడానికి.
- Sales మరియు revenue analysis చేయడానికి.
- Survey results ఆధారంగా Population values తెలుసుకోవడానికి.

### How to use?

1. Population నుంచి Sample తీసుకోవాలి.
2. Sample Mean calculate చేయాలి.
3. దాన్ని Population Meanకు estimateగా ఉపయోగించాలి.
4. అవసరమైతే Confidence Interval calculate చేయాలి.

---

# 4. 🧪 Hypothesis Testing

## What is Hypothesis Testing?

ఒక claim నిజమా కాదా అని Sample Data ఆధారంగా పరీక్షించడాన్ని Hypothesis Testing అంటారు.

### Example

ఒక కంపెనీ తన product battery life 10 hours అని చెబుతోంది.

మనము కొన్ని products test చేసి ఆ claimను పరిశీలించాలనుకుంటున్నాం.

ఇక్కడ Hypothesis Testing ఉపయోగిస్తాం.

### What is the use?

- ఒక claimను పరీక్షించడానికి.
- రెండు groups మధ్య difference ఉందో లేదో తెలుసుకోవడానికి.
- ఒక కొత్త treatment లేదా product ప్రభావాన్ని పరిశీలించడానికి.
- Business decisionsకు statistical evidence అందించడానికి.

### How to use?

1. Null Hypothesis (H₀) define చేయాలి.
2. Alternative Hypothesis (H₁) define చేయాలి.
3. Significance Level (α) choose చేయాలి.
4. సరైన Statistical Test select చేయాలి.
5. Test Statistic మరియు P-value calculate చేయాలి.
6. Result interpret చేయాలి.

## Null Hypothesis (H₀)

Default assumption.

Example: Average battery life = 10 hours.

## Alternative Hypothesis (H₁)

Null Hypothesisకు వ్యతిరేకమైన claim.

Example: Average battery life ≠ 10 hours.

---

# 5. 🔍 P-value and Significance Level

## What is P-value?

H₀ నిజమని అనుకున్నప్పుడు, మనకు వచ్చిన result అంత extremeగా లేదా అంతకంటే extremeగా వచ్చే probabilityనే P-value అంటారు.

### What is the use?

Hypothesis Testingలో H₀కు వ్యతిరేకంగా ఎంత evidence ఉందో అర్థం చేసుకోవడానికి ఉపయోగిస్తాం.

### How to use?

P-valueను Significance Levelతో compare చేయాలి.

| Condition | Decision |
|---|---|
| P-value ≤ α | Reject H₀ |
| P-value > α | Fail to reject H₀ |

Example:

- Alpha = 0.05
- P-value = 0.02

0.02 ≤ 0.05 కాబట్టి H₀ను Reject చేస్తాం.

**Remember:** P-value చిన్నగా ఉంటే H₀కు వ్యతిరేకంగా evidence ఎక్కువగా ఉంటుంది.

---

# 6. ⚠️ Type I and Type II Errors

Hypothesis Testingలో రెండు రకాల mistakes జరగవచ్చు.

| Error | Meaning | Simple example |
|---|---|---|
| Type I Error | True H₀ను Reject చేయడం | నిజంగా సమస్య లేనప్పుడు సమస్య ఉందని చెప్పడం |
| Type II Error | False H₀ను Reject చేయలేకపోవడం | సమస్య ఉన్నప్పటికీ గుర్తించకపోవడం |

### What is the use?

Statistical decisions తీసుకునేటప్పుడు తప్పులు జరిగే అవకాశాన్ని అర్థం చేసుకోవడానికి ఉపయోగిస్తాం.

### How to use?

- Type I Errorను control చేయడానికి Significance Level (α) ఉపయోగిస్తాం.
- Type II Errorను తగ్గించడానికి Sample Size, Test Power వంటి అంశాలను పరిశీలిస్తాం.

---

# 7. 📊 Confidence Interval

## What is Confidence Interval?

Population Parameterకు సంబంధించిన plausible values rangeను Confidence Interval అంటారు.

### Example

ఒక Sample ఆధారంగా average salary ₹40,000 అని estimate చేశాం.

95% Confidence Interval:

₹38,000 – ₹42,000.

### What is the use?

- Population Meanకు range estimate చేయడానికి.
- Survey resultsలో uncertainty అర్థం చేసుకోవడానికి.
- Business researchలో estimatesను అర్థం చేసుకోవడానికి.
- Statistical resultsకు uncertainty చూపించడానికి.

### How to use?

1. Sample Mean calculate చేయాలి.
2. Standard Error calculate చేయాలి.
3. Confidence Level select చేయాలి.
4. Critical Value తీసుకోవాలి.
5. Confidence Interval calculate చేయాలి.

### Formula

$$
CI = \bar{x} \pm Z_{\alpha/2}\frac{\sigma}{\sqrt{n}}
$$

**Remember:** Confidence Interval = Estimate ± Margin of Error.

---

# 8. 📏 Standard Error

## What is Standard Error?

Sample Statistic repeated samplesలో ఎంత variability చూపిస్తుందో Standard Error తెలియజేస్తుంది.

### Formula

$$
SE = \frac{s}{\sqrt{n}}
$$

### What is the use?

- Sample Mean ఎంత stableగా ఉందో అర్థం చేసుకోవడానికి.
- Confidence Interval calculate చేయడానికి.
- Hypothesis Testingలో ఉపయోగించడానికి.
- Sample Size ప్రభావాన్ని అర్థం చేసుకోవడానికి.

### How to use?

Example:

- Sample Standard Deviation = 20
- Sample Size = 100

$$
SE = \frac{20}{\sqrt{100}}
$$

$$
SE = \frac{20}{10} = 2
$$

**Result:** Standard Error = 2.

---

# 9. 📐 Z-Test

## What is Z-Test?

Population Standard Deviation తెలిసినప్పుడు, సరైన assumptions కింద Population Meanను test చేయడానికి Z-Test ఉపయోగిస్తాం.

### What is the use?

- Sample Meanను Hypothesized Population Meanతో compare చేయడానికి.
- పెద్ద Sampleలలో suitable conditions ఉన్నప్పుడు mean testing చేయడానికి.
- Statistical significance తెలుసుకోవడానికి.

### How to use?

Example:

ఒక company product average weight 100 grams అని చెబుతోంది.

మనము sample తీసుకొని actual average weight 100 gramsతో significantly differentగా ఉందో లేదో test చేయాలి.

అప్పుడు Z-Test ఉపయోగించవచ్చు, Population Standard Deviation తెలిసి assumptions satisfy అయితే.

### Formula

$$
Z = \frac{\bar{x}-\mu_0}{\sigma/\sqrt{n}}
$$

**Remember:** Z-Test → Population Standard Deviation known.

---

# 10. 📏 T-Test

## What is T-Test?

Population Standard Deviation తెలియనప్పుడు, Sample Standard Deviation ఉపయోగించి Population Meanను test చేయడానికి T-Test ఉపయోగిస్తాం.

### What is the use?

- Sample Meanను ఒక Hypothesized Meanతో compare చేయడానికి.
- Small Sample dataలో suitable assumptionsతో testing చేయడానికి.
- Before-and-after measurements compare చేయడానికి.
- రెండు independent groups మధ్య Mean difference తెలుసుకోవడానికి.

### How to use?

Example:

ఒక training program ముందు, తర్వాత employees performance scores తీసుకున్నాం.

Training వల్ల performance మారిందో లేదో తెలుసుకోవడానికి Paired T-Test ఉపయోగించవచ్చు.

### Formula

$$
t = \frac{\bar{x}-\mu_0}{s/\sqrt{n}}
$$

Degrees of Freedom:

$$
df = n-1
$$

**Remember:** T-Test → Population Standard Deviation unknown.

---

# 11. 📦 Chi-Square Test

## What is Chi-Square Test?

Categorical Dataలో observed frequencies మరియు expected frequencies మధ్య differenceను పరీక్షించడానికి Chi-Square ఉపయోగిస్తాం.

### What is the use?

- Categorical Data analysis చేయడానికి.
- రెండు categorical variables మధ్య association ఉందో లేదో తెలుసుకోవడానికి.
- Observed distribution expected distributionకు సరిపోతుందో లేదో పరీక్షించడానికి.

### How to use?

Example:

ఒక shopping websiteలో customers ఉపయోగించే payment methods:

- UPI
- Credit Card
- Debit Card
- Cash on Delivery

Customers payment preference expected distributionతో match అవుతుందో లేదో తెలుసుకోవడానికి Chi-Square Goodness-of-Fit Test ఉపయోగించవచ్చు.

### Formula

$$
\chi^2 = \sum \frac{(O-E)^2}{E}
$$

Where:

- O = Observed Frequency
- E = Expected Frequency

**Remember:** Chi-Square → Categorical Frequencies.

---

# 12. 🔗 Covariance

## What is Covariance?

రెండు variables కలిసి ఎలా మారుతున్నాయో Covariance తెలియజేస్తుంది.

### What is the use?

- రెండు variables మధ్య direction of variation తెలుసుకోవడానికి.
- Financial Dataలో variables ఎలా కలిసి మారుతున్నాయో పరిశీలించడానికి.
- Correlation అర్థం చేసుకోవడానికి foundationగా ఉపయోగించడానికి.

### How to use?

Example:

ఒక companyలో Advertising Budget మరియు Sales Data ఉన్నాయి.

- Advertising పెరిగినప్పుడు Sales కూడా పెరుగుతున్నాయా?
- Advertising పెరిగినప్పుడు Sales తగ్గుతున్నాయా?

ఈ రెండు variables ఎలా కలిసి మారుతున్నాయో Covariance ద్వారా తెలుసుకోవచ్చు.

### Formula

$$
Cov(X,Y) =
\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{n-1}
$$

### Interpretation

| Result | Meaning |
|---|---|
| Positive | Variables సాధారణంగా ఒకే directionలో మారుతాయి |
| Negative | Variables సాధారణంగా opposite directionsలో మారుతాయి |
| Near Zero | Linear co-variation తక్కువగా ఉంటుంది |

**Remember:** Covariance → Direction of joint variation.

---

# 13. 📈 Pearson Correlation

## What is Pearson Correlation?

రెండు Numerical Variables మధ్య Linear Relationship ఎంత బలంగా ఉంది, ఏ directionలో ఉంది అనేది Pearson Correlation తెలియజేస్తుంది.

### What is the use?

- రెండు Numerical Variables మధ్య Linear Relationship తెలుసుకోవడానికి.
- Feature Relationships analyze చేయడానికి.
- Machine Learningలో Feature Analysis చేయడానికి.
- Dataలో relationships గుర్తించడానికి.

### How to use?

Example:

ఒక datasetలో:

- Study Hours
- Exam Marks

Study Hours పెరిగే కొద్దీ Marks కూడా పెరుగుతున్నాయా అని Pearson Correlation ఉపయోగించి పరిశీలించవచ్చు.

### Formula

$$
r = \frac{Cov(X,Y)}{s_Xs_Y}
$$

### Interpretation

| Value | Meaning |
|---|---|
| +1 | Perfect Positive Correlation |
| 0 | No Linear Correlation |
| -1 | Perfect Negative Correlation |

**Remember:** Pearson → Linear Relationship.

---

# 14. 🏅 Spearman Rank Correlation

## What is Spearman Correlation?

రెండు variables మధ్య Rank ఆధారంగా Monotonic Relationshipను measure చేస్తుంది.

### What is the use?

- Rank Data analysis చేయడానికి.
- Variables మధ్య monotonic relationship తెలుసుకోవడానికి.
- Dataలో outliers ఉన్నప్పుడు Pearsonకు alternativeగా పరిశీలించడానికి.
- Non-normal dataలో suitable సందర్భాల్లో relationship measure చేయడానికి.

### How to use?

Example:

ఒక competitionలో studentsకు రెండు judges rankings ఇచ్చారు.

రెండు judges rankings ఎంతవరకు similarగా ఉన్నాయో Spearman Correlation ఉపయోగించి తెలుసుకోవచ్చు.

### Formula

$$
\rho = 1-\frac{6\sum d^2}{n(n^2-1)}
$$

Where:

- d = Difference between ranks
- n = Number of observations

ఈ simplified formula tied ranks లేనప్పుడు ఉపయోగిస్తారు.

**Remember:** Spearman → Rank Relationship.

---

# 15. ⚖️ F-Test and ANOVA

## What is ANOVA?

ANOVA అంటే Analysis of Variance.

మూడు లేదా అంతకంటే ఎక్కువ groups మధ్య Mean values సమానంగా ఉన్నాయా లేదా అని test చేయడానికి ఉపయోగిస్తాం.

### What is the use?

- Multiple groupsను compare చేయడానికి.
- Different teaching methods ప్రభావం తెలుసుకోవడానికి.
- Different marketing campaigns performance compare చేయడానికి.
- Multiple treatments results analyze చేయడానికి.

### How to use?

Example:

మూడు teaching methods ఉపయోగించి మూడు student groupsకు training ఇచ్చారు.

వారి average marks మధ్య significant difference ఉందో లేదో తెలుసుకోవడానికి One-Way ANOVA ఉపయోగించవచ్చు.

### Formula

$$
F = \frac{MS_{between}}{MS_{within}}
$$

**Remember:** ANOVA → Compare 3 or more group means.

**Important:** ANOVA significant result వస్తే కనీసం ఒక group mean వేరుగా ఉందని తెలుస్తుంది. ఏ groups మధ్య difference ఉందో తెలుసుకోవడానికి Post-hoc Tests అవసరం.

---

# 16. 🧭 Which Statistical Method Should I Use?

| Your Problem | Use This Method |
|---|---|
| Population Mean estimate చేయాలి | Estimation |
| ఒక claim test చేయాలి | Hypothesis Testing |
| Population SD తెలిసినప్పుడు Mean test చేయాలి | Z-Test |
| Population SD తెలియనప్పుడు Mean test చేయాలి | T-Test |
| Categorical frequencies compare చేయాలి | Chi-Square |
| రెండు categorical variables association తెలుసుకోవాలి | Chi-Square Independence |
| Numerical variables Linear Relationship తెలుసుకోవాలి | Pearson |
| Rank-based relationship తెలుసుకోవాలి | Spearman |
| మూడు లేదా ఎక్కువ group means compare చేయాలి | ANOVA |
| రెండు variables కలిసి ఎలా మారుతున్నాయో తెలుసుకోవాలి | Covariance |
| Population Meanకు plausible range కావాలి | Confidence Interval |

---

# 17. 🐍 How to Use Statistics in Machine Learning?

Statistics Machine Learningలో చాలా ముఖ్యమైన foundation.

### Example: Student Marks Prediction

మన దగ్గర ఈ Dataset ఉందనుకుందాం:

| Student | Study Hours | Sleep Hours | Marks |
|---|---:|---:|---:|
| A | 2 | 6 | 45 |
| B | 4 | 7 | 60 |
| C | 6 | 8 | 75 |
| D | 8 | 7 | 88 |
| E | 10 | 8 | 95 |

### Step 1: Understand Data

Mean, Median, Standard Deviation ఉపయోగించి Dataను అర్థం చేసుకోవాలి.

### Step 2: Find Relationships

Study Hours మరియు Marks మధ్య relationship తెలుసుకోవడానికి Pearson Correlation ఉపయోగించవచ్చు.

### Step 3: Find Unusual Values

IQR లేదా Z-score వంటి methodsతో potential outliers గుర్తించవచ్చు.

### Step 4: Feature Analysis

Features మధ్య relationships మరియు distributionsను analyze చేయాలి.

### Step 5: Build Machine Learning Model

Data preparation తర్వాత Linear Regression వంటి Machine Learning algorithm ఉపయోగించి Marks predict చేయవచ్చు.

### Overall Workflow

```text
          RAW DATA
              |
              v
       DATA UNDERSTANDING
              |
              v
          STATISTICS
              |
       +------+------+
       |             |
    DESCRIPTIVE   INFERENTIAL
    STATISTICS    STATISTICS
       |             |
       +------+------+
              |
              v
       DATA ANALYSIS
              |
              v
      FEATURE PREPARATION
              |
              v
       MACHINE LEARNING
              |
              v
          PREDICTION
```

---

# 18. 🧠 Final Quick Revision

| Concept | What is the use? | How to remember? |
|---|---|---|
| Population | Entire group study | Whole group |
| Sample | Smaller group analysis | Part of population |
| Estimation | Unknown value estimate | Estimate |
| Hypothesis Testing | Test a claim | Test |
| P-value | Evidence against H₀ | Compare with alpha |
| Confidence Interval | Estimate a range | Range |
| Standard Error | Estimate variability | Sample statistic spread |
| Z-Test | Mean test with known population SD | Known SD |
| T-Test | Mean test with unknown population SD | Unknown SD |
| Chi-Square | Categorical frequencies | Observed vs Expected |
| Covariance | Joint variation direction | Together |
| Pearson | Linear relationship | Numerical values |
| Spearman | Rank relationship | Ranking |
| ANOVA | Compare multiple group means | 3 or more groups |

---

# 19. 📝 How Should I Practice?

For every Statistics concept, follow this order:

1. **What is it?** – Definition తెలుసుకోండి.
2. **Why use it?** – Purpose అర్థం చేసుకోండి.
3. **When to use it?** – Situation గుర్తించండి.
4. **Formula** – Formula నేర్చుకోండి.
5. **Numerical Example** – చేతితో problem solve చేయండి.
6. **Python Implementation** – Code రాయండి.
7. **Interpretation** – Result అర్థం చేసుకోండి.
8. **Real-world Application** – Practical datasetపై ఉపయోగించండి.

---

# 🎯 Final Takeaway

**Statistics = Understanding Data**

**Machine Learning = Learning Patterns from Data**

Statistics నేర్చుకోవడం వల్ల Dataలో ఏమి జరుగుతోంది, variables మధ్య relationships ఏమిటి, results ఎంత reliableగా ఉన్నాయి అనే విషయాలు అర్థం చేసుకోగలుగుతారు.

> 🧠 Concept → Purpose → When to Use → Formula → Numerical Example → Python → Real-world Application.

**ఈ క్రమంలో ప్రతి concept నేర్చుకుంటే Statisticsను Machine Learning projectsలో practicalగా ఉపయోగించగలుగుతారు.**