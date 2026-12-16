# 📊 Probability & Hypothesis Testing – Complete Telugu Beginner Notes

**ప్రతి concept ఎందుకు నేర్చుకోవాలి? ఎప్పుడు ఉపయోగించాలి? ఎక్కడ ఉపయోగించాలి?**

## 📚 Topics Covered

1. Probability Fundamentals
2. Addition Rule
3. Mutually Exclusive Events
4. Non-Mutually Exclusive Events
5. Multiplication Rule
6. Independent Events
7. Dependent Events
8. Conditional Probability
9. Naive Bayes Introduction
10. Permutation
11. Combination
12. P-value
13. Hypothesis Testing
14. Confidence Interval
15. Significance Level (Alpha)

---

# 1. 🎲 Probability అంటే ఏమిటి?

**Probability అంటే ఒక సంఘటన జరిగే అవకాశం ఎంత ఉందో తెలుసుకోవడం.**

ఉదాహరణకు:
- రేపు వర్షం పడే అవకాశం ఎంత?
- Coin toss చేస్తే Head వచ్చే అవకాశం ఎంత?
- Dice వేస్తే 6 వచ్చే అవకాశం ఎంత?

### Formula

$$
P(A)=\frac{\text{Favourable Outcomes}}{\text{Total Possible Outcomes}}
$$

### Example: Dice

ఒక Diceలో 1, 2, 3, 4, 5, 6 అనే ఆరు outcomes ఉంటాయి.

6 రావడానికి ఒకే అవకాశం ఉంది.

$$
P(6)=\frac{1}{6}
$$

**ఎందుకు ఉపయోగిస్తాం?**

ఒక సంఘటన జరిగే అవకాశాన్ని సంఖ్య రూపంలో తెలుసుకోవడానికి.

**ఎక్కడ ఉపయోగిస్తాం?**
- Weather Forecasting
- Medical Research
- Insurance
- Finance
- Machine Learning
- Risk Analysis

### Python Example

```python
favourable = 1
total = 6

probability = favourable / total

print("Probability:", probability)
```

---

# 2. ➕ Addition Rule of Probability

**Addition Rule అనేది A OR B అనే పరిస్థితుల్లో probability తెలుసుకోవడానికి ఉపయోగిస్తాం.**

ఇక్కడ OR అంటే A జరిగినా లేదా B జరిగినా సరిపోతుంది.

Addition Ruleలో రెండు రకాల events ఉంటాయి.

## 2.1 Mutually Exclusive Events

**రెండు events ఒకేసారి జరగలేకపోతే వాటిని Mutually Exclusive Events అంటారు.**

### Example: Coin Toss

ఒకసారి coin toss చేస్తే:
- Head రావచ్చు.
- Tail రావచ్చు.

ఒకే tossలో Head మరియు Tail రెండూ రావు.

### Formula

$$
P(A\cup B)=P(A)+P(B)
$$

### Example

Head లేదా Tail వచ్చే probability:

$$
P(H)=\frac{1}{2}
$$

$$
P(T)=\frac{1}{2}
$$

$$
P(H\cup T)=\frac{1}{2}+\frac{1}{2}=1
$$

### ఎప్పుడు ఉపయోగించాలి?

రెండు events ఒకేసారి జరగడం అసాధ్యమైనప్పుడు.

**Real-life examples:**
- ఒకే coin tossలో Head లేదా Tail.
- ఒకే dice rollలో 2 లేదా 5 రావడం.
- ఒక వ్యక్తి ఒకే సమయంలో ఒకే examలో Pass లేదా Fail కావడం (ఈ రెండు categories మాత్రమే అనుకుంటే).

### Python Example

```python
p_head = 0.5
p_tail = 0.5

result = p_head + p_tail

print("Probability:", result)
```

## 2.2 Non-Mutually Exclusive Events

**రెండు events ఒకేసారి జరగగలిగితే వాటిని Non-Mutually Exclusive Events అంటారు.**

### Example: Playing Cards

ఒక card తీసుకున్నప్పుడు:
- Queen రావచ్చు.
- Heart రావచ్చు.

Queen of Hearts అనేది Queen కూడా, Heart కూడా.

