# Data Mining Techniques in Healthcare System using WEKA

A micro project submitted to CMR Institute of Technology in partial fulfillment of the
**Data Mining and Data Analytics Laboratory**, III B.Tech I Semester, CSE (AI & ML).

**Guide:** Dr. S. Dhanalakshmi (Assistant Professor, CSE — AI & ML)

**Team:**
| Name | Roll No. |
|---|---|
| A. Sadwika | 21R01A6601 |
| A. Rahul Siddartha | 21R01A6602 |
| A. Vamshi | 21R01A6603 |
| B. Ranjeeth Kumar | 21R01A6604 |
| B. Shashidhar | 21R01A6605 |
| B. Chandravathi | 21R01A6606 |
| B. Sri Bhavith | 21R01A6607 |

---

## Abstract

Healthcare generates huge volumes of data, and data mining offers powerful ways to uncover
hidden patterns and knowledge from it. This project applies data mining techniques to
healthcare data using **WEKA** (Waikato Environment for Knowledge Analysis), an open-source
tool for data mining and machine learning. It covers classification, clustering, and
association rule mining, and demonstrates how these techniques support disease prediction,
patient risk stratification, and treatment recommendation.

## Introduction

Data mining, a subfield of AI, extracts valuable insights and patterns from large datasets.
In healthcare, it plays a key role in improving diagnoses, predicting disease outbreaks, and
personalizing treatment plans. The growth of electronic health records (EHRs) has produced
vast, complex datasets that require sophisticated analytical tools to extract meaningful
patterns — data mining fills that gap.

WEKA provides a comprehensive, user-friendly suite of tools for data preprocessing,
classification, clustering, association rule mining, and visualization, making it a strong
choice for healthcare analytics.

## Algorithms Used

### 1. Classification
Predicts the class label of a data point based on its features — used for disease diagnosis,
risk prediction, and treatment outcome prediction.
- Examples: Naive Bayes, Decision Trees (J48, ID3), Support Vector Machines (SVM), k-NN,
  Logistic Regression, Artificial Neural Networks, Random Forest, Bagging, Boosting.

### 2. Clustering
Groups similar data points based on shared features — helps identify patient subgroups with
similar characteristics for personalized treatment.
- Examples: K-means, Hierarchical Clustering, DBSCAN.

### 3. Association Rule Mining
Identifies relationships between variables to discover hidden patterns and correlations —
useful for finding disease risk factors or predicting adverse events.
- Examples: Apriori, FP-Growth, Eclat, H-Mine.

### 4. Regression
Predicts continuous values (e.g., blood pressure, cholesterol) from other features — useful
for modeling relationships and forecasting outcomes.
- Examples: Linear Regression, Logistic Regression, Ridge Regression, Lasso Regression,
  Polynomial Regression.

## Requirement Specifications

**Software**
- WEKA Data Mining Software (latest version)
- Java Runtime Environment (JRE 8+)
- OS: Windows, macOS, or Linux

**Hardware**
- Multi-core CPU recommended
- 8 GB+ RAM recommended
- Sufficient storage (SSD preferred)
- GPU: optional, mainly CPU-bound
- Stable network connection if data is remote

## Case Study: Predicting Heart Disease

The Cleveland Heart Disease dataset (303 patients) was analyzed in WEKA, using attributes
such as age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar,
resting ECG results, max heart rate, exercise-induced angina, ST depression, slope of the
peak exercise ST segment, number of major vessels, and thallium stress test results.

- **Algorithm used:** J48 decision tree
- **Accuracy achieved:** 83%

**Benefits of using WEKA in healthcare**
- Open-source and free to use — accessible even for budget-constrained organizations
- Large, active user community for support
- Improved diagnosis and disease prediction
- Enables personalized medicine and targeted interventions
- Reduced healthcare costs and more efficient resource allocation
- Improved patient outcomes

**Example healthcare applications**
- Disease prediction from medical history, symptoms, and lab tests
- Treatment recommendation based on individual characteristics
- Patient readmission risk assessment for early intervention
- Fraud detection via anomaly detection on healthcare claims

## Implementation

Sample dataset used (see [`healthcare.arff`](./healthcare.arff)):

```
@relation Healthcare

@attribute Age numeric
@attribute Gender {Male, Female}
@attribute BloodPressure numeric
@attribute Cholesterol {Normal, High, VeryHigh}
@attribute Diabetes {0, 1}
@attribute HeartDisease {0, 1}

@data
30, Male, 120, Normal, 0, 0
45, Female, 140, High, 1, 1
55, Male, 130, Normal, 0, 0
35, Female, 110, Normal, 1, 0
50, Male, 150, VeryHigh, 1, 1
40, Female, 125, High, 0, 0
```

**Limitations of this sample dataset**
- Very small — not representative of the general population
- Missing details such as specific medication or surgery received
- No information on illness severity

## Results

The project walks through the WEKA Explorer workflow:

1. **Data Preprocessing** — loading and inspecting the `Healthcare` relation, attribute
   statistics, and class distribution visualization.
2. **Classification with Naive Bayes** — 10-fold cross-validation, per-attribute
   probability summaries (Age, Gender, BloodPressure, Cholesterol, Diabetes).
3. **Clustering with Hierarchical Clustering** — cluster assignment of instances by
   `HeartDisease` class, with incorrectly clustered instance rate reported.
4. **Classification with J48** — pruned decision tree using `BloodPressure` as the
   primary split, producing 2 leaves and a tree size of 3.
5. **Classification with ID3** — 10-fold cross-validation on an `Age`-based dataset,
   including confusion matrix and per-class TP/FP/precision/recall/F-measure.

*(Screenshots of the WEKA Explorer for each step are in the original PDF report.)*

## Conclusion

Data mining plays a crucial role in transforming healthcare. By leveraging tools like WEKA,
healthcare professionals can extract valuable insights from data, improve decision-making,
and ultimately provide better patient care. As techniques evolve and healthcare data becomes
more accessible, further advancements in personalized medicine, disease prevention, and
healthcare delivery are expected.

## Future Scope

Continued application of WEKA's classification, clustering, and association rule mining
capabilities can further optimize treatment plans and uncover patterns in diverse healthcare
datasets — supporting more informed decision-making and improved patient outcomes at scale.

## References

- [Analysis of Weka Data Mining Techniques for Heart Disease Prediction](https://www.ijmedrev.com/article_107189.html)
- [Data Mining in Healthcare — U-Next](https://u-next.com/blogs/data-science/data-mining-in-healthcare/)
- [Comparative Analysis of Data Mining Tools and Classification Techniques using WEKA in Medical Bioinformatics — ResearchGate](https://www.researchgate.net/publication/259738087_Comparative_Analysis_of_Data_Mining_Tools_and_Classification_Techniques_using_WEKA_in_Medical_Bioinformatics)
- [Dengue Disease Prediction using Weka Data Mining Tool (arXiv)](https://arxiv.org/pdf/1502.05167)

---

*CMR Institute of Technology (UGC Autonomous), Kandlakoya, Medchal Road, Hyderabad — 2023–2024*
