# 🤖 Naive Bayes – Telugu Beginner-Friendly README

## 📚 1. Naive Bayes అంటే ఏమిటి?

**Naive Bayes అనేది Bayes Theorem ఆధారంగా పనిచేసే Supervised Machine Learning Classification Algorithm.**

సులభంగా చెప్పాలంటే:

ఇచ్చిన data ఆధారంగా అది ఏ categoryకి చెందుతుందో probability calculate చేసి predict చేస్తుంది.

### Real-Life Example: Email Spam Detection

మనకు ఒక email వచ్చింది.

దానిలో ఈ పదాలు ఉన్నాయి:

- Free
- Offer
- Win
- Prize

ఇప్పుడు మన ప్రశ్న:

ఈ email Spamనా? లేదా Normal Emailనా?

Naive Bayes ఈ పదాలను ఉపయోగించి Spam మరియు Normal అనే categoriesకు probabilities calculate చేసి prediction చేస్తుంది.

**Output: Spam**

## 2. ఎందుకు Naive Bayes ఉపయోగిస్తాం?

మనకు చాలా data ఉన్నప్పుడు దాన్ని categoriesగా classify చేయడానికి ఉపయోగిస్తాం.

ఉదాహరణలు:

| Problem | Prediction |
|---|---|
| Email Classification | Spam / Not Spam |
| Sentiment Analysis | Positive / Negative |
| News Classification | Sports / Politics / Business |
| Customer Feedback | Positive / Negative |
| Document Classification | Category A / Category B |
| Medical Classification | Possible Disease Categories |

**Remember:** Naive Bayes = Probability + Classification.

---

## 3. Bayes Theorem అంటే ఏమిటి?

Naive Bayes అర్థం కావాలంటే ముందుగా Bayes Theorem తెలుసుకోవాలి.

**Bayes Theorem అనేది కొత్త information వచ్చినప్పుడు ఒక event జరిగే probabilityని update చేయడానికి ఉపయోగించే formula.**

### Formula

$$
P(A|B)=\frac{P(B|A)\times P(A)}{P(B)}
$$

### Formulaలోని Terms

| Term | Meaning |
|---|---|
| P(A) | Prior Probability |
| P(B) | Evidence Probability |
| P(B\|A) | Likelihood |
| P(A\|B) | Posterior Probability |

### సులభమైన Example

ఒక email Spam అయ్యే అవకాశం ముందుగా 40% ఉందని అనుకుందాం.

Emailలో "FREE" అనే పదం కనిపించింది.

ఇప్పుడు మనకు తెలిసిన కొత్త information ఆధారంగా Spam అయ్యే probabilityని update చేయాలి.

ఇక్కడ:

- Prior = ముందుగా ఉన్న Spam probability.
- Evidence = FREE అనే పదం.
- Likelihood = Spam emailలో FREE కనిపించే probability.
- Posterior = FREE కనిపించిన తర్వాత Spam అయ్యే probability.

ఇదే Bayes Theorem ఉపయోగం.

---

## 4. Naive Bayes ఎలా పనిచేస్తుంది?

Naive Bayes ప్రతి categoryకి probability calculate చేస్తుంది.

### Example: Email Classification

Emailలో:

```text
Win Free Prize
```

అనే text ఉంది.

Naive Bayes రెండు categoriesను పరిశీలిస్తుంది:

1. Spam
2. Not Spam

ప్రతి categoryకి probability calculate చేస్తుంది.

```text
          EMAIL
             |
             v
       Extract Words
             |
             v
      Apply Bayes Theorem
             |
        +----+----+
        |         |
        v         v
      Spam     Not Spam
        |         |
        v         v
    Probability Calculation
        |         |
        +----+----+
             |
             v
      Highest Probability
             |
             v
          Prediction
```

ఏ categoryకి probability ఎక్కువగా ఉంటే దానిని predictionగా ఎంచుకుంటుంది.

---

## 5. Naive Bayes Formula

ఒక class C మరియు features X₁, X₂, X₃ ఉన్నప్పుడు:

$$
P(C|X_1,X_2,X_3)
\propto P(C)\times P(X_1|C)\times P(X_2|C)\times P(X_3|C)
$$

ఇక్కడ:

- P(C) = Prior Probability
- P(X₁|C) = First Feature Likelihood
- P(X₂|C) = Second Feature Likelihood
- P(X₃|C) = Third Feature Likelihood

