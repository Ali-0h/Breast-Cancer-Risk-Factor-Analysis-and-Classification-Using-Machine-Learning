# Dataset Documentation
## Breast Cancer Risk Factor Analysis and Classification Using Machine Learning

### 1. Dataset identification

- **Dataset name:** Breast Cancer Surveillance Consortium (BCSC) Risk Factors Dataset
- **Selected file:** `BCSC_risk_factors_summarized_3_092020.csv`
- **Selected summarized records:** 509,410 (verify against the downloaded file)
- **Complete dataset:** 1,522,340 summarized records representing 6,788,436 mammograms across the three downloadable parts.
- **Dataset type:** Aggregated, structured tabular data in CSV format.
- **Observation period:** 2005–2017.
- **Data provider:** Breast Cancer Surveillance Consortium (BCSC).
- **Official dataset page:** https://www.bcsc-research.org/index.php/datasets/rf
- **Download page:** https://www.bcsc-research.org/index.php/datasets/rf/risk-factor-dataset-download
- **Official variable documentation:** https://www.bcsc-research.org/index.php/datasets/rf/documentation
- **Date retrieved:** [ENTER THE ACTUAL DATE YOU DOWNLOADED THE FILE]
- **License / usage terms:** The BCSC dataset pages provide access and citation/acknowledgment requirements but do not identify a standard open license in the documentation reviewed for this project. Confirm permission and educational-use conditions with BCSC and the course instructor. Do not label the data CC BY, MIT, or public domain unless an explicit license is provided.

### 2. Dataset description

The BCSC Risk Factors Dataset summarizes combinations of participant and mammography-related characteristics. The dataset includes age group, race/ethnicity, family history of breast cancer, age at menarche, age at first birth, breast density, hormone replacement therapy use, menopausal status, BMI group, previous breast biopsy, and history of breast cancer. A `count` variable indicates the frequency of observations represented by each combination of covariates.

The BCSC documentation states that one examination per woman per calendar year and year of age was selected, with screening mammograms preferentially selected when both screening and diagnostic examinations existed for a woman and year. The public data are aggregated rather than individual-level patient rows.

### 3. Data dictionary

| Variable | Description | Coding / interpretation |
|---|---|---|
| `year` | Calendar year of observation | Numerical, 2005–2017 |
| `age_group_5_years` | Age in five-year groups | 1=18–29; 2=30–34; 3=35–39; 4=40–44; 5=45–49; 6=50–54; 7=55–59; 8=60–64; 9=65–69; 10=70–74; 11=75–79; 12=80–84; 13=>85 |
| `race_eth` | Race/ethnicity | 1=Non-Hispanic white; 2=Non-Hispanic black; 3=Asian/Pacific Islander; 4=Native American; 5=Hispanic; 6=Other/mixed; 9=Unknown |
| `first_degree_hx` | History of breast cancer in a first-degree relative | 0=No; 1=Yes; 9=Unknown |
| `age_menarche` | Age at menarche | 0=>14; 1=12–13; 2=<12; 9=Unknown |
| `age_first_birth` | Age at first birth | 0=<20; 1=20–24; 2=25–29; 3=>30; 4=Nulliparous; 9=Unknown |
| `BIRADS_breast_density` | BI-RADS breast density | 1=Almost entirely fat; 2=Scattered fibroglandular densities; 3=Heterogeneously dense; 4=Extremely dense; 9=Unknown or different measurement system |
| `current_hrt` | Current hormone replacement therapy use | 0=No; 1=Yes; 9=Unknown |
| `menopaus` | Menopausal status | 1=Pre- or peri-menopausal; 2=Post-menopausal; 3=Surgical menopause; 9=Unknown |
| `bmi_group` | Body mass index group (kg/m²) | 1=10–24.99; 2=25–29.99; 3=30–34.99; 4=35 or more; 9=Unknown |
| `biophx` | Previous breast biopsy or aspiration | 0=No; 1=Yes; 9=Unknown |
| `breast_cancer_history` | Prior breast cancer diagnosis | 0=No; 1=Yes; 9=Unknown |
| `count` | Frequency count of the combination of covariates | Numerical frequency; use as a frequency/sample weight, not as a predictor |