అంటే overlap ఉంది.

### Formula

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

### Example

52 cardsలో:
- Queens = 4
- Hearts = 13
- Queen of Hearts = 1

$$
P(Q\cup H)=\frac{4}{52}+\frac{13}{52}-\frac{1}{52}
$$

$$
=\frac{16}{52}=\frac{4}{13}
$$

### ఎందుకు Intersection తీసేస్తాం?

Queen of Hearts రెండు groupsలోనూ లెక్కించబడుతుంది. రెండుసార్లు లెక్కించకుండా ఉండటానికి ఒకసారి subtract చేస్తాం.

### ఎప్పుడు ఉపయోగించాలి?

రెండు conditionsలో overlap ఉన్నప్పుడు.

**ఎక్కడ ఉపయోగిస్తాం?**
- Customer Segmentation
- Marketing Analysis
- Medical Data
- Survey Analysis

### Python Example

```python
p_queen = 4 / 52
p_heart = 13 / 52
p_both = 1 / 52

result = p_queen + p_heart - p_both

print("Probability:", result)
```

---

# 3. ✖️ Multiplication Rule

**Multiplication Rule అనేది A AND B అనే పరిస్థితుల్లో probability తెలుసుకోవడానికి ఉపయోగిస్తాం.**

ఇక్కడ AND అంటే రెండు events జరగాలి.

ఇందులో రెండు types ఉంటాయి.

## 3.1 Independent Events

**ఒక event జరగడం వల్ల రెండవ event probability మారకపోతే వాటిని Independent Events అంటారు.**

### Example: Dice

ఒక diceను రెండుసార్లు వేస్తే:
- First rollలో 5 రావడం.
- Second rollలో 4 రావడం.

మొదటి roll రెండవ rollను ప్రభావితం చేయదు.

### Formula

$$
P(A\cap B)=P(A)\times P(B)
$$

### Example

$$
P(5)=\frac{1}{6}
$$

$$
P(4)=\frac{1}{6}
$$

$$
P(5\text{ and }4)=\frac{1}{6}\times\frac{1}{6}
$$

$$
=\frac{1}{36}
$$

### ఎప్పుడు ఉపయోగించాలి?

ఒక event మరొక event probabilityని ప్రభావితం చేయనప్పుడు.

**ఎక్కడ ఉపయోగిస్తాం?**
- Repeated Dice Rolls
- Coin Tosses
- Independent Experiments
- Probability Simulations

### Python Example

```python
p_first = 1 / 6
p_second = 1 / 6

result = p_first * p_second

print("Probability:", result)
```

## 3.2 Dependent Events

**మొదటి event జరగడం వల్ల రెండవ event probability మారితే వాటిని Dependent Events అంటారు.**

### Example: Playing Cards

ఒక deckలో 52 cards ఉంటాయి.

మొదట Queen తీసుకున్న తర్వాత cardను తిరిగి deckలో పెట్టకుండా Ace తీసుకోవాలి.

- First draw: Queen.
- Second draw: Ace.

మొదటి card తీసుకున్న తర్వాత మొత్తం cards 51 అవుతాయి.

### Formula

$$
P(A\cap B)=P(A)\times P(B|A)
$$

### Example

$$
P(Q)=\frac{4}{52}
$$

Queen తీసుకున్న తర్వాత 51 cards మిగులుతాయి.

$$
P(A|Q)=\frac{4}{51}
$$

$$
P(Q\cap A)=\frac{4}{52}\times\frac{4}{51}
$$

### ఎప్పుడు ఉపయోగించాలి?

మొదటి event తర్వాత రెండవ event probability మారినప్పుడు.

**ఎక్కడ ఉపయోగిస్తాం?**
- Card Selection
- Without Replacement Sampling
- Sequential Experiments
- Probability Problems

### Python Example

```python
p_queen = 4 / 52
p_ace_after_queen = 4 / 51

result = p_queen * p_ace_after_queen

print("Probability:", result)
```

### Independent vs Dependent

