# 🎯 Probability & Hypothesis Testing — Final Summary

## 1. Complete Concept Flow

```text
                    PROBABILITY
                         |
             +-----------+-----------+
             |                       |
        ADDITION RULE          MULTIPLICATION RULE
             |                       |
         OR (A or B)             AND (A and B)
             |                       |
       +-----+------+          +-----+------+
       |            |          |            |
   Mutually     Non-Mutually Independent  Dependent
  Exclusive     Exclusive    Events      Events
       |            |          |            |
       v            v          v            v
   P(A)+P(B)   P(A)+P(B)   P(A)*P(B)   P(A)*P(B|A)
               -P(A∩B)

                         |
                         v
                CONDITIONAL
                 PROBABILITY
                         |
                         v
                      P(B|A)

                  COUNTING METHODS
                         |
                    +----+----+
                    |         |
               PERMUTATION COMBINATION
               Order       Order does
               matters     not matter

               STATISTICAL TESTING
                         |
             +-----------+-----------+
             |           |           |
          P-value    Hypothesis  Confidence
                      Testing    Interval
                         |
                   Significance
                     Level (α)
```

---

## 2. Most Important Formulas

### Probability Formulas

| Concept | GitHub Formula |
|---|---|
| Probability | $P(A)=\frac{\text{Favourable outcomes}}{\text{Total outcomes}}$ |
| Mutually Exclusive Addition | $P(A\cup B)=P(A)+P(B)$ |
| Non-Mutually Exclusive Addition | $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ |
| Independent Multiplication | $P(A\cap B)=P(A)\times P(B)$ |
| Dependent Multiplication | $P(A\cap B)=P(A)\times P(B\mid A)$ |
| Conditional Probability | $P(B\mid A)=\frac{P(A\cap B)}{P(A)}$ |
| Permutation | ${}^nP_r=\frac{n!}{(n-r)!}$ |
| Combination | ${}^nC_r=\frac{n!}{r!(n-r)!}$ |

### Hypothesis Testing Revision

| Concept | Remember |
|---|---|
| Null Hypothesis (H₀) | Starting assumption |
| Alternative Hypothesis (H₁) | Competing statement |
| Alpha (α) | Significance level |
| P-value | Evidence against H₀ |
| Confidence Interval | Estimated range for a population parameter |

### Confidence Region Formulas

**95% central confidence region:**

$$
2.5\%+95\%+2.5\%=100\%
$$

**80% central confidence region:**

$$
10\%+80\%+10\%=100\%
$$

---

## 3. How to Identify the Correct Formula

```text
                 READ THE QUESTION
                         |
                         v
                 Does it say OR?
                         |
                  +------+------+
                 YES            NO
                  |              |
                  v              v
            ADDITION RULE   Does it say AND?
                                 |
                          +------+------+
                         YES            NO
                          |              |
                          v              v
                   MULTIPLICATION   Check whether
                       RULE         conditional probability
                          |
                          v
                Are events independent?
                          |
                    +-----+-----+
                   YES         NO
                    |           |
                    v           v
                 P(A)*P(B)  P(A)*P(B|A)
```

For counting questions:

```text
             DOES ORDER MATTER?
                      |
                +-----+-----+
               YES         NO
                |           |
                v           v
           PERMUTATION  COMBINATION
```

---

## 4. Five Numerical Results to Remember

| Problem | Calculation | Answer |
|---|---|---:|
| Roll a 6 on a die | 1/6 | 0.1667 |
| Heads or tails (either outcome) | 1/2 + 1/2 | 1 |
| Roll 5 then 4 | 1/6 × 1/6 | 1/36 |
| Arrange 3 from 6 | 6P3 | 120 |
| Select 3 from 6 | 6C3 | 20 |

### Card Example

Probability of selecting a Queen or Heart:

$$
P(Q\cup H)=\frac{4}{52}+\frac{13}{52}-\frac{1}{52}
$$

$$
P(Q\cup H)=\frac{16}{52}=\frac{4}{13}
$$

---

## 5. Interview One-Line Answers

| Interview Question | Short Answer |
|---|---|
| What is probability? | Likelihood of an event occurring. |
| What is sample space? | Set of all possible outcomes. |
| What is an event? | A particular outcome or group of outcomes. |
| What are mutually exclusive events? | Events that cannot occur together. |
| What are non-mutually exclusive events? | Events that can overlap. |
| What are independent events? | One event does not affect the other. |
| What are dependent events? | One event affects the probability of another. |
| What is conditional probability? | Probability of an event given another event. |
| What is permutation? | Arrangement where order matters. |
| What is combination? | Selection where order does not matter. |
| What is a null hypothesis? | The starting assumption being tested. |
| What is an alternative hypothesis? | The competing hypothesis. |
| What is alpha? | The significance level used in hypothesis testing. |

---

## 6. Common Mistakes to Avoid

1. Do not use the simple addition rule when events overlap.
2. Do not forget to subtract the intersection in non-mutually exclusive events.
3. Do not treat dependent events as independent.
4. When drawing without replacement, check whether the number of remaining outcomes changes.
5. Do not confuse permutation with combination.
6. Do not confuse the central confidence region with the tail probabilities.
7. Do not treat alpha and P-value as the same concept.

---

## 7. Topics That Need More Study

The PDF introduces these subjects but does not explain them completely:

- **Naive Bayes:** Needs its probability formula and a classification example.
- **P-value:** Needs its definition, interpretation, and numerical examples.
- **Confidence Interval:** Needs the interval formula and a worked calculation.
- **Hypothesis Testing:** Needs a complete worked example, including the decision process.

These are important topics to study beyond the supplied notes.

---

## 8. My Recommended Study Strategy

| Step | What to Do |
|---|---|
| 1 | Understand probability using coins and dice. |
| 2 | Practice both addition rules. |
| 3 | Practice independent and dependent events. |
| 4 | Solve conditional probability examples. |
| 5 | Practice permutation and combination. |
| 6 | Understand null and alternative hypotheses. |
| 7 | Revise alpha and confidence-region diagrams. |
| 8 | Study P-value and Naive Bayes in more detail. |

---

## 🧠 Final Memory Formula

**OR → Addition**

**AND → Multiplication**

**No overlap → Mutually Exclusive**

**Overlap → Non-Mutually Exclusive**

**No effect on each other → Independent**

**First event changes second → Dependent**

**Order matters → Permutation**

**Order doesn't matter → Combination**

**H₀ → Starting assumption**

**H₁ → Alternative claim**

**α → Significance level**

---

## 🎯 Final Takeaway

Probability helps us measure uncertainty. Addition and multiplication rules help calculate event probabilities. Permutations and combinations count possible arrangements and selections. Hypothesis testing uses sample evidence to evaluate a claim, while confidence-region diagrams and significance levels help describe statistical decisions.

**My advice:** Master the four main distinctions — OR vs AND, overlap vs no overlap, independent vs dependent, and permutation vs combination. These are the foundation of this PDF's probability topics.

---

## 📌 GitHub Formula Display Tips

Use these formats in your README:

**Inline formula:**

```markdown
$P(A)=\frac{1}{6}$
```

**Separate formula:**

```markdown
$$
P(A)=\frac{1}{6}
$$
```

**Avoid this format in GitHub README:**

```markdown
\(P(A)=\frac{1}{6}\)
```

Use `$...$` and `$$...$$` for reliable GitHub math rendering.