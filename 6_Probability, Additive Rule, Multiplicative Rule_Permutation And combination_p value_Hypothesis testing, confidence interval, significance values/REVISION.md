# 📘 Statistics & Naive Bayes – Final Summary README

## 1. Complete Concept Summary Table

| No. | Concept | Meaning | Why do we use it? | Important Formula |
|---:|---|---|---|---|
| 1 | Probability | ఒక సంఘటన జరిగే అవకాశం | Event probability తెలుసుకోవడానికి | `P(A) = Favorable / Total` |
| 2 | Addition Rule | A లేదా B జరిగే అవకాశం | Either event probability | `P(A∪B) = P(A)+P(B)-P(A∩B)` |
| 3 | Multiplication Rule | A మరియు B రెండూ జరిగే అవకాశం | Joint probability | `P(A∩B) = P(A) × P(B)` (Independent) |
| 4 | Conditional Probability | A జరిగినప్పుడు B జరిగే అవకాశం | Given condition probability | `P(B\|A) = P(A∩B)/P(A)` |
| 5 | Permutation | వస్తువులను క్రమంలో అమర్చడం | Order matters | `nPr = n!/(n-r)!` |
| 6 | Combination | వస్తువులను ఎంచుకోవడం | Order doesn't matter | `nCr = n!/[r!(n-r)!]` |
| 7 | Covariance | రెండు variables కలిసి ఎలా మారుతున్నాయి? | Direction తెలుసుకోవడానికి | `Cov(X,Y) = E[(X-μx)(Y-μy)]` |
| 8 | Pearson Correlation | Linear relationship strength | Linear relationship measure | `r = Cov(X,Y)/(σxσy)` |
| 9 | Spearman Correlation | Rank-based relationship | Monotonic relationship measure | `ρ = 1 - 6Σd²/[n(n²-1)]` |
| 10 | Hypothesis Testing | ఒక claim ను data ఆధారంగా పరీక్షించడం | Statistical decisions | Depends on test |
| 11 | Null Hypothesis (H₀) | Difference/effect లేదనే ప్రారంభ claim | Baseline assumption | — |
| 12 | Alternative Hypothesis (H₁) | Difference/effect ఉందనే claim | Research claim | — |
| 13 | P-value | H₀ నిజమని భావించినప్పుడు observed result లేదా అంతకంటే extreme result వచ్చే probability | Evidence against H₀ అంచనా | Compare with α |
| 14 | Alpha (α) | ముందుగా నిర్ణయించే significance level | Type I error threshold | Commonly `0.05` |
| 15 | Confidence Interval | Population parameter కోసం అంచనా range | Uncertainty అర్థం చేసుకోవడానికి | `Estimate ± Margin of Error` |
| 16 | One-Sample T-Test | ఒక sample mean ను ఒక population/reference mean తో పోల్చడం | Mean difference test | `t = (x̄-μ₀)/(s/√n)` |
| 17 | Naive Bayes | Bayes theorem ఆధారంగా classification algorithm | Class prediction | `P(A\|B)=P(B\|A)P(A)/P(B)` |

---

## 2. Probability – Quick Revision

| Rule | When to Use | Formula |
|---|---|---|
| Basic Probability | ఒక event probability | `P(A)=Favorable/Total` |
| Addition – Mutually Exclusive | రెండు events కలిసి జరగలేనప్పుడు | `P(A∪B)=P(A)+P(B)` |
| Addition – Non-Mutually Exclusive | Events overlap అయినప్పుడు | `P(A∪B)=P(A)+P(B)-P(A∩B)` |
| Multiplication – Independent | ఒక event మరొకదానిపై ఆధారపడనప్పుడు | `P(A∩B)=P(A)P(B)` |
| Multiplication – Dependent | ఒక event మరొకదానిపై ఆధారపడినప్పుడు | `P(A∩B)=P(A)P(B\|A)` |
| Conditional Probability | ఒక condition ఇచ్చినప్పుడు | `P(B\|A)=P(A∩B)/P(A)` |

### Permutation vs Combination

| Permutation | Combination |
|---|---|
| Order matters | Order doesn't matter |
| Arrangement | Selection |
| `nPr=n!/(n-r)!` | `nCr=n!/[r!(n-r)!]` |
| Example: Race ranking | Example: Team selection |

**Memory Trick:**
- Permutation = Position / Arrangement.
- Combination = Choosing / Selection.

---

## 3. Covariance vs Correlation

