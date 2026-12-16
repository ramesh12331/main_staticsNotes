# 📊 Probability and Hypothesis Testing — README

> **Source:** `1.pdf` — 27 handwritten pages  
> **Purpose:** Beginner-friendly study notes based on the supplied PDF.  
> **Approach:** Follow the source topics, examples, formulas, and sequence. Where the PDF only introduces a topic or does not provide a complete explanation, that limitation is mentioned.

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
5. Naive Bayes — introductory reference
6. Permutations
7. Combinations
8. P-value
9. Hypothesis Testing
10. Confidence Interval
11. Significance Level (Alpha)

---

# 🧭 1. Probability Learning Map

```text
             PROBABILITY
                  |
          +-------+-------+
          |               |
      ADDITION        MULTIPLICATION
        RULE              RULE
          |               |
      +---+---+       +---+---+
      |       |       |       |
   Mutually  Non-  Independent Dependent
  Exclusive Mutually Events    Events
             Exclusive
          |
          v
   CONDITIONAL
   PROBABILITY
          |
          v
      Naive Bayes

       COUNTING METHODS
             |
        +----+----+
        |         |
   Permutation Combination

       STATISTICAL TESTING
             |
      +------+-------+
      |      |       |
   P-value  Hypothesis  Confidence
             Testing    Interval
                |
         Significance Level
              Alpha
```

---

# 2. Probability Fundamentals

## 2.1 What is Probability?

Probability is a measure of the likelihood of an event.

It tells us how likely an event is to happen.

### Basic Formula

$$
P(A)=
\frac{\text{Number of favourable outcomes}}
{\text{Total number of possible outcomes}}
$$

Where:

- P(A) = Probability of event A
- Favourable outcomes = Outcomes that satisfy the event
- Possible outcomes = All outcomes in the sample space

## 2.2 Example: Rolling a Die

A standard die has six possible outcomes.

```text
       DIE

    +---+---+---+
    | 1 | 2 | 3 |
    +---+---+---+
    | 4 | 5 | 6 |
    +---+---+---+
```

Sample space:

$$
S=\{1,2,3,4,5,6\}
$$

Find the probability of getting 6.

There is only one favourable outcome.

$$
P(6)=\frac{1}{6}
$$

<text>**Answer:** Probability of getting 6 is 1/6.</text>

---

# 3. Addition Rule of Probability

The addition rule is used when finding the probability of event A **OR** event B.

The PDF explains two types:

1. Mutually Exclusive Events
2. Non-Mutually Exclusive Events

## 3.1 Mutually Exclusive Events

Two events are mutually exclusive if they cannot occur at the same time.

### Example: Tossing a Coin

Possible outcomes:

```text
       COIN TOSS
           |
       +---+---+
       |       |
      HEADS   TAILS
```

Getting heads and tails on the same single toss cannot happen.

### Formula

$$
P(A\cup B)=P(A)+P(B)
$$

Here, A and B cannot occur together.

### Example

Find the probability of getting heads or tails.

$$
P(H)=\frac{1}{2}
$$

$$
P(T)=\frac{1}{2}
$$

Using the addition rule:

$$
P(H\cup T)=P(H)+P(T)
$$

$$
=\frac{1}{2}+\frac{1}{2}
$$

$$
=1
$$

**Answer: 1**

### Example: Rolling a Die

Find the probability of getting 1, 3, or 6.

$$
P(1\cup3\cup6)=P(1)+P(3)+P(6)
$$

$$
=\frac{1}{6}+\frac{1}{6}+\frac{1}{6}
$$

$$
=\frac{3}{6}=\frac{1}{2}
$$

**Answer: 1/2**

### Simple Diagram

```text
Event A       Event B
  HEADS        TAILS
     \          /
      \        /
       ADDITION
          |
          v
      P(A) + P(B)
```

## 3.2 Non-Mutually Exclusive Events

Two events are non-mutually exclusive when they can occur at the same time.

The PDF uses the example of selecting a card that is a Queen OR a Heart.

A card can be both a Queen and a Heart.