**Important:** Verify that the selected CSV's column names and coding match this official dictionary before final submission. The notebook's model uses the nine proposed predictors. `count` is used as a frequency weight and is excluded from the predictor matrix. The target code `9` is excluded from binary classification because it represents unknown history. Predictor code `9` is treated as missing and imputed using training data only.

### 4. Project-specific variable selection

**Target variable:** `breast_cancer_history`

**Input features:**
- `age_group_5_years`
- `first_degree_hx`
- `BIRADS_breast_density`
- `biophx`
- `bmi_group`
- `menopaus`
- `age_menarche`
- `age_first_birth`
- `current_hrt`

**Excluded from predictors:**
- `count`: frequency weight, not a predictor.
- `breast_cancer_history`: target variable.
- `race_eth`: retained in the source dataset documentation but not included in the proposed predictor list.
- `year`: may be inspected descriptively; include as a predictor only if the final methodology explicitly justifies it.

### 5. Data preparation and quality-control record

Complete this section after running the notebook:

| Check | Result |
|---|---|
| Raw file name | BCSC_risk_factors_summarized_3_092020 |
| Raw number of rows | 509410 |
| Raw number of columns | 13 |
| Exact duplicate rows found | 0 |
| Exact duplicate rows removed | 0 |    
| Rows with missing/invalid frequency count removed | 0 |
| Rows with unknown/invalid target excluded | 124208 |
| Rows retained after cleaning | 385202 |
| Sum of `count` after cleaning | 1670171 |
| Predictor unknown codes converted to missing | Unknown target values were excluded, while code `9` was converted to missing only in predictors where it means unknown. Age-group code `9` was retained because it is valid. Missing predictor values are imputed inside the training pipeline to prevent data leakage. |
| Imputation method | Most-frequent imputation for categorical features, fitted on training data only |

Do not fill in these values until the notebook has been executed using th   e actual CSV.

### 6. Intended analytical use and limitations

The project is an educational classification and exploratory analysis. It classifies records by **recorded prior breast cancer history**. It does not predict future breast cancer incidence, recurrence, or an individual's medical outcome. Because the data are aggregated, a row represents a combination of covariates and a frequency count rather than one identifiable patient. Model results and evaluation must account for the frequency count, and the study must not claim individual-level clinical validity.

The data cover the BCSC population and observation period described by the provider. Results may not generalize to other populations, healthcare systems, or time periods. Associations in the dataset do not establish causation.

### 7. Required BCSC acknowledgment

Use the acknowledgment specified on the official BCSC Risk Factors Dataset page in the final paper:

“Data collection and sharing was supported by the National Cancer Institute (P01CA154292; U54CA163303), the Patient-Centered Outcomes Research Institute (PCS-1504-30370), and the Agency for Health Research and Quality (R01 HS018366-01A1). We thank the participating women, mammography facilities, and radiologists for the data they have provided for this study. You can learn more about the BCSC at: http://www.bcsc-research.org/.”

Also record the actual download date as requested by the BCSC.

### 8. References

[1] Breast Cancer Surveillance Consortium, “Risk Factors Dataset,” BCSC. [Online]. Available: https://www.bcsc-research.org/index.php/datasets/rf. [Accessed: ENTER ACTUAL ACCESS DATE].

[2] Breast Cancer Surveillance Consortium, “Risk Factors Dataset Documentation,” BCSC. [Online]. Available: https://www.bcsc-research.org/index.php/datasets/rf/documentation. [Accessed: ENTER ACTUAL ACCESS DATE].

[3] Breast Cancer Surveillance Consortium, “Risk Factor Dataset Download,” BCSC. [Online]. Available: https://www.bcsc-research.org/index.php/datasets/rf/risk-factor-dataset-download. [Accessed: ENTER ACTUAL DOWNLOAD DATE].