| Feature | Covariance | Pearson | Spearman |
|---|---|---|---|
| Purpose | Direction of joint movement | Linear relationship | Rank-based monotonic relationship |
| Output | Any numerical value | -1 to +1 | -1 to +1 |
| Units | Has units | No units | No units |
| Relationship | Positive / Negative | Positive / Negative | Positive / Negative |
| Best for | Joint variation | Linear data relationship | Ranked or monotonic data |
| Outlier sensitivity | Can be sensitive | Sensitive | Often less sensitive |

### Correlation Interpretation

| Value | Meaning |
|---:|---|
| +1 | Perfect positive correlation |
| +0.8 | Strong positive correlation |
| +0.5 | Moderate positive correlation |
| 0 | No linear correlation |
| -0.5 | Moderate negative correlation |
| -0.8 | Strong negative correlation |
| -1 | Perfect negative correlation |

**Remember:** Correlation does not imply causation.

---

## 4. Hypothesis Testing – Complete Decision Table

| Concept | Meaning | Example |
|---|---|---|
| H₀ | Null Hypothesis | Average marks = 60 |
| H₁ | Alternative Hypothesis | Average marks > 60 |
| Alpha (α) | Significance threshold | 0.05 |
| P-value | Evidence against H₀ | 0.02 |
| Reject H₀ | Evidence is statistically significant at chosen α | p ≤ α |
| Fail to Reject H₀ | Evidence is insufficient to reject H₀ | p > α |

### P-value vs Alpha

| Condition | Decision | Meaning |
|---|---|---|
| `p-value ≤ 0.05` | Reject H₀ | Statistically significant |
| `p-value > 0.05` | Fail to Reject H₀ | Not statistically significant |

### Example

- Alpha = 0.05
- P-value = 0.02

Since `0.02 < 0.05`, Reject H₀.

**Important:**
- P-value అనేది H₀ నిజమయ్యే probability కాదు.
- Fail to Reject H₀ అంటే H₀ నిజమని నిరూపించినట్లు కాదు.
- Alpha అనేది test ప్రారంభించే ముందు నిర్ణయిస్తాము.
- P-value అనేది sample data ఆధారంగా calculate అవుతుంది.

---

## 5. Confidence Interval – Quick Revision

| Confidence Level | Alpha | Two-Tailed Tail Area |
|---|---:|---:|
| 80% | 0.20 | 10% each tail |
| 90% | 0.10 | 5% each tail |
| 95% | 0.05 | 2.5% each tail |
| 99% | 0.01 | 0.5% each tail |

### Formula

For a one-sample t confidence interval:

`CI = x̄ ± t* × (s/√n)`

Where:

| Symbol | Meaning |
|---|---|
| x̄ | Sample mean |
| t* | Critical t-value |
| s | Sample standard deviation |
| n | Sample size |
| s/√n | Standard Error |

**Remember:** Confidence Interval = Estimate + Uncertainty Range.

A 95% confidence level means that, under the repeated-sampling method, 95% of intervals constructed this way would contain the true population parameter.

---

## 6. Statistical Tests – When to Use?

| Test | When to Use | Example |
|---|---|---|
| One-Sample T-Test | One sample mean vs reference mean | Class average vs school average |
| Independent Two-Sample T-Test | Two independent group means | Class A vs Class B |
| Paired T-Test | Same subjects before and after | Before training vs after training |
| Z-Test | Mean/proportion test under suitable conditions | Large-sample proportion test |
| Chi-Square Test | Categorical variable association or goodness of fit | Gender vs product preference |
| ANOVA | Compare 3 or more group means | Marks across 3 classes |

**Note:** Test selection depends on data type, study design, assumptions, and sample characteristics.

---

## 7. Naive Bayes – Quick Revision

| Concept | Meaning |
|---|---|
| Naive Bayes | Supervised classification algorithm |
| Bayes Theorem | Updates probability using evidence |
| Prior | Initial probability of a class |
| Likelihood | Probability of evidence given a class |
| Evidence | Overall probability of observed data |
| Posterior | Updated probability after evidence |
| Naive Assumption | Features are conditionally independent given the class |

### Bayes Theorem

`P(A|B) = [P(B|A) × P(A)] / P(B)`

### Naive Bayes Types

| Algorithm | Data Type | Example |
|---|---|---|
| GaussianNB | Continuous numerical features | Measurements |
| MultinomialNB | Counts / frequencies | Text classification |
| BernoulliNB | Binary features | Word present or absent |

### Where is Naive Bayes Used?

- Email spam detection
- Sentiment analysis
- News classification
- Document categorization
- Text classification

**Memory Trick:** Naive Bayes = Probability + Classification.

---

## 8. Python Libraries – Quick Reference