### Example: Queen or Heart

A standard deck contains 52 cards.

Given:

$$
P(Q)=\frac{4}{52}
$$

$$
P(H)=\frac{13}{52}
$$

The Queen of Hearts belongs to both events.

$$
P(Q\cap H)=\frac{1}{52}
$$

### Addition Rule

$$
P(A\cup B)=P(A)+P(B)-P(A\cap B)
$$

Substitute the values:

$$
P(Q\cup H)=
\frac{4}{52}+\frac{13}{52}-\frac{1}{52}
$$

$$
=\frac{16}{52}
$$

$$
=\frac{4}{13}
$$

**Answer: 4/13**

### Why Do We Subtract the Intersection?

The Queen of Hearts is counted once in the Queen event and once in the Heart event.

We subtract the overlap to avoid counting it twice.

### Simple Venn Diagram

```text
       Event A              Event B
      (Queens)              (Hearts)

        _______             _______
       /       \           /       \
      /         \_________/         \
     |          |  Q of H |          |
      \         /---------\         /
       \_______/           \_______/

                Overlap
```

### 🧠 Addition Rule Memory Trick

| Event Type | Formula |
|---|---|
| Mutually Exclusive | P(A) + P(B) |
| Non-Mutually Exclusive | P(A) + P(B) − P(A ∩ B) |

**Remember:**
- Mutually exclusive → No overlap.
- Non-mutually exclusive → Overlap exists.
- Subtract the overlap to avoid double counting.

---

# 4. Multiplication Rule of Probability

The multiplication rule is used when finding the probability of event A **AND** event B.

The PDF discusses:

1. Independent Events
2. Dependent Events

## 4.1 Independent Events

Two events are independent if the occurrence of one event does not affect the other event.

### Example: Rolling a Die Twice

Rolling a die two times:

- First roll does not affect the second roll.
- Both rolls are independent.

### Formula

$$
P(A\cap B)=P(A)\times P(B)
$$

### Example: Getting 5 and Then 4

Find the probability of rolling a 5 first and then a 4.

Probability of getting 5:

$$
P(5)=\frac{1}{6}
$$

Probability of getting 4:

$$
P(4)=\frac{1}{6}
$$

Using multiplication rule:

$$
P(5\text{ and }4)=
\frac{1}{6}\times\frac{1}{6}
$$

$$
=\frac{1}{36}
$$

**Answer: 1/36**

### Diagram

```text
       FIRST ROLL
            |
         Get 5
            |
            v
       SECOND ROLL
            |
         Get 4
            |
            v
     Multiply Probabilities
            |
            v
           1/36
```

## 4.2 Dependent Events

Two events are dependent when the occurrence of the first event affects the probability of the second event.

### Example: Drawing Cards

The PDF asks:

What is the probability of drawing a Queen and then an Ace from a deck of cards?

The first card is not replaced before drawing the second card.

Therefore, the total number of cards changes.

### Formula

$$
P(A\cap B)=P(A)\times P(B|A)
$$

Where:

- P(A) = Probability of first event
- P(B|A) = Probability of B given that A has occurred

### Example: Queen and Then Ace

First event: Drawing a Queen.

$$
P(Q)=\frac{4}{52}
$$

After drawing a Queen, 51 cards remain.

There are still 4 Aces.

$$
P(A|Q)=\frac{4}{51}
$$

Using multiplication rule:

$$
P(Q\cap A)=
\frac{4}{52}\times\frac{4}{51}
$$

$$
=\frac{16}{2652}
$$

### Diagram

```text
       START
         |
         v
   Draw First Card
         |
       Queen
         |
         v
    51 Cards Remain
         |
         v
   Draw Second Card
         |
         Ace
         |
         v
   Multiply Conditional
      Probabilities
```

### Independent vs Dependent Events

| Independent Events | Dependent Events |
|---|---|
| One event does not affect the other | First event affects the second |
| Probability remains unchanged | Probability can change |
| Example: Rolling a die twice | Example: Drawing cards without replacement |
| P(A ∩ B) = P(A) × P(B) | P(A ∩ B) = P(A) × P(B\|A) |