**Naive Assumption:** Given the class, features ఒకదానికొకటి conditionally independentగా ఉన్నాయని assume చేస్తుంది.

అందుకే దీనికి Naive Bayes అనే పేరు వచ్చింది.

---

## 6. Naive Bayes ఎందుకు Naive అంటారు?

ఇది ఒక ముఖ్యమైన Interview Question.

Naive అంటే ఇక్కడ simple assumption అని అర్థం.

ఈ algorithm features మధ్య conditional independence ఉందని assume చేస్తుంది.

### Example

ఒక Emailలో:

- Free
- Offer
- Prize

అనే పదాలు ఉన్నాయి.

Naive Bayes ఈ wordsను class ఇచ్చినప్పుడు ఒకదానికొకటి independentగా ఉన్నట్లుగా model చేస్తుంది.

Real-worldలో ఈ words మధ్య సంబంధం ఉండవచ్చు.

అయినా ఈ simplifying assumptionతో algorithm వేగంగా పనిచేస్తుంది.

---

## 7. Types of Naive Bayes

మూడు ముఖ్యమైన types ఉన్నాయి.

### 7.1 Gaussian Naive Bayes

Continuous numerical data కోసం ఉపయోగిస్తారు.

Examples:
- Height
- Weight
- Age
- Temperature

Python:

```python
from sklearn.naive_bayes import GaussianNB
```

### 7.2 Multinomial Naive Bayes

Text classificationలో word counts లేదా frequency వంటి count-based features కోసం ఉపయోగిస్తారు.

Examples:
- Spam Detection
- Document Classification
- News Classification

Python:

```python
from sklearn.naive_bayes import MultinomialNB
```

### 7.3 Bernoulli Naive Bayes

Features binary values (0 లేదా 1) రూపంలో ఉన్నప్పుడు ఉపయోగిస్తారు.

Examples:
- Emailలో ఒక word ఉందా లేదా?
- Documentలో ఒక feature present ఉందా లేదా?

Python:

```python
from sklearn.naive_bayes import BernoulliNB
```

### Comparison

| Type | Data | Example |
|---|---|---|
| GaussianNB | Continuous numerical | Age, Height |
| MultinomialNB | Counts / Frequencies | Word Counts |
| BernoulliNB | Binary | Word Present / Absent |

---

# 💻 8. Python Implementation – Email Classification

## Step 1: Install Library

```bash
pip install scikit-learn
```

## Step 2: Import Libraries

```python
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.naive_bayes import MultinomialNB
```

## Step 3: Create Dataset

```python
emails = [
    "win free prize",
    "free offer now",
    "win money now",
    "hello how are you",
    "let us meet tomorrow",
    "how is your work"
]

labels = [
    "Spam",
    "Spam",
    "Spam",
    "Not Spam",
    "Not Spam",
    "Not Spam"
]
```

ఇక్కడ emails అనేవి input data, labels అనేవి expected categories.

## Step 4: Convert Text into Numbers

```python
vectorizer = CountVectorizer()

X = vectorizer.fit_transform(emails)

print(vectorizer.get_feature_names_out())
print(X.toarray())
```

**ఎందుకు ఉపయోగించాం?**

Machine Learning algorithmsకు textను నేరుగా ఇవ్వలేం. అందుకే wordsను numerical featuresగా మార్చుతున్నాం.

## Step 5: Train the Model

```python
model = MultinomialNB()

model.fit(X, labels)
```

**ఎందుకు ఉపయోగించాం?**

Email words మరియు వాటి categories మధ్య patternsను నేర్చుకోవడానికి.

## Step 6: Predict New Email

```python
new_email = ["free prize offer"]

new_email_vector = vectorizer.transform(new_email)

prediction = model.predict(new_email_vector)

print("Prediction:", prediction[0])
```

## Step 7: Calculate Class Probabilities

```python
probabilities = model.predict_proba(new_email_vector)

print("Classes:", model.classes_)
print("Probabilities:", probabilities)
```

**ఎందుకు ఉపయోగించాం?**

కొత్త email ఏ classకు చెందే probability ఎంత ఉందో తెలుసుకోవడానికి.

---

# 9. Naive Bayes ఎప్పుడు ఉపయోగించాలి?

