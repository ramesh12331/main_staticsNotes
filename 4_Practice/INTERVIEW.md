# 🎯 13. Interview Questions and Answers

## 📌 Part 1: Statistics Interview Questions

### Q1. What is Statistics?

**Answer:** Statistics is the process of collecting, organizing, analyzing, interpreting and presenting data to make decisions.

### Q2. What is Central Tendency?

**Answer:** Central Tendency represents the center or typical value of a dataset. Its three main measures are:

- Mean
- Median
- Mode

### Q3. What is Mean?

**Answer:** Mean is the average of all observations in a dataset.

**Formula:**

Mean = Sum of all values / Number of values

**Python:**
```python
np.mean(df['total_bill'])
```

### Q4. What is Median?

**Answer:** Median is the middle value of a dataset after arranging the values in ascending or descending order.

**Python:**
```python
np.median(df['total_bill'])
```

### Q5. What is Mode?

**Answer:** Mode is the most frequently occurring value in a dataset.

**Python:**
```python
statistics.mode(df['total_bill'])
```

### Q6. What is the difference between Mean, Median and Mode?

**Answer:**

| Mean | Median | Mode |
|---|---|---|
| Average | Middle value | Most frequent |
| Sensitive to outliers | Resistant to outliers | Based on frequency |
| Numerical calculation | Positional calculation | Frequency calculation |

### Q7. Which measure is most affected by outliers?

**Answer:** Mean is generally more affected by extreme values than Median and Mode.

### Q8. What is an Outlier?

**Answer:** An outlier is an observation that is unusually far away from the majority of values in a dataset.

### Q9. What is IQR?

**Answer:** IQR stands for Interquartile Range. It measures the spread of the middle 50% of the data.

**Formula:**

IQR = Q3 - Q1

### Q10. What is a Percentile?

**Answer:** A percentile indicates the value below which a given percentage of observations falls.

Example:
- 25th percentile = Q1
- 50th percentile = Median
- 75th percentile = Q3

---

## 📊 Part 2: Data Visualization Interview Questions

### Q11. What is Data Visualization?

**Answer:** Data Visualization is the graphical representation of data using charts, graphs and plots to understand patterns and trends.

### Q12. What is a Histogram?

**Answer:** A Histogram represents the frequency distribution of numerical data using bars.

**Python:**
```python
sns.histplot(df['total_bill'])
plt.show()
```

### Q13. What is KDE?

**Answer:** KDE stands for Kernel Density Estimation. It estimates the probability density distribution of continuous data using a smooth curve.

**Python:**
```python
sns.histplot(df['total_bill'], kde=True)
plt.show()
```

### Q14. What is a Boxplot?

**Answer:** A Boxplot is a statistical visualization that displays the median, quartiles, spread and potential outliers.

**Python:**
```python
sns.boxplot(x=df['total_bill'])
plt.show()
```

### Q15. What is the difference between Histogram and Boxplot?

**Answer:**

| Histogram | Boxplot |
|---|---|
| Shows frequency distribution | Shows statistical summary |
| Uses bars | Uses a box and whiskers |
| Helps understand distribution shape | Helps identify potential outliers |
| Displays frequency across bins | Displays quartiles and median |

### Q16. What is Countplot?

**Answer:** Countplot displays the number of observations in each categorical group.

**Python:**
```python
sns.countplot(x=df1['species'])
plt.show()
```

### Q17. What is the difference between Histogram and Countplot?

**Answer:**

- Histogram is mainly used for numerical data.
- Countplot is used for categorical data.

### Q18. What is Seaborn?

**Answer:** Seaborn is a Python data visualization library built on Matplotlib. It provides statistical graphs with simple syntax.

### Q19. What is Matplotlib?

**Answer:** Matplotlib is a Python library used to create graphs and visualizations such as line charts, bar charts, histograms and scatter plots.

---

## 🐍 Part 3: NumPy and Python Coding Interview Questions

### Q20. What is NumPy?

**Answer:** NumPy is a Python library used for numerical computing, mathematical operations and working with multidimensional arrays.

### Q21. What is the difference between NumPy and Pandas?

**Answer:**

| NumPy | Pandas |
|---|---|
| Works mainly with arrays | Works with Series and DataFrames |
| Numerical computing | Data manipulation and analysis |
| Supports multidimensional arrays | Supports labeled tabular data |