### 🧠 Multiplication Rule Memory Trick

- Independent → Multiply ordinary probabilities.
- Dependent → Multiply by conditional probability.

---

# 5. Conditional Probability and Naive Bayes

The PDF introduces Naive Bayes as a fundamental probability topic.

It also shows conditional probability notation in the dependent-events example.

## 5.1 Conditional Probability Notation

$$
P(B|A)
$$

Read this as:

**Probability of B given that A has occurred.**

The dependent-event formula shown in the notes is:

$$
P(A\cap B)=P(A)\times P(B|A)
$$

### Concept Diagram

```text
Event A Occurs
      |
      v
Probability of B
Given A
      |
      v
     P(B|A)
```

**Source note:** Naive Bayes is named in the PDF, but a complete Naive Bayes formula or worked classification example is not provided in the supplied pages.

---

# 6. Counting Methods

The PDF introduces two counting methods:

1. Permutation
2. Combination

They are used to count possible arrangements or selections.

## 6.1 Permutation

Permutation is used when the order of selection matters.

### Example: School Trip

The PDF gives a school-trip example with six items:

- Dairy Milk
- 5 Star
- Milky Bar
- Eclairs
- Cadbury Silk
- One additional item in the six-item list

Three items are assigned in order.

The handwritten calculation is:

$$
6\times5\times4=120
$$

### Permutation Formula

$$
{}^nP_r=\frac{n!}{(n-r)!}
$$

Where:

- n = Total number of items
- r = Number of items selected
- ! = Factorial

### Example

Given:

$$
n=6,\quad r=3
$$

$$
{}^6P_3=\frac{6!}{(6-3)!}
$$

$$
=\frac{6!}{3!}
$$

$$
=\frac{6\times5\times4\times3!}{3!}
$$

$$
=6\times5\times4
$$

$$
=120
$$

**Answer: 120**

### Simple Diagram

```text
       6 ITEMS
          |
          v
     FIRST POSITION
       6 choices
          |
          v
    SECOND POSITION
       5 choices
          |
          v
     THIRD POSITION
       4 choices
          |
          v
      6 × 5 × 4
          |
          v
         120
```

## 6.2 Combination

Combination is used when selecting items and the order does not matter.

### Example

The PDF shows selecting three items from six:

- Dairy Milk
- Gems
- Eclairs

### Combination Formula

$$
{}^nC_r=\frac{n!}{r!(n-r)!}
$$

Where:

- n = Total number of items
- r = Number of items selected
- ! = Factorial

### Example

Given:

$$
n=6,\quad r=3
$$

$$
{}^6C_3=
\frac{6!}{3!(6-3)!}
$$

$$
=\frac{6!}{3!\times3!}
$$

$$
=\frac{720}{6\times6}
$$

$$
=\frac{720}{36}
$$

$$
=20
$$

**Answer: 20**

### Permutation vs Combination

| Permutation | Combination |
|---|---|
| Arrangement | Selection |
| Order matters | Order does not matter |
| Uses nPr | Uses nCr |
| Formula: n!/(n-r)! | Formula: n!/[r!(n-r)!] |
| Example: Assigning positions | Example: Selecting a group |

### 🧠 Memory Trick

**Permutation = Position**

**Combination = Choice**

---

# 7. P-value

The PDF introduces P-value and shows a diagram with probability regions.

P-value is discussed alongside hypothesis testing, confidence interval, and significance value.

### Visual Concept from the PDF

The handwritten notes show:

- A probability curve.
- A region marked approximately 0.9.
- A smaller region marked approximately 0.1.

```text
          Probability Curve

              /\
             /  \
            /    \
___________/______\___________
          |        |
       Region    Region
        0.1        0.9
```

The PDF does not provide a complete mathematical definition or a worked P-value calculation.

**Study note:** P-value is introduced as a topic in the source. A detailed definition and calculation should be studied separately.

---

# 8. Hypothesis Testing