| Independent | Dependent |
|---|---|
| ఒకటి మరొకదాన్ని ప్రభావితం చేయదు | ఒకటి మరొకదాన్ని ప్రభావితం చేస్తుంది |
| Probability మారదు | Probability మారవచ్చు |
| Dice రెండుసార్లు వేయడం | Card తీసి తిరిగి పెట్టకుండా మళ్లీ తీసుకోవడం |
| P(A) × P(B) | P(A) × P(B\|A) |

---

# 4. 🔗 Conditional Probability

**Conditional Probability అంటే ఒక event ఇప్పటికే జరిగిందని తెలిసినప్పుడు మరొక event జరిగే అవకాశం ఎంత అనేది తెలుసుకోవడం.**

### Formula

$$
P(B|A)=\frac{P(A\cap B)}{P(A)}
$$

ఇక్కడ:
- A = ఇప్పటికే జరిగిన event.
- B = మనం తెలుసుకోవాలనుకునే event.
- P(B|A) = A జరిగినప్పుడు B జరిగే probability.

### Example

ఒక విద్యార్థి పరీక్షలో Mathsలో Pass అయ్యాడని అనుకుందాం.

అతను Mathsలో Pass అయ్యాడనే సమాచారం ఉన్నప్పుడు Scienceలో Pass అయ్యే అవకాశం ఎంత?

ఇది Conditional Probability సమస్య.

### ఎప్పుడు ఉపయోగిస్తాం?

ఒక condition లేదా సమాచారం ముందుగానే తెలిసినప్పుడు.

**ఎక్కడ ఉపయోగిస్తాం?**
- Medical Diagnosis
- Spam Detection
- Risk Analysis
- Machine Learning
- Naive Bayes

### Python Example

```python
p_a = 0.5
p_a_and_b = 0.3

p_b_given_a = p_a_and_b / p_a

print("Conditional Probability:", p_b_given_a)
```

---

# 5. 🤖 Naive Bayes – Introduction

**Naive Bayes అనేది Probability ఆధారంగా పనిచేసే Machine Learning Classification Algorithm.**

సులభంగా చెప్పాలంటే, ఇచ్చిన information ఆధారంగా ఒక data ఏ categoryకి చెందుతుందో predict చేస్తుంది.

### Example: Email Spam Detection

ఒక emailలో:
- Free
- Offer
- Prize

వంటి పదాలు ఉంటే అది Spam అయ్యే probabilityని అంచనా వేయవచ్చు.

### ఎప్పుడు ఉపయోగిస్తాం?

- Email Spam Detection
- Sentiment Analysis
- Text Classification
- Document Classification

### Remember

**Naive Bayes = Probability + Classification**

ఈ topic మీ source PDFలో introductory levelలో మాత్రమే ఉంది. పూర్తి algorithm, formula, practical implementation కోసం ప్రత్యేకంగా Naive Bayes నేర్చుకోవాలి.

---

# 6. 🔢 Permutation

**Permutation అంటే వస్తువులను ఒక క్రమంలో arrange చేయడం. ఇందులో Order చాలా ముఖ్యం.**

### Example

A, B, C అనే మూడు letters ఉన్నాయి.

వాటిని arrange చేస్తే:

ABC, ACB, BAC, BCA, CAB, CBA.

మొత్తం 6 arrangements.

### Formula

$$
{}^nP_r=\frac{n!}{(n-r)!}
$$

Where:
- n = మొత్తం items.
- r = ఎన్ని items select చేస్తున్నాం.
- ! = Factorial.

### Example

6 itemsలో 3 positions arrange చేయాలి.

$$
{}^6P_3=\frac{6!}{(6-3)!}
$$

$$
=6\times5\times4=120
$$

### ఎప్పుడు ఉపయోగిస్తాం?

Order లేదా position ముఖ్యం అయినప్పుడు.

**ఎక్కడ ఉపయోగిస్తాం?**
- Ranking
- Seating Arrangements
- Password Arrangements
- Competition Positions
- Scheduling

### Python Example

```python
import math

n = 6
r = 3

permutation = math.perm(n, r)

print("Permutation:", permutation)
```

---

# 7. 🔢 Combination

**Combination అంటే ఒక group నుంచి కొన్ని items select చేయడం. ఇందులో Order ముఖ్యం కాదు.**

### Example