| Situation | Use Naive Bayes? |
|---|---|
| Spam Email Classification | Yes |
| Text Classification | Yes |
| Sentiment Analysis | Yes |
| News Categorization | Yes |
| Large Text Datasets | Often useful |
| Strongly dependent features | Independence assumption may be limiting |

### Advantages

1. Simple and easy to understand.
2. Fast training and prediction.
3. Text classificationలో ఉపయోగకరంగా ఉంటుంది.
4. High-dimensional dataపై బాగా పనిచేయగలదు.
5. తక్కువ training dataతో కూడా ఉపయోగకరమైన baseline model అవుతుంది.

### Disadvantages

1. Features conditionally independent అని assume చేస్తుంది.
2. Correlated features ఉన్నప్పుడు performance తగ్గవచ్చు.
3. Zero-frequency problem రావచ్చు.
4. Predicted probabilities ఎల్లప్పుడూ well-calibratedగా ఉండవు.

---

# 10. Interview Questions & Answers

**Q1. What is Naive Bayes?**

Answer: Naive Bayes is a supervised Machine Learning classification algorithm based on Bayes Theorem.

**Q2. Why is it called Naive Bayes?**

Answer: It is called Naive because it assumes conditional independence between features given the class.

**Q3. What is Bayes Theorem?**

Answer: Bayes Theorem calculates the probability of an event using prior information and new evidence.

**Q4. What are the types of Naive Bayes?**

Answer:
- Gaussian Naive Bayes
- Multinomial Naive Bayes
- Bernoulli Naive Bayes

**Q5. Which Naive Bayes algorithm is used for text classification?**

Answer: Multinomial Naive Bayes is commonly used for count-based text classification.

**Q6. What is Gaussian Naive Bayes?**

Answer: It is used for continuous numerical features and assumes a Gaussian distribution within each class.

**Q7. What is Bernoulli Naive Bayes?**

Answer: It is used for binary features such as 0 and 1.

**Q8. What is Prior Probability?**

Answer: It is the probability of a class before considering the new evidence.

**Q9. What is Posterior Probability?**

Answer: It is the updated probability of a class after considering the available evidence.

**Q10. What is Likelihood?**

Answer: It is the probability of observing the evidence given a particular class.

**Q11. What is the Zero Frequency Problem?**

Answer: It occurs when a feature has never appeared in a particular class in the training data, resulting in a zero probability in the basic Naive Bayes calculation.

**Q12. How can we handle the Zero Frequency Problem?**

Answer: We can use Laplace smoothing.

**Q13. Does Naive Bayes require feature independence in the real data?**

Answer: No. It makes conditional independence an assumption, but real-world features may be dependent.

**Q14. Which Python library provides Naive Bayes algorithms?**

Answer: Scikit-learn.

---

# 11. Quick Revision – Memory Tricks

| Concept | Remember |
|---|---|
| Bayes Theorem | Update Probability |
| Prior | Before Evidence |
| Likelihood | Evidence Given Class |
| Posterior | After Evidence |
| Naive Bayes | Probability + Classification |
| GaussianNB | Continuous Data |
| MultinomialNB | Count Data |
| BernoulliNB | Binary Data |
| Laplace Smoothing | Handle Zero Frequency |

# 12. Where Naive Bayes Fits in Machine Learning

```text
Artificial Intelligence
        |
        v
Machine Learning
        |
        v
Supervised Learning
        |
        v
Classification
        |
        v
Naive Bayes
        |
   +----+-----+
   |    |     |
Gaussian Multi Bernoulli
   |    |     |
   +----+-----+
        |
        v
   Prediction
```

# 🎯 Final Revision

- Bayes Theorem = New evidence ఆధారంగా probability update చేయడం.
- Naive Bayes = Probability ఆధారంగా classification చేయడం.
- Prior = ముందుగా ఉన్న probability.
- Likelihood = Class ఇచ్చినప్పుడు evidence probability.
- Posterior = Evidence తర్వాత updated probability.
- GaussianNB = Numerical continuous data.
- MultinomialNB = Word counts.
- BernoulliNB = Binary features.
- Laplace Smoothing = Zero-frequency problemను తగ్గించడం.

**Practice Goal:** ముందుగా Spam Email Classification programను స్వయంగా run చేయండి. తర్వాత `GaussianNB`, `MultinomialNB`, `BernoulliNB` మధ్య తేడాలను practice చేయండి.