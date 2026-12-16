# 📊 Probability and Hypothesis Testing — README

> **Source:** `1.pdf` — 27 handwritten pages
> **Purpose:** Study notes, numerical examples, quick revision, and interview preparation.
> **Scope:** Based on the supplied PDF. P-value, Naive Bayes, and confidence intervals are introduced but not fully explained in the source.

---

# 📚 Topics Covered

1. Probability Fundamentals
2. Addition Rule
   - Mutually Exclusive Events
   - Non-Mutually Exclusive Events
3. Multiplication Rule
   - Independent Events
   - Dependent Events
4. Conditional Probability
5. Naive Bayes — introduction
6. Permutations
7. Combinations
8. P-value
9. Hypothesis Testing
10. Confidence Interval
11. Significance Level (Alpha)

---

# 1. Probability Fundamentals

## What is Probability?

Probability measures the likelihood of an event occurring.

### Formula

$$
P(A)=\frac{\text{Favourable Outcomes}}{\text{Total Possible Outcomes}}
$$

### Example: Rolling a Die

Sample space:

```text
S = {1, 2, 3, 4, 5, 6}
```

Probability of getting 6:

$$
P(6)=\frac{1}{6}
$$

### Important Terms

| Term         | Meaning                                      |
| ------------ | -------------------------------------------- |
| Experiment   | An action or process, such as tossing a coin |
| Outcome      | A possible result                            |
| Sample Space | Set of all possible outcomes                 |
| Event        | A particular outcome or group of outcomes    |
| Probability  | Likelihood of an event                       |

---

# 2. Addition Rule of Probability

The addition rule is used when finding the probability of event A **OR** event B.

## 2.1 Mutually Exclusive Events

Two events are mutually exclusive if they cannot occur at the same time.

### Formula

$$
P(A\cup B)=P(A)+P(B)
$$

### Example: Tossing a Coin

Find the probability of getting heads or tails.

$$
P(H)=\frac{1}{2}
$$

$$
P(T)=\frac{1}{2}
$$

$$
P(H\cup T)=\frac{1}{2}+\frac{1}{2}=1
$$

## 2.2 Non-Mutually Exclusive Events

Two events are non-mutually exclusive when they can occur at the same time.

### Formula

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

### Example: Queen or Heart

A standard deck has 52 cards.

$$
P(Q)=\frac{4}{52}
$$

$$
P(H)=\frac{13}{52}
$$

$$
P(Q\cap H)=\frac{1}{52}
$$

Therefore:

$$
P(Q\cup H)=\frac{4}{52}+\frac{13}{52}-\frac{1}{52}
$$

$$
\=\frac{16}{52}=\frac{4}{13}
$$

### Simple Diagram

```text
Mutually Exclusive:
A       B
( )     ( )
No overlap

Non-Mutually Exclusive:
   ( A ∩ B )
  A overlap B
```

### Quick Comparison

| Mutually Exclusive    | Non-Mutually Exclusive |
| --------------------- | ---------------------- |
| Cannot occur together | Can occur together     |
| No overlap            | Overlap exists         |
| P(A) + P(B)           | P(A) + P(B) − P(A ∩ B) |

---

# 3. Multiplication Rule of Probability

The multiplication rule is used when finding the probability of event A **AND** event B.

## 3.1 Independent Events

Two events are independent if one event does not affect the other.

### Formula

$$
P(A\cap B)=P(A)\times P(B)
$$

### Example: Rolling a Die Twice

Probability of getting 5 first and 4 second:

$$
P(5)=\frac{1}{6}
$$

$$
P(4)=\frac{1}{6}
$$

$$
P(5\cap4)=\frac{1}{6}\times\frac{1}{6}
$$

$$
\=\frac{1}{36}
$$

## 3.2 Dependent Events

Two events are dependent when the first event affects the probability of the second event.

### Formula

$$
P(A\cap B)=P(A)\times P(B|A)
$$

### Example: Drawing a Queen and Then an Ace

Without replacement:

$$
P(Q)=\frac{4}{52}
$$

After drawing a Queen, 51 cards remain.

$$
P(A|Q)=\frac{4}{51}
$$