A, B, C అనే మూడు lettersలో రెండు select చేయాలి.

Possible selections:

AB, AC, BC.

AB మరియు BA ఒకటిగానే పరిగణిస్తాం.

### Formula

$$
{}^nC_r=\frac{n!}{r!(n-r)!}
$$

### Example

6 itemsలో 3 select చేయాలి.

$$
{}^6C_3=\frac{6!}{3!(6-3)!}
$$

$$
=\frac{720}{36}=20
$$

### ఎప్పుడు ఉపయోగిస్తాం?

Items select చేయాలి కానీ order ముఖ్యం కానప్పుడు.

**ఎక్కడ ఉపయోగిస్తాం?**
- Team Selection
- Committee Formation
- Lottery Combinations
- Feature Subset Selection

### Python Example

```python
import math

n = 6
r = 3

combination = math.comb(n, r)

print("Combination:", combination)
```

### Permutation vs Combination

| Permutation | Combination |
|---|---|
| Arrangement | Selection |
| Order matters | Order doesn't matter |
| nPr | nCr |
| Position | Choice |

**Memory Trick:**

- Permutation = Position.
- Combination = Choice.

---

# 8. 📉 P-value

**P-value అనేది Null Hypothesis నిజమని అనుకున్నప్పుడు, మనం గమనించిన result లేదా అంతకంటే extreme result వచ్చే probability.**

సులభంగా చెప్పాలంటే, మనం చూసిన result సాధారణంగా రావచ్చా లేదా అనేది అర్థం చేసుకోవడానికి P-value ఉపయోగిస్తాం.

### Example

ఒక coin fair అని అనుకుందాం.

100 సార్లు toss చేసినప్పుడు చాలా అసాధారణమైన ఫలితం వస్తే, ఆ coin నిజంగా fairనా అని పరీక్షించవచ్చు.

### Common Significance Level

$$
\alpha=0.05
$$

### Decision

| P-value | Decision |
|---|---|
| ≤ 0.05 | Reject H₀ |
| > 0.05 | Fail to Reject H₀ |

### ఎప్పుడు ఉపయోగిస్తాం?

ఒక experiment result statistically significantగా ఉందా లేదా తెలుసుకోవడానికి.

**ఎక్కడ ఉపయోగిస్తాం?**
- Medical Research
- A/B Testing
- Business Experiments
- Machine Learning Evaluation
- Scientific Research

**గుర్తుంచుకోండి:** P-value అనేది Null Hypothesis నిజమయ్యే probability కాదు.

---

# 9. 🧪 Hypothesis Testing

**Hypothesis Testing అనేది ఒక claim నిజమా కాదా అని sample data ఆధారంగా పరిశీలించే statistical method.**

### Example: Coin Fairness

ఒక coin fairనా లేదా unfairనా తెలుసుకోవాలి.

100 సార్లు toss చేస్తాం.

మనకు వచ్చిన results ఆధారంగా hypothesis test చేస్తాం.

### రెండు Hypotheses

**1. Null Hypothesis (H₀)**

Coin fair అని assume చేస్తాం.

$$
H_0:P(H)=0.5
$$

**2. Alternative Hypothesis (H₁)**

Coin fair కాదు అని పరీక్షిస్తాం.

$$
H_1:P(H)\neq0.5
$$

### Hypothesis Testing Steps

1. Null Hypothesis define చేయాలి.
2. Alternative Hypothesis define చేయాలి.
3. Experiment లేదా sample data collect చేయాలి.
4. Statistical test perform చేయాలి.
5. P-valueను Alphaతో compare చేయాలి.
6. Reject H₀ లేదా Fail to Reject H₀ అని నిర్ణయించాలి.

### ఎప్పుడు ఉపయోగిస్తాం?

Data ఆధారంగా ఒక claimను పరీక్షించాల్సినప్పుడు.

**ఎక్కడ ఉపయోగిస్తాం?**
- Drug Testing
- Education Research
- Product Experiments
- Business Decisions
- Scientific Studies

---

# 10. 📊 Confidence Interval

**Confidence Interval అనేది Population Parameterకు సంబంధించిన plausible values ఉన్న ఒక intervalను estimate చేయడానికి ఉపయోగిస్తాం.**