### Q22. How do you calculate Mean using NumPy?

**Answer:**
```python
data = [10, 20, 30, 40, 50]

np.mean(data)

# Output: 30.0
```

### Q23. How do you calculate Median using NumPy?

**Answer:**
```python
data = [10, 20, 30, 40, 50]

np.median(data)

# Output: 30.0
```

### Q24. How do you calculate Percentiles using NumPy?

**Answer:**
```python
data = [10, 20, 30, 40, 50]

np.percentile(data, [25, 50, 75])
```

### Q25. What is the purpose of np.sort()?

**Answer:** `np.sort()` arranges the elements of an array in ascending order by default.

```python
data = [30, 10, 50, 20, 40]

np.sort(data)

# Output: [10, 20, 30, 40, 50]
```

### Q26. What is Pandas DataFrame?

**Answer:** A DataFrame is a two-dimensional labeled data structure containing rows and columns.

```python
df.head()
```

### Q27. What is the difference between df.head() and df.tail()?

**Answer:**

- `df.head()` displays the first five rows by default.
- `df.tail()` displays the last five rows by default.

---

## 🌸 Part 4: Practical Interview Questions

### Q28. How do you load a built-in Seaborn dataset?

**Answer:**
```python
df = sns.load_dataset('tips')
df.head()
```

### Q29. How do you find the average restaurant bill?

**Answer:**
```python
np.mean(df['total_bill'])
```

### Q30. How do you find the median restaurant bill?

**Answer:**
```python
np.median(df['total_bill'])
```

### Q31. How do you find the most frequent restaurant bill?

**Answer:**
```python
statistics.mode(df['total_bill'])
```

### Q32. How do you visualize the distribution of sepal length?

**Answer:**
```python
sns.histplot(df1['sepal_length'], kde=True)
plt.show()
```

### Q33. How do you count the number of flowers in each species?

**Answer:**
```python
df1['species'].value_counts()
```

### Q34. How do you calculate Q1 and Q3?

**Answer:**
```python
np.percentile(df1['sepal_length'], [25, 75])
```

### Q35. How do you calculate the 99th percentile?

**Answer:**
```python
np.percentile(df1['sepal_length'], 99)
```

---

## ⭐ Part 5: Important Scenario-Based Questions

### Q36. Your dataset contains extreme values. Which statistical measure would you prefer to represent its center?

**Answer:** Median is generally preferred because it is less affected by extreme values.

### Q37. You want to understand the distribution of numerical data. Which graph would you use?

**Answer:** Histogram, because it shows the frequency distribution of numerical values.

### Q38. You want to identify potential outliers. Which visualization would you use?

**Answer:** Boxplot, because it displays quartiles, whiskers and potential outliers.

### Q39. You want to compare the frequency of different flower species. Which graph would you use?

**Answer:** Countplot, because it displays the count of each categorical value.

### Q40. You want to understand the smooth distribution of numerical data. Which method would you use?

**Answer:** KDE (Kernel Density Estimation).

---

## 🧠 Part 6: Quick Interview Revision

| Question | One-Line Answer |
|---|---|
| Mean | Average of values |
| Median | Middle value |
| Mode | Most frequent value |
| Outlier | Unusual extreme observation |
| IQR | Q3 - Q1 |
| Q1 | 25th percentile |
| Q2 | 50th percentile |
| Q3 | 75th percentile |
| Histogram | Numerical frequency distribution |
| KDE | Estimated density curve |
| Boxplot | Quartiles and potential outliers |
| Countplot | Categorical frequency |
| Percentile | Relative position in data |
| NumPy | Numerical computing |
| Pandas | Data manipulation |
| Seaborn | Statistical visualization |
| Matplotlib | Data visualization |

---

## 🎓 Interview Preparation Checklist

- [ ] Explain Mean, Median and Mode.
- [ ] Explain the impact of outliers.
- [ ] Understand IQR and Percentiles.
- [ ] Create Histogram and KDE plots.
- [ ] Create Boxplots.
- [ ] Understand Countplots.
- [ ] Practice NumPy calculations.
- [ ] Practice Pandas DataFrame operations.
- [ ] Explain the Tips dataset.
- [ ] Explain the Iris dataset.
- [ ] Practice scenario-based questions.

**Final Interview Tip:** Don't just memorize definitions. Practice writing the Python code and explaining why you selected a particular statistical method or visualization.