Therefore:

$$
P(Q\cap A)=\frac{4}{52}\times\frac{4}{51}
$$

$$
\=\frac{16}{2652}
$$

### Independent vs Dependent

| Independent                         | Dependent                         |
| ----------------------------------- | --------------------------------- |
| One event does not affect the other | First event affects the second    |
| Probability remains unchanged       | Probability can change            |
| Rolling a die twice                 | Drawing cards without replacement |
| P(A) × P(B)                         | P(A) × P(B\|A)                    |

---

# 4. Conditional Probability

Conditional probability is the probability of an event occurring given that another event has already occurred.

### Notation

$$
P(B|A)
$$

Read as: Probability of B given A.

The dependent-event relationship shown in the PDF is:

$$
P(A\cap B)=P(A)\times P(B|A)
$$

### Diagram

```text
Event A Occurs
      |
      v
Find Probability of B
Given A
      |
      v
     P(B|A)
```

## Naive Bayes

Naive Bayes is introduced in the PDF as a fundamental probability topic.

The supplied pages do not provide a complete Naive Bayes formula or a worked classification example.

---

# 5. Permutations

Permutation is used when the order of selection matters.

### Formula

$$
{}^nP_r=\frac{n!}{(n-r)!}
$$

Where:

- n = Total number of items
- r = Number of items selected
- ! = Factorial

### Example

Select and arrange 3 items from 6.

$$
{}^6P_3=\frac{6!}{(6-3)!}
$$

$$
\=\frac{6!}{3!}
$$

$$
\=6\times5\times4=120
$$

**Answer: 120**

```text
6 choices → 5 choices → 4 choices

6 × 5 × 4 = 120
```

---

# 6. Combinations

Combination is used when selecting items and the order does not matter.

### Formula

$$
{}^nC_r=\frac{n!}{r!(n-r)!}
$$

### Example

Select 3 items from 6.

$$
{}^6C_3=\frac{6!}{3!(6-3)!}
$$

$$
\=\frac{6!}{3!\times3!}
$$

$$
\=\frac{720}{36}=20
$$

**Answer: 20**

### Permutation vs Combination

| Permutation   | Combination           |
| ------------- | --------------------- |
| Order matters | Order does not matter |
| Arrangement   | Selection             |
| nPr           | nCr                   |
| 6P3 = 120     | 6C3 = 20              |

**Memory trick:** Permutation = Position; Combination = Choice.

---

# 7. P-value

The PDF introduces P-value using probability-curve diagrams.

It shows probability regions, including examples marked approximately 0.9 and 0.1.

The supplied pages do not provide a complete mathematical definition or a worked P-value calculation. Therefore, this topic needs a separate detailed lesson.

---

# 8. Hypothesis Testing

Hypothesis testing is demonstrated using a coin fairness example.

## Steps shown in the PDF

1. Null Hypothesis
2. Alternative Hypothesis
3. Experiment
4. Reject or Accept the Null Hypothesis

### Coin Example

Suppose a coin is tossed 100 times.

For a fair coin:

$$
P(H)=0.5
$$

$$
P(T)=0.5
$$

### Null Hypothesis

The coin is fair.

### Alternative Hypothesis

The coin is unfair.

### Diagram

```text
       Define Hypotheses
              |
       +------+------+
       |             |
       v             v
      H0             H1
   Coin is fair   Coin is unfair
       |             |
       +------+------+
              |
              v
          Experiment
              |
              v
       Analyse Results
              |
              v
       Make a Decision
```

---

# 9. Confidence Interval

The PDF illustrates confidence regions using normal-curve diagrams.

## 95% Central Region

The notes show:

- Central region = 95%
- Left tail = 2.5%
- Right tail = 2.5%

$$
100%-95%=5%
$$

$$
\frac{5%}{2}=2.5%
$$

```text
             Normal Curve

                  /\
                /    \
              /        \
_____________/__________\_____________
           2.5%   95%   2.5%
```

## 80% Central Region

$$
100%-80%=20%
$$

$$
\frac{20%}{2}=10%
$$

```text
             Normal Curve

                  /\
                /    \
              /        \
_____________/__________\_____________
            10%   80%   10%
```