### 95% Confidence Interval

PDFలో చూపించిన ఉదాహరణ:

- Central region = 95%
- Left tail = 2.5%
- Right tail = 2.5%

$$
100\%-95\%=5\%
$$

$$
\frac{5\%}{2}=2.5\%
$$

### Diagram

```text
             95% Confidence Region

                    /\
                   /  \
                 /      \
________________/________\________________
              2.5%      2.5%
```

### 80% Confidence Region

$$
100\%-80\%=20\%
$$

$$
\frac{20\%}{2}=10\%
$$

| Confidence Level | Left Tail | Centre | Right Tail |
|---|---:|---:|---:|
| 95% | 2.5% | 95% | 2.5% |
| 80% | 10% | 80% | 10% |

### ఎప్పుడు ఉపయోగిస్తాం?

ఒక population mean లేదా proportionను ఒకే numberతో కాకుండా interval రూపంలో estimate చేయడానికి.

**ఎక్కడ ఉపయోగిస్తాం?**
- Medical Research
- Survey Results
- Business Analytics
- Population Studies
- Scientific Research

**Important:** 95% confidence interval అంటే ఈ విధానాన్ని అనేక samplesపై పునరావృతం చేస్తే, తయారైన intervalsలో సుమారు 95% true population parameterను contain చేస్తాయి.

---

# 11. 🎯 Significance Level (Alpha)

**Alpha అనేది Hypothesis Testingలో ముందుగానే నిర్ణయించే significance threshold.**

సాధారణంగా:

$$
\alpha=0.05
$$

### Alpha = 0.05

- Outside area = 5%
- Left tail = 2.5%
- Right tail = 2.5%
- Central area = 95%

### Alpha = 0.20

- Outside area = 20%
- Left tail = 10%
- Right tail = 10%
- Central area = 80%

| Alpha | Central Area | Each Tail |
|---|---:|---:|
| 0.05 | 95% | 2.5% |
| 0.20 | 80% | 10% |

### ఎప్పుడు ఉపయోగిస్తాం?

Hypothesis Testingలో resultను statistically significantగా పరిగణించడానికి threshold నిర్ణయించడానికి.

**Remember:**

- Alpha = 0.05 → 5% threshold.
- Alpha = 0.20 → 20% threshold.

---

# 💻 12. Python Quick Practice

## Import Libraries

```python
import numpy as np
import pandas as pd
import math
```

## Probability

```python
favourable = 2
total = 6

probability = favourable / total

print(probability)
```

## Addition Rule

```python
p_a = 0.3
p_b = 0.4

# Mutually exclusive
result = p_a + p_b

print(result)
```

## Non-Mutually Exclusive

```python
p_a = 0.5
p_b = 0.4
p_both = 0.2

result = p_a + p_b - p_both

print(result)
```

## Multiplication Rule

```python
p_a = 0.5
p_b = 0.3

result = p_a * p_b

print(result)
```

## Conditional Probability

```python
p_a_and_b = 0.3
p_a = 0.5

result = p_a_and_b / p_a

print(result)
```

## Permutation

```python
import math

print(math.perm(6, 3))
```

## Combination

```python
import math

print(math.comb(6, 3))
```

---

# 🧠 13. Quick Revision – Memory Tricks

| Concept | గుర్తుంచుకోవాల్సిన విషయం |
|---|---|
| Probability | Favourable / Total |
| Addition Rule | OR |
| Mutually Exclusive | No Overlap |
| Non-Mutually Exclusive | Overlap Exists |
| Multiplication Rule | AND |
| Independent | No Effect |
| Dependent | First Affects Second |
| Conditional Probability | Given That |
| Naive Bayes | Probability + Classification |
| Permutation | Position Matters |
| Combination | Choice Only |
| P-value | Evidence Against H₀ |
| Hypothesis Testing | Test a Claim |
| Confidence Interval | Estimate a Range |
| Alpha | Significance Threshold |

---

# 🚀 14. Where to Use These Concepts?