The PDF demonstrates hypothesis testing using a coin fairness example.

The purpose of the example is to test whether a coin is fair or unfair.

## 8.1 Coin Toss Example

Suppose a coin is tossed 100 times.

The notes show:

- Number of tosses = 100
- Number of heads = 50
- The coin is considered fair in the example.

For a fair coin:

$$
P(H)=0.5
$$

$$
P(T)=0.5
$$

### Hypothesis Testing Steps

The PDF lists four steps:

1. Null Hypothesis
2. Alternative Hypothesis
3. Experiment
4. Reject or Accept the Null Hypothesis

### Null Hypothesis

The coin is fair.

### Alternative Hypothesis

The coin is unfair.

### Diagram

```text
           COIN TEST
               |
               v
        Define Hypotheses
               |
       +-------+-------+
       |               |
       v               v
   Null Hypothesis   Alternative
    Coin is Fair     Coin is Unfair
       |               |
       +-------+-------+
               |
               v
           Experiment
               |
               v
       Analyse the Result
               |
               v
      Reject or Accept
      Null Hypothesis
```

## 8.2 Shady Coin Example

The PDF also shows an example labelled "Shady Coin."

It illustrates a situation in which heads are observed repeatedly, with the probability of heads marked as 100%.

The example is used to discuss testing whether the coin is fair.

```text
          COIN EXPERIMENT
                |
                v
         Repeated Head Results
                |
                v
        Examine the Distribution
                |
                v
         Test the Hypothesis
```

**Source note:** The handwritten notes do not provide a complete numerical test statistic or a full worked hypothesis-test calculation.

---

# 9. Confidence Interval

The PDF introduces confidence intervals using a normal-curve diagram.

It shows the central area and the tail areas.

## 9.1 95% Confidence Interval Diagram

The notes show:

- Central region = 95%
- Left tail = 2.5%
- Right tail = 2.5%

```text
                  Normal Curve

                       /\
                     /    \
                   /        \
__________________/__________\________________
              2.5%    95%    2.5%
```

### Calculation

$$
100\%-5\%=95\%
$$

The 5% outside the central region is split equally between the two tails:

$$
\frac{5\%}{2}=2.5\%
$$

Therefore:

- Left tail = 2.5%
- Central region = 95%
- Right tail = 2.5%

## 9.2 80% Confidence Region

The PDF also shows an 80% central region.

$$
100\%-80\%=20\%
$$

Split the remaining 20% equally:

$$
\frac{20\%}{2}=10\%
$$

```text
                  Normal Curve

                       /\
                     /    \
                   /        \
__________________/__________\________________
               10%    80%    10%
```

### Comparison

| Central Region | Remaining Area | Each Tail |
|---|---:|---:|
| 95% | 5% | 2.5% |
| 80% | 20% | 10% |

**Source note:** The PDF illustrates these regions but does not provide a complete confidence interval formula or a worked interval calculation.

---

# 10. Significance Level (Alpha)

The PDF identifies the significance value using the Greek letter alpha.

### Notation

$$
\alpha=0.05
$$

The notes label this as the significance value and connect it with the domain expert's decision.

The PDF also compares:

$$
\alpha=0.05
$$

and

$$
\alpha=0.20
$$

## 10.1 Alpha = 0.05

When the central region is 95%:

$$
100\%-95\%=5\%
$$

Each tail contains:

$$
\frac{5\%}{2}=2.5\%
$$

```text
             Alpha = 0.05

                  95%
             <----------->
                 /\
               /    \
______________/______\______________
           2.5%      2.5%
```

## 10.2 Alpha = 0.20

When the central region is 80%:

$$
100\%-80\%=20\%
$$

Each tail contains:

$$
\frac{20\%}{2}=10\%
$$

```text
             Alpha = 0.20

                  80%
             <----------->
                 /\
               /    \
______________/______\______________
            10%      10%
```

### Comparison

| Significance Level | Central Region | Left Tail | Right Tail |
|---|---:|---:|---:|
| 0.05 | 95% | 2.5% | 2.5% |
| 0.20 | 80% | 10% | 10% |