| Library | Function | Purpose |
|---|---|---|
| NumPy | `np.mean()` | Mean |
| NumPy | `np.std()` | Standard deviation |
| NumPy | `np.cov()` | Covariance |
| Pandas | `df.corr()` | Correlation matrix |
| SciPy | `pearsonr()` | Pearson correlation |
| SciPy | `spearmanr()` | Spearman correlation |
| SciPy | `ttest_1samp()` | One-sample T-Test |
| SciPy | `ttest_ind()` | Independent T-Test |
| SciPy | `ttest_rel()` | Paired T-Test |
| SciPy | `chi2_contingency()` | Chi-Square Test |
| SciPy | `f_oneway()` | One-way ANOVA |
| Scikit-learn | `GaussianNB()` | Gaussian Naive Bayes |
| Scikit-learn | `MultinomialNB()` | Multinomial Naive Bayes |
| Scikit-learn | `BernoulliNB()` | Bernoulli Naive Bayes |

### Installation

```bash
pip install numpy pandas scipy matplotlib seaborn scikit-learn
```

---

## 9. One-Line Memory Tricks

| Concept | Easy Way to Remember |
|---|---|
| Probability | Chance of an event |
| Addition Rule | A OR B |
| Multiplication Rule | A AND B |
| Conditional Probability | Probability with a condition |
| Permutation | Arrangement – Order matters |
| Combination | Selection – Order doesn't matter |
| Covariance | Direction of joint movement |
| Pearson | Linear relationship |
| Spearman | Rank relationship |
| H₀ | No effect / no difference claim |
| H₁ | Effect / difference claim |
| Alpha | Pre-decided threshold |
| P-value | Evidence against H₀ |
| Confidence Interval | Estimated range |
| T-Test | Compare means |
| Naive Bayes | Predict class using probability |

---

## 10. Final Learning Flow

```text
PROBABILITY
    ↓
PROBABILITY RULES
    ↓
CONDITIONAL PROBABILITY
    ↓
PERMUTATION & COMBINATION
    ↓
COVARIANCE & CORRELATION
    ↓
HYPOTHESIS TESTING
    ↓
NULL & ALTERNATIVE HYPOTHESIS
    ↓
ALPHA & P-VALUE
    ↓
CONFIDENCE INTERVAL
    ↓
STATISTICAL TESTS
    ↓
NAIVE BAYES
    ↓
MACHINE LEARNING CLASSIFICATION
```

## 11. Final Interview Revision

| Question | Short Answer |
|---|---|
| What is Probability? | Measure of the chance of an event occurring. |
| What is Conditional Probability? | Probability of an event given another event. |
| Difference between Permutation and Combination? | Permutation considers order; combination does not. |
| What is Covariance? | Measures how two variables vary together. |
| What is Correlation? | Measures strength and direction of a relationship. |
| Difference between Pearson and Spearman? | Pearson measures linear association; Spearman measures rank-based monotonic association. |
| What is Hypothesis Testing? | A statistical method for evaluating a claim using sample data. |
| What is H₀? | Null hypothesis. |
| What is H₁? | Alternative hypothesis. |
| What is Alpha? | Predefined significance level. |
| What is P-value? | Probability of results at least as extreme as observed, assuming H₀ is true. |
| What is Confidence Interval? | An interval estimation method for a population parameter. |
| What is a T-Test? | A test used to compare means. |
| What is Naive Bayes? | A probabilistic supervised classification algorithm. |
| Why is it called Naive? | It assumes conditional independence between features given the class. |

---

## 🎯 Final Revision Formula Sheet

| Formula | Expression |
|---|---|
| Probability | `P(A)=Favorable/Total` |
| Conditional Probability | `P(B\|A)=P(A∩B)/P(A)` |
| Independent Events | `P(A∩B)=P(A)P(B)` |
| Permutation | `nPr=n!/(n-r)!` |
| Combination | `nCr=n!/[r!(n-r)!]` |
| Pearson | `r=Cov(X,Y)/(σxσy)` |
| Spearman | `ρ=1-6Σd²/[n(n²-1)]` |
| T-Test | `t=(x̄-μ₀)/(s/√n)` |
| Confidence Interval | `x̄ ± t* × (s/√n)` |
| Bayes Theorem | `P(A\|B)=P(B\|A)P(A)/P(B)` |

**My final revision advice:** ప్రతి concept కి మూడు విషయాలు గుర్తుపెట్టుకోండి:

1. **What?** – Concept అంటే ఏమిటి?
2. **Why?** – ఎందుకు ఉపయోగిస్తాము?
3. **When?** – ఏ situation లో ఉపయోగిస్తాము?

ఈ మూడు అర్థమైతే Statistics concepts ను Machine Learning algorithms తో connect చేయడం సులభమవుతుంది.