# Predicting Solder Paste Inspection Defects in PCB Manufacturing

**ISE 291 – Introduction to Data Science · KFUPM · Term 261 · Team 7**

This repository contains our ISE 291 term project. We used real machine data from a printed circuit board (PCB) production line to find out whether solder paste measurements can predict which pads are defective, and which measurements matter most.

> Team project by **Yasmeen Aljameel**, Deemah Alhassoun and Dimah Almositeer.
> My part was **Data Discovery, Data Quality and Data Preparation** (Sections 3–6 of the notebook).

---

## 1. Project Objectives

When a PCB is assembled, a printer places solder paste on every pad, and a **Solder Paste Inspection (SPI)** machine measures each deposit. Badly printed paste causes weak joints, short circuits, rework and scrap. Defects are rare, so they are easy to miss.

**Research question:** *Can the measurements recorded by the SPI machine predict whether a pad is defective, and which measurements matter most?*

Objectives:
1. Describe the structure and quality of the SPI dataset.
2. Find and treat missing values, inconsistencies and outliers.
3. Prepare a clean, analysis-ready dataset.
4. Explore how the paste measurements relate to the inspection result.
5. Build and compare classification models taught in ISE 291.
6. Give quality-control recommendations.

---

## 2. Dataset

| Item | Details |
|:---|:---|
| Source | [PHME Data Challenge 2022](https://github.com/PHME-Datachallenge/Data-Challenge-2022) (real Bitron Spa production line) |
| File | `SPI_training_2.csv`, inspections from 26–28 July 2019 |
| Size | 1,496,345 rows (one row = one pad on one PCB), 21 variables |
| Target | `Defect`: 0 = GOOD, 1 = any SPI warning or error |
| Class balance | Highly imbalanced: only about 1.37% of pads are defective |
| License | CC BY-NC-SA 4.0 (non-commercial use) |

Key predictors: `Volume(%)`, `Height(um)`, `Area(%)`, `OffsetX(%)`, `OffsetY(%)`, `Shape(um)`.

---

## 3. Methodology

The project follows the six phases of the **Data Analytics Lifecycle**.

**Data quality checks**
- **Missing values:** 8 missing cells, all in one corrupted row.
- **Duplicates:** none found.
- **Inconsistencies:** a misspelled label (`E.Exessive`), wrong data types, a text pin name (`THERMAL1`) mixed with numbers, and date and time stored separately.
- **Outliers (IQR rule):** about 18% of rows were flagged, including about two-thirds of all defective pads.

**Data preparation**
- Filled the missing cells using domain logic: the same pad always has the same position, a whole panel is inspected at one time, and measurements took the median of the same pad on other boards. No rows were lost.
- Fixed the label typo and the data types, and combined date and time into one column.
- **Outliers:** outliers on defective pads were **kept**, because a pad is flagged *because* its measurements are abnormal, so they are the signal being predicted. Only extreme outliers (3×IQR) on GOOD pads were removed (2.8% of rows).
- Created a binary `Defect` target, one-hot encoded `PadType` and added `InspectionHour`.
- Used a **10% stratified sample** (145,418 pads) with the same class proportions as the full data, so the analysis runs on a laptop.

**Exploratory analysis:** statistical summaries and univariate, bivariate and multivariate charts.

**Modeling**
- Binary classification with three ISE 291 (Topic 8) models: **Decision Tree**, **Random Forest** and **AdaBoost**.
- 70/30 **stratified** train/test split with `random_state = 42`.
- Because the data is so imbalanced, models were compared on **sensitivity** and **balanced accuracy**, not accuracy alone.

---

## 4. Key Findings

| Model | Accuracy | Sensitivity | Specificity | Balanced accuracy | Missed defects |
|:---|---:|---:|---:|---:|---:|
| **Decision Tree** ⭐ | 99.99% | 99.00% | 100.00% | **99.50%** | **6** |
| Random Forest | 99.98% | 98.83% | 100.00% | 99.41% | 7 |
| AdaBoost | 99.72% | 80.43% | 99.99% | 90.21% | 117 |

![Confusion matrices](figures/confusion_matrices.png)

- **Accuracy alone is misleading.** AdaBoost is 99.7% accurate but misses 117 of 598 defective pads.
- **The Decision Tree was selected.** It caught 592 of 598 defects with no false alarms, and its rules are easy to interpret.
- **Paste volume is the strongest defect predictor.** `Volume(%)` accounts for about 83% of the Decision Tree's feature importance. Defective pads average about 64% volume, compared with 93% for good pads.

![Feature importance](figures/feature_importance.png)

**Limitations**
- The SPI label is set by threshold limits on these same measurements, so very high scores are expected.
- Pads from the same board can appear in both the training and test sets.
- Removing outliers only from GOOD pads makes the classes slightly easier to separate.

**Recommendations:** monitor solder paste volume and Y-offset at the printer, and test the model on new production data using a board-level train/test split.

---

## 5. Repository Structure

```
├── ISE291_Project_Report.ipynb       # Full project notebook (official course template)
├── data/
│   └── SPI_training_2_clean_sample.csv   # Cleaned 10% stratified sample used for EDA and modeling
├── figures/                           # Charts used in this README
├── presentation/
│   └── ISE291_Team7_Presentation.pdf  # 5-slide class presentation
├── requirements.txt
└── README.md
```

## 6. How to Run

1. Install the libraries: `pip install -r requirements.txt`
2. **To run the whole notebook:** download `SPI_training_2.csv.zip` from the [PHME data folder](https://github.com/PHME-Datachallenge/Data-Challenge-2022/tree/main/data) and put it in `data/`. The raw file is too large to store in this repository.
3. **To run only the analysis and models (Sections 7–9):** start from the first cell of Section 7. It loads `data/SPI_training_2_clean_sample.csv`, which is included here.

---

## References

1. D. Giordano and M. Trevisan, "PHME Data Challenge 2022," European Conference of the PHM Society, 2022. https://github.com/PHME-Datachallenge/Data-Challenge-2022
2. D. Dietrich (EMC Education Services), *Data Science and Big Data Analytics*, Wiley, 2015, ch. 2.
3. ISE 291 course notes, KFUPM, Term 261.
4. AI tools (ChatGPT, Claude) were used to help with code drafting and wording. All work was reviewed by the team.