| Central Region | Left Tail | Right Tail |
| -------------- | --------: | ---------: |
| 95%            |      2.5% |       2.5% |
| 80%            |       10% |        10% |

The PDF does not provide a complete confidence interval formula or a worked interval calculation.

---

# 10. Significance Level (Alpha)

The PDF identifies alpha as the significance value.

### Alpha = 0.05

$$
\alpha=0.05
$$

The remaining area outside the 95% central region is 5%.

Each tail:

$$
\frac{5%}{2}=2.5%
$$

### Alpha = 0.20

$$
\alpha=0.20
$$

The remaining area outside the 80% central region is 20%.

Each tail:

$$
\frac{20%}{2}=10%
$$

| Alpha | Central Region | Each Tail |
| ----- | -------------: | --------: |
| 0.05  |            95% |      2.5% |
| 0.20  |            80% |       10% |

---

# ⚡ 11. Quick Revision Formulas

| Topic                             | Formula                              |
| --------------------------------- | ------------------------------------ |
| Probability                       | Favourable outcomes / Total outcomes |
| Addition — Mutually Exclusive     | P(A) + P(B)                          |
| Addition — Non-Mutually Exclusive | P(A) + P(B) − P(A ∩ B)               |
| Multiplication — Independent      | P(A) × P(B)                          |
| Multiplication — Dependent        | P(A) × P(B\|A)                       |
| Permutation                       | n! / (n-r)!                          |
| Combination                       | n! / [r!(n-r)!]                      |
| Alpha                             | Significance level                   |
| 95% Central Region                | 2.5% + 95% + 2.5%                    |
| 80% Central Region                | 10% + 80% + 10%                      |

---

# 🎤 12. Interview Questions and Answers

These questions are organized from beginner to intermediate level. The answers use the concepts and examples from the PDF.

## Level 1 — Basic Probability Questions

### Q1. What is probability?

**Answer:** Probability is a measure of the likelihood of an event occurring. It is calculated by dividing the number of favourable outcomes by the total number of possible outcomes.

$$
P(A)=\frac{\text{Favourable Outcomes}}{\text{Total Outcomes}}
$$

### Q2. What is a sample space?

**Answer:** A sample space is the set of all possible outcomes of an experiment.

Example: When rolling a die:

$$
S={1,2,3,4,5,6}
$$

### Q3. What is an event?

**Answer:** An event is a particular outcome or group of outcomes from a probability experiment.

Example: Getting an even number when rolling a die.

$$
A={2,4,6}
$$

### Q4. What is the probability of getting 6 when rolling a fair die?

**Answer:** A die has six possible outcomes, and only one outcome is 6.

$$
P(6)=\frac{1}{6}
$$

### Q5. What is the probability of getting heads or tails in a coin toss?

**Answer:** Heads and tails are mutually exclusive outcomes of a single coin toss.

$$
P(H\cup T)=\frac{1}{2}+\frac{1}{2}=1
$$

---

## Level 2 — Addition Rule Questions

### Q6. What is the addition rule of probability?

**Answer:** The addition rule calculates the probability that event A or event B occurs.

For mutually exclusive events:

$$
P(A\cup B)=P(A)+P(B)
$$

For non-mutually exclusive events:

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

### Q7. What are mutually exclusive events?

**Answer:** Two events are mutually exclusive if they cannot occur at the same time.

Example: Getting heads and tails in the same single coin toss.

### Q8. What are non-mutually exclusive events?

**Answer:** Two events are non-mutually exclusive if they can occur at the same time.

Example: Selecting a Queen or a Heart from a deck. The Queen of Hearts belongs to both events.

### Q9. Why do we subtract the intersection in the non-mutually exclusive addition rule?

**Answer:** Because the common outcome is counted twice when adding the probabilities of both events. We subtract the intersection once to avoid double counting.

### Q10. What is the probability of selecting a Queen or Heart from a standard deck?

**Answer:**

Given:

- Queens = 4
- Hearts = 13
- Queen of Hearts = 1
- Total cards = 52

$$
P(Q\cup H)=\frac{4}{52}+\frac{13}{52}-\frac{1}{52}
$$