| Real-World Problem | Concept |
|---|---|
| Coin toss probability | Probability |
| Head or Tail | Addition Rule |
| Queen or Heart | Non-Mutually Exclusive |
| Dice rolled twice | Independent Events |
| Cards drawn without replacement | Dependent Events |
| Probability given a condition | Conditional Probability |
| Spam email prediction | Naive Bayes |
| Arrange students in positions | Permutation |
| Select students for a team | Combination |
| Test whether a drug has an effect | Hypothesis Testing |
| Check statistical evidence | P-value |
| Estimate average population value | Confidence Interval |
| Decide statistical threshold | Alpha |

---

# 🔄 15. Complete Learning Flow

```text
             🎲 PROBABILITY
                   |
          +--------+--------+
          |                 |
          v                 v
     ➕ ADDITION        ✖️ MULTIPLICATION
          |                 |
     +----+----+       +----+----+
     |         |       |         |
 Mutually   Non-   Independent Dependent
 Exclusive Mutually
           Exclusive
                         |
                         v
                🔗 CONDITIONAL
                  PROBABILITY
                         |
                         v
                   🤖 NAIVE BAYES

             🔢 COUNTING METHODS
                    |
               +----+----+
               |         |
          Permutation Combination

             📊 STATISTICAL TESTING
                    |
              +-----+------+
              |     |      |
           P-value  CI   Alpha
                    |
              Hypothesis
                Testing
```

# 🎤 16. Beginner Interview Questions & Answers

**Q1. What is Probability?**

Answer: Probability measures the likelihood of an event occurring.

**Q2. What is the Addition Rule?**

Answer: It calculates the probability of event A OR event B.

**Q3. What are Mutually Exclusive Events?**

Answer: Events that cannot happen at the same time.

**Q4. What are Non-Mutually Exclusive Events?**

Answer: Events that can happen at the same time.

**Q5. What is the Multiplication Rule?**

Answer: It calculates the probability of two events occurring together.

**Q6. What are Independent Events?**

Answer: Events where the occurrence of one does not affect the probability of the other.

**Q7. What are Dependent Events?**

Answer: Events where the occurrence of one affects the probability of the other.

**Q8. What is Conditional Probability?**

Answer: The probability of an event occurring given that another event has already occurred.

**Q9. What is Naive Bayes?**

Answer: A probability-based Machine Learning classification algorithm.

**Q10. What is Permutation?**

Answer: It is an arrangement where order matters.

**Q11. What is Combination?**

Answer: It is a selection where order does not matter.

**Q12. What is P-value?**

Answer: It is the probability of observing a result at least as extreme as the observed one, assuming H₀ is true.

**Q13. What is Hypothesis Testing?**

Answer: It is a statistical method used to test a claim using sample data.

**Q14. What is Null Hypothesis?**

Answer: The default assumption being tested.

**Q15. What is Alternative Hypothesis?**

Answer: The competing claim against the Null Hypothesis.

**Q16. What is Confidence Interval?**

Answer: An interval estimation method used to estimate a population parameter.

**Q17. What is Alpha?**

Answer: Alpha is the significance threshold selected before conducting a hypothesis test.

---

# 🎯 17. Final Revision

- Probability = ఒక సంఘటన జరిగే అవకాశం.
- Addition = OR.
- Multiplication = AND.
- Independent = ఒకటి మరొకదాన్ని ప్రభావితం చేయదు.
- Dependent = ఒకటి మరొకదాన్ని ప్రభావితం చేస్తుంది.
- Conditional = Given That.
- Permutation = Order matters.
- Combination = Order doesn't matter.
- P-value = H₀ నిజమైతే result ఎంత extremeగా ఉంటుంది?
- Hypothesis Testing = Claimను test చేయడం.
- Confidence Interval = Population valueను intervalగా estimate చేయడం.
- Alpha = Significance threshold.

**నా Learning Tip:** ముందుగా Dice, Coin, Playing Cards examplesతో Probability నేర్చుకోండి. తరువాత Addition, Multiplication, Conditional Probability నేర్చుకోండి. చివరగా Hypothesis Testing, P-value, Confidence Intervalకు వెళ్లండి.

**Practice Rule:** ప్రతి topicకు ఒక mathematical example, ఒక real-life example, ఒక Python program తప్పనిసరిగా practice చేయండి.