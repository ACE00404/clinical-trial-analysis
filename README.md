# Clinical Trial Data Wrangling & EDA: Auralin vs. Novodra

A complete data project covering the full pipeline from messy, multi-source clinical trial data to cleaned datasets and exploratory data analysis — built around a (simulated) Phase III clinical trial comparing a new oral insulin (**Auralin**) against the existing injectable standard (**Novodra**).

## Project Background

500 patients with elevated HbA1c were screened, of which 350 qualified for the trial. None had previously used Auralin or Novodra. All patients first spent time on Novodra to establish a baseline HbA1c level and insulin dose. After that baseline period:

- 175 patients switched to **Auralin** for 24 weeks
- 175 patients continued on **Novodra** for 24 weeks

HbA1c (a 3-month blood sugar average) and insulin dosage were recorded at the start and end of the 24-week treatment period, along with any adverse reactions.

**Business question:** Is Auralin (the new oral insulin) effective and safe enough to be considered a viable alternative to Novodra (the injectable standard)?

## Project Structure

```
clinical-trial-data/
├── Raw Datasets/              # Original, unmodified source files
│   ├── patients.csv
│   ├── treatments.csv
│   ├── treatments_cut.csv
│   ├── adverse_reactions.csv
│   └── clinical_trial.xlsx    # raw tables exported together for manual assessment
├── Cleaning Notebook/
│   └── Clinical_Trials.ipynb  # full data assessment + cleaning process
├── Cleaned Datasets/
│   ├── patients_cleaned.csv
│   └── treatments_cleaned.csv
└── EDA/
    └── Clinical_Trials_EDA.ipynb   # exploratory analysis on the cleaned data
```

## Data Cleaning

The cleaning notebook follows a structured **Assess → Define → Code → Test** workflow, addressing two separate categories of problems:

**Tidiness (structural) issues**
- `treatments` and `treatments_cut` existed as separate tables and were combined
- `auralin` / `novodra` dosage columns (formatted as `"start-end"` strings) were melted into a single `type` + `dosage_range` structure, then split into numeric `dosage_start` / `dosage_end` columns
- `adverse_reactions` was merged into the main treatment table rather than kept standalone

**Quality issues**
- Missing values in patient address fields (completeness)
- Inconsistent state name formats — full names vs. abbreviations (consistency)
- Invalid 4-digit zip codes, incorrect data types for sex/birthdate (validity)
- A misspelled patient name, duplicate patient records, and physically implausible height/weight outliers (accuracy)
- Incorrectly calculated `hba1c_change` values, recalculated and verified against `hba1c_start`/`hba1c_end`
- BMI values cross-checked against a recalculated BMI using the standard formula
- Messy combined phone/email `contact` field parsed into separate columns using regex

## Exploratory Data Analysis

The EDA notebook examines the cleaned data through:
- Univariate analysis (distribution, skew, outliers) for each numeric variable
- Bivariate analysis comparing Auralin vs. Novodra across HbA1c change, dosage, and adverse reactions
- Correlation analysis between start/end measurements and dosage variables

### Key Findings

1. Adverse reactions were more frequent among Novodra patients (20) than Auralin patients (14).
2. HbA1c change varies more for Novodra patients, suggesting more variable treatment outcomes.
3. Starting and ending HbA1c levels are strongly positively correlated, as are starting and ending dosage levels.
4. Novodra patients tend to have slightly higher starting dosages than Auralin patients.
5. No meaningful relationship was found between starting dosage (or dosage change) and HbA1c improvement — dosage alone doesn't explain treatment effectiveness.
6. Both groups show potential outliers in HbA1c change worth further investigation at the patient level.

**Overall:** both treatments show broadly similar patterns, with Novodra associated with more frequent adverse reactions and more variable outcomes. Dosage-related variables don't appear to directly drive HbA1c improvement.

## Tools Used

- Python, pandas, numpy
- matplotlib, seaborn
- Jupyter Notebook

## Limitations & Next Steps

- No formal statistical testing (e.g. t-test / Mann-Whitney U) was performed to confirm whether the difference in HbA1c change between groups is statistically significant — a natural next step given the trial's noninferiority framing.
- Duplicate patient matching relied on name fields; cross-checked against other identifying fields, but a unique patient ID would be more robust in a production setting.
- Univariate statistics were computed on the pooled sample before being split by treatment group in the bivariate section; future iterations would group by treatment from the start.
## Author

Anas Siddiqui

This project represents my first end-to-end data analytics workflow, covering data assessment, cleaning, transformation, exploratory analysis, and insight generation using Python and Pandas.

## Skills Demonstrated

- Data Cleaning
- Data Wrangling
- Exploratory Data Analysis (EDA)
- Data Validation
- Data Transformation
- Feature Engineering
- Dataset Integration
- Data Visualization
- Insight Generation