$$
\=\frac{16}{52}=\frac{4}{13}
$$

---

## Level 3 — Multiplication Rule Questions

### Q11. What is the multiplication rule of probability?

**Answer:** The multiplication rule calculates the probability that two events occur together.

For independent events:

$$
P(A\cap B)=P(A)\times P(B)
$$

For dependent events:

$$
P(A\cap B)=P(A)\times P(B|A)
$$

### Q12. What are independent events?

**Answer:** Independent events are events where the occurrence of one event does not affect the probability of the other.

Example: Rolling a die twice.

### Q13. What are dependent events?

**Answer:** Dependent events are events where the occurrence of one event affects the probability of another event.

Example: Drawing two cards without replacing the first card.

### Q14. What is the difference between independent and dependent events?

**Answer:** In independent events, the first event does not change the probability of the second event. In dependent events, the first event can change the probability of the second event.

### Q15. What is conditional probability?

**Answer:** Conditional probability is the probability of an event occurring given that another event has already occurred.

It is represented as:

$$
P(B|A)
$$

The PDF uses it in the dependent-event multiplication rule.

### Q16. What is the probability of rolling a 5 and then a 4?

**Answer:** The two rolls are independent.

$$
P(5\cap4)=\frac{1}{6}\times\frac{1}{6}
$$

$$
\=\frac{1}{36}
$$

### Q17. What happens to the probability when drawing cards without replacement?

**Answer:** The number of remaining cards changes after the first draw. Therefore, the probability of the second draw can change, making the events dependent.

---

## Level 4 — Permutation and Combination Questions

### Q18. What is permutation?

**Answer:** Permutation is a counting method used when the order of selected items matters.

Formula:

$$
{}^nP_r=\frac{n!}{(n-r)!}
$$

### Q19. What is combination?

**Answer:** Combination is a counting method used when the order of selected items does not matter.

Formula:

$$
{}^nC_r=\frac{n!}{r!(n-r)!}
$$

### Q20. What is the main difference between permutation and combination?

**Answer:** Permutation considers the arrangement or order of items, while combination considers only the selection of items.

### Q21. How many arrangements are possible when selecting 3 items from 6?

**Answer:** Use permutation because order matters.

$$
{}^6P_3=\frac{6!}{3!}
$$

$$
\=6\times5\times4=120
$$

### Q22. How many ways can we select 3 items from 6?

**Answer:** Use combination because order does not matter.

$$
{}^6C_3=\frac{6!}{3!\times3!}
$$

$$
\=20
$$

---

## Level 5 — Hypothesis Testing Questions

### Q23. What is hypothesis testing?

**Answer:** In the PDF, hypothesis testing is demonstrated as a process of defining a null hypothesis, defining an alternative hypothesis, performing an experiment, and deciding whether to reject or accept the null hypothesis.

### Q24. What is a null hypothesis?

**Answer:** The null hypothesis is the starting assumption being tested.

In the PDF's coin example:

**Null Hypothesis:** The coin is fair.

### Q25. What is an alternative hypothesis?

**Answer:** The alternative hypothesis is the competing statement.

In the PDF's coin example:

**Alternative Hypothesis:** The coin is unfair.

### Q26. What are the steps of hypothesis testing shown in the PDF?

**Answer:**

1. Define the null hypothesis.
2. Define the alternative hypothesis.
3. Perform the experiment.
4. Decide whether to reject or accept the null hypothesis.

### Q27. What is a significance level?

**Answer:** The significance level is represented by alpha (α). The PDF illustrates alpha values of 0.05 and 0.20.

### Q28. What does alpha = 0.05 represent in the PDF's diagram?

**Answer:** It represents 5% of the area outside the central 95% region. The two tails each contain 2.5%.

### Q29. What does alpha = 0.20 represent in the PDF's diagram?

**Answer:** It represents 20% of the area outside the central 80% region. The two tails each contain 10%.

### Q30. What is a confidence interval?

**Answer:** The PDF illustrates a confidence interval concept through a central region under a normal curve. It shows a 95% central region with 2.5% in each tail and an 80% central region with 10% in each tail. A complete definition and calculation are not provided in the PDF.