### 🧠 Memory Trick

- Alpha = 0.05 → 5% outside → 2.5% in each tail.
- Alpha = 0.20 → 20% outside → 10% in each tail.

---

# ⚡ 11. Quick Revision Sheet

| Concept | Quick Meaning / Formula |
|---|---|
| Probability | Favourable outcomes ÷ Total possible outcomes |
| Mutually Exclusive | Events cannot occur together |
| Addition Rule — Mutually Exclusive | P(A) + P(B) |
| Addition Rule — Non-Mutually Exclusive | P(A) + P(B) − P(A ∩ B) |
| Independent Events | One event does not affect the other |
| Multiplication Rule — Independent | P(A) × P(B) |
| Dependent Events | First event affects the second |
| Multiplication Rule — Dependent | P(A) × P(B\|A) |
| Conditional Probability | Probability of B given A |
| Permutation | Order matters |
| Permutation Formula | n! / (n-r)! |
| Combination | Order does not matter |
| Combination Formula | n! / [r!(n-r)!] |
| Null Hypothesis | Coin is fair in the example |
| Alternative Hypothesis | Coin is unfair in the example |
| Confidence Region | Central area shown under the curve |
| Alpha | Significance level |
| Alpha = 0.05 | 95% central region, 2.5% each tail |
| Alpha = 0.20 | 80% central region, 10% each tail |

---

# 🧠 12. Memory Tricks

| Topic | Remember |
|---|---|
| Probability | Favourable / Total |
| Addition Rule | OR |
| Multiplication Rule | AND |
| Mutually Exclusive | No overlap |
| Non-Mutually Exclusive | Overlap exists |
| Independent | No effect on each other |
| Dependent | First affects second |
| Conditional Probability | Given that |
| Permutation | Position matters |
| Combination | Choice only |
| Null Hypothesis | Starting assumption |
| Alternative Hypothesis | Opposite claim |
| Alpha | Significance level |
| Confidence Interval | Central region and tail areas |

---

# 📝 13. Suggested Revision Order

1. Understand probability with dice and coins.
2. Learn mutually exclusive events.
3. Practice the addition rule.
4. Understand non-mutually exclusive events using cards.
5. Learn independent events.
6. Practice the multiplication rule.
7. Understand dependent events and conditional probability.
8. Learn permutations.
9. Learn combinations.
10. Understand the P-value topic.
11. Study the steps of hypothesis testing.
12. Understand the confidence interval diagrams.
13. Revise significance level and alpha.

---

# 🎮 14. One-Minute Concept Navigation

```text
🎲 PROBABILITY
      |
      v
➕ ADDITION RULE
      |
      +---- Mutually Exclusive
      |
      +---- Non-Mutually Exclusive
      |
      v
✖️ MULTIPLICATION RULE
      |
      +---- Independent
      |
      +---- Dependent
      |
      v
🔗 CONDITIONAL PROBABILITY
      |
      v
🔢 COUNTING METHODS
      |
      +---- Permutation
      |
      +---- Combination
      |
      v
📊 HYPOTHESIS TESTING
      |
      +---- P-value
      |
      +---- Confidence Interval
      |
      +---- Significance Level
```

---

# ✅ 15. Source Coverage Checklist

- [x] Probability definition
- [x] Probability of rolling a die
- [x] Addition Rule
- [x] Mutually Exclusive Events
- [x] Non-Mutually Exclusive Events
- [x] Coin toss example
- [x] Dice addition example
- [x] Queen or Heart card example
- [x] Multiplication Rule
- [x] Independent Events
- [x] Dependent Events
- [x] Rolling a die twice
- [x] Drawing Queen and then Ace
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

---

## 🎯 Final Study Reminder

**Understand the event → Identify the rule → Write the formula → Substitute the values → Solve the example → Revise the concept.**

> **Important:** This README follows the topics and examples visible in the supplied handwritten PDF. P-value, Naive Bayes, and confidence intervals are only partially introduced in the source, so their missing formulas and explanations have not been invented.