### Q31. What is a P-value?

**Answer:** P-value is introduced in the PDF alongside hypothesis testing. The supplied notes do not provide a complete definition or numerical calculation, so this topic needs further study.

---

# 🧮 13. Numerical Interview Practice

Try solving these questions without looking at the answers first.

## Question 1

A fair die is rolled. What is the probability of getting an even number?

\<details> \<summary>Answer\</summary>

Even outcomes = {2, 4, 6}

Total outcomes = 6

$$
P(E)=\frac{3}{6}=\frac{1}{2}
$$

\</details>

## Question 2

A coin is tossed. What is the probability of getting heads or tails?

\<details>
\<summary>Answer\</summary>

$$
P(H\cup T)=\frac{1}{2}+\frac{1}{2}=1
$$

\</details>

## Question 3

Find the probability of rolling a 2 and then a 3.

\<details>
\<summary>Answer\</summary>

The rolls are independent.

$$
P(2\cap3)=\frac{1}{6}\times\frac{1}{6}
$$

$$
\=\frac{1}{36}
$$

\</details>

## Question 4

How many ways can 2 items be arranged from 5 items?

\<details>
\<summary>Answer\</summary>

Use permutation.

$$
{}^5P_2=\frac{5!}{3!}
$$

$$
\=5\times4=20
$$

\</details>

## Question 5

How many ways can 2 items be selected from 5 items?

\<details>
\<summary>Answer\</summary>

Use combination.

$$
{}^5C_2=\frac{5!}{2!\times3!}
$$

$$
\=\frac{20}{2}=10
$$

\</details>

## Question 6

A confidence region is 95%. What percentage is in each tail if the tails are equal?

\<details>
\<summary>Answer\</summary>

$$
100%-95%=5%
$$

$$
5%/2=2.5%
$$

Each tail contains 2.5%.

\</details>

---

# 🧠 14. Interview Memory Tricks

| Question                | Remember               |
| ----------------------- | ---------------------- |
| Probability             | Favourable / Total     |
| Addition Rule           | OR                     |
| Multiplication Rule     | AND                    |
| Mutually Exclusive      | No overlap             |
| Non-Mutually Exclusive  | Overlap                |
| Independent             | No effect              |
| Dependent               | First affects second   |
| Conditional Probability | Given that             |
| Permutation             | Position matters       |
| Combination             | Selection only         |
| Null Hypothesis         | Starting assumption    |
| Alternative Hypothesis  | Competing claim        |
| Alpha                   | Significance level     |
| Confidence Region       | Central area and tails |

---

# 📝 15. Suggested Interview Preparation Order

1. Explain probability in your own words.
2. Practice dice and coin examples.
3. Explain mutually exclusive and non-mutually exclusive events.
4. Solve addition-rule questions.
5. Explain independent and dependent events.
6. Solve multiplication-rule questions.
7. Understand conditional probability.
8. Practice permutation and combination.
9. Explain null and alternative hypotheses.
10. Revise confidence regions and significance levels.
11. Study P-value and Naive Bayes in more detail separately.

---

# ✅ 16. Source Coverage Checklist

- [x] Probability definition and die example
- [x] Addition Rule
- [x] Mutually Exclusive Events
- [x] Non-Mutually Exclusive Events
- [x] Coin toss example
- [x] Dice addition example
- [x] Queen or Heart example
- [x] Multiplication Rule
- [x] Independent Events
- [x] Dependent Events
- [x] Conditional Probability notation
- [x] Naive Bayes introduction
- [x] Permutation
- [x] Combination
- [x] P-value introduction
- [x] Hypothesis Testing
- [x] Null Hypothesis
- [x] Alternative Hypothesis
- [x] Coin fairness example
- [x] Confidence Interval diagrams
- [x] Significance Level
- [x] Alpha = 0.05
- [x] Alpha = 0.20
- [x] Interview Questions and Answers
- [x] Numerical Interview Practice

---

## 🎯 Final Interview Tip

For every probability question, follow this order:

**Identify the event → Decide OR or AND → Check overlap or dependency → Select the correct formula → Substitute values → Explain the answer.**
