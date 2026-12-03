# LSABD Group Project

**Dataset 2: RNA-seq data from post-mortem brain tissue in psychiatric
disorders**

This repository contains the complete four-part group project for the
course **Large Scale Analysis of Biomedical Data (LSABD), Ghent
University, 2026--2027**. The analysis uses the supplied GSE80655
gene-count matrix and sample metadata to explore and preprocess the
RNA-seq data, investigate EGR1 expression, perform a genome-wide
multiple-testing analysis, and evaluate four-class diagnostic
classification models.

The notebook is designed to be run from beginning to end in one Python
3.11 environment. It creates the required output directories and saves
figures, tables and reusable processed data automatically.

------------------------------------------------------------------------

## 1. Project layout

``` text
LSABD_dataset2_project/
├── data/
│   ├── GSE80655_counts.csv
│   ├── GSE80655_metadata.csv
│   └── annotation/
│       └── Homo_sapiens.GRCh37.75.gtf.gz
├── results/
│   ├── figures/
│   ├── processed/
│   └── tables/
├── RNAseq_group_project_revised_EGR1_final.ipynb
├── requirements.txt
└── README.md
```

**Required input files**

-   `data/GSE80655_counts.csv` --- supplied raw gene-count matrix.
-   `data/GSE80655_metadata.csv` --- supplied sample/library metadata.
-   `data/annotation/Homo_sapiens.GRCh37.75.gtf.gz` --- Ensembl GRCh37
    release 75 gene annotation used to match Ensembl gene IDs to gene
    symbols and chromosomes.

The notebook checks that these files exist. The GTF file is required: it
is not downloaded automatically by the notebook. If it is supplied in
the project archive's top-level folder, move it into `data/annotation/`
before running the notebook.

The project PDFs (the assignment introduction, assessment rubric and
original research paper) are useful references but are **not required to
execute the code**. They can be kept in a separate documentation folder
or alongside the README.

The `results/` subfolders are created automatically if they do not
already exist. They do not need to contain files before the first run.

------------------------------------------------------------------------

## 2. Create a Python 3.11 environment

The notebook is designed for **Python 3.11**. PyDESeq2 is pinned to
version **0.5.4** because its version-dependent normalization/VST
implementation is used in Part 1.

Use a project-specific virtual environment. Do not install the project
packages into the operating system's Python environment.

### Fedora Linux / other Linux distributions

On Fedora, install Python 3.11 without replacing the system `python3`:

``` bash
sudo dnf install python3.11
python3.11 --version
```

From the project directory, create and activate the environment:

``` bash
python3.11 -m venv .venv
source .venv/bin/activate
python --version
python -m pip install --upgrade pip wheel
python -m pip install -r requirements.txt
python -m pip install "statsmodels>=0.14,<1.0"
python -m ipykernel install --user --name lsabd_dataset2 --display-name "Python 3.11 (LSABD Dataset 2)"
```

**Important dependency note:** the notebook imports `statsmodels` for
the mixed-effects analysis in Part 2 and for the independent
verification of the Part 3 calculations. The current `requirements.txt`
does not list `statsmodels`, so the additional installation command
above is necessary. Do not skip it.

Start JupyterLab from the activated environment:

``` bash
python -m jupyter lab
```

In JupyterLab or VSCodium, open
`RNAseq_group_project_revised_EGR1_final.ipynb` and select the kernel
named **Python 3.11 (LSABD Dataset 2)**. Run the first code cell to
verify the interpreter and package versions.

### Windows 11 / Windows 10

Install Python 3.11 first. Open PowerShell in the project directory and
run:

``` powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python --version
python -m pip install --upgrade pip wheel
python -m pip install -r requirements.txt
python -m pip install "statsmodels>=0.14,<1.0"
python -m ipykernel install --user --name lsabd_dataset2 --display-name "Python 3.11 (LSABD Dataset 2)"
python -m jupyter lab
```

If PowerShell prevents environment activation because of the execution
policy, use the following command in the current PowerShell session,
then activate the environment again:

``` powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

In JupyterLab or VSCodium, open
`RNAseq_group_project_revised_EGR1_final.ipynb` and select **Python 3.11
(LSABD Dataset 2)** as the kernel.

### macOS

The same virtual-environment approach can be used if Python 3.11 is
installed:

``` bash
python3.11 -m venv .venv
source .venv/bin/activate
python --version
python -m pip install --upgrade pip wheel
python -m pip install -r requirements.txt
python -m pip install "statsmodels>=0.14,<1.0"
python -m ipykernel install --user --name lsabd_dataset2 --display-name "Python 3.11 (LSABD Dataset 2)"
python -m jupyter lab
```

------------------------------------------------------------------------

## 3. How to run the notebook

1.  Make sure the three required input files are in the locations
    described in **Project layout**.
2.  Open a terminal in the project root directory (the directory
    containing the notebook and `data/` folder).
3.  Activate the project's virtual environment:
    -   Linux/macOS: `source .venv/bin/activate`
    -   Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
4.  Start JupyterLab with `python -m jupyter lab`, or open the notebook
    directly in VSCodium.
5.  Select the kernel **Python 3.11 (LSABD Dataset 2)**.
6.  Run the notebook **from the first cell to the last cell, in order**.

Do not skip the data-loading, validation, preprocessing or intermediate
analysis cells. Later parts reuse objects and processed data created
earlier in the same notebook kernel. In particular:

-   Part 2 uses the cleaned metadata and VST expression matrix created
    in Part 1.
-   Part 3 reuses the Part 2 complete-case analysis sample and its
    covariate preparation.
-   Part 4 uses the prepared expression and metadata feature sets from
    the preceding sections.

**Do not run Part 3 or Part 4 in a fresh kernel without first running
the preceding sections.** If the kernel is restarted, run the notebook
again from the beginning. The notebook includes validation checks that
stop execution when required inputs, objects or conditions are missing.

Run the notebook with the project root as the working directory. The
notebook uses paths relative to the current working directory; starting
JupyterLab from another directory may cause input-file or output-path
errors.

The normalization/VST and genome-wide analysis steps can take longer
than the descriptive sections. Runtime depends on the computer and
available memory.

------------------------------------------------------------------------

## 4. What the four parts do

### Part 1 --- Data exploration, RNA-seq quality control and preprocessing

-   Loads and validates the count matrix and metadata, including the
    sample-to-library matching.
-   Describes the study design, diagnostic groups, brain regions, donors
    and missing values.
-   Adds the Ensembl GRCh37 release 75 gene annotation.
-   Performs library-level quality-control and low-expression filtering.
-   Normalizes the raw counts using PyDESeq2 and calculates
    variance-stabilized expression values.
-   Explores the data using mean--variance plots, PCA and donor-level
    covariate summaries.
-   Saves cleaned metadata, filtered counts, VST expression and
    annotation for reuse in later parts.

The notebook distinguishes between the supplied count data and
quality-control measurements that are not available in the supplied
files. In particular, its mitochondrial gene-count fraction is an
exploratory count-matrix proxy; it is not an alignment-level
mitochondrial-read percentage or a substitute for the percentage of
reads uniquely aligned (PRUA).

### Part 2 --- Formulating and testing the EGR1 research question

-   Investigates whether normalized EGR1 expression differs between
    Control, Schizophrenia, Bipolar Disorder and Major Depression.
-   Adjusts for brain region, brain pH, age, sex and post-mortem
    interval (PMI).
-   Uses a donor random intercept in a linear mixed-effects model to
    account for repeated brain-region libraries from the same donor.
-   Tests the overall diagnosis effect using a likelihood-ratio test.
-   Performs the six pairwise diagnostic-group comparisons with Holm
    correction.
-   Visualizes observed and adjusted estimates and checks model
    diagnostics.
-   Includes a sensitivity analysis using the original paper's narrower
    adjustment set.

Three libraries from the donor with missing brain pH are excluded from
this complete-case analysis. The resulting analysis sample contains 278
libraries from 95 donors.

### Part 3 --- Multiple-testing study

-   Extends the adjusted diagnostic-group expression question from EGR1
    to all genes passing the expression filters.
-   Applies diagnosis-independent filtering before testing.
-   Fits gene-wise OLS models with the same fixed-effect adjustment set
    as Part 2.
-   Uses donor-clustered standard errors to account for repeated
    libraries from the same donor.
-   Performs a joint three-degree-of-freedom diagnosis test for each
    gene.
-   Applies Benjamini--Hochberg false-discovery-rate (FDR) correction.
-   Checks the vectorized calculation against an independent
    `statsmodels` fit and produces diagnostic plots and a top-gene
    heatmap.

A significant gene-level omnibus test indicates evidence that at least
one diagnostic-group mean differs after adjustment; it does not mean
that every pair of diagnostic groups differs.

### Part 4 --- Machine-learning application

-   Builds a four-class classification task for Control, Schizophrenia,
    Bipolar Disorder and Major Depression.
-   Compares a dummy classifier, a metadata-only baseline and
    expression-based classifiers.
-   Evaluates logistic regression, random forest and histogram gradient
    boosting.
-   Uses nested, donor-grouped cross-validation so that libraries from
    the same donor are not split between training and test sets.
-   Performs supervised feature selection within the model pipelines to
    prevent test-set label leakage.
-   Reports AUROC, balanced accuracy, macro F1, log loss and
    class-specific metrics.
-   Inspects selected hyperparameters, logistic-regression coefficients
    and feature-selection stability.
-   Estimates uncertainty in the primary mean outer-fold AUROC using
    donor-level bootstrap resampling.

The machine-learning results are internal cross-validation estimates
from one cohort. They do not constitute external validation or
demonstrate clinical diagnostic utility.

------------------------------------------------------------------------

## 5. Main outputs

The notebook saves its outputs under `results/`. Figures are saved as
both PNG and PDF files. Tables are saved as CSV files, and reusable
intermediate data are saved as pickle files.

### Part 1

**Figures (`results/figures/`)** - `01_sample_qc.png` / `.pdf` -
`02_normalization_mean_variance.png` / `.pdf` - `03_pca_exploration.png`
/ `.pdf` - `04_donor_level_covariates.png` / `.pdf`

**Tables (`results/tables/`)** - `01_metadata_variable_summary.csv` -
`01_missingness.csv` - `01_sample_qc_metrics.csv` -
`01_gene_filter_sensitivity.csv` - `01_size_factors.csv` -
`01_pca_scores.csv` - `01_donor_level_summary.csv` -
`01_part1_summary.csv`

**Reusable data (`results/processed/`)** - `01_metadata_clean.pkl` -
`01_filtered_raw_counts.pkl` - `01_vst_expression.pkl` -
`01_filtered_raw_counts_no_sex_chr.pkl` -
`01_vst_expression_no_sex_chr.pkl` -
`01_excluded_sex_chromosome_annotation.csv` -
`01_gene_annotation_matched.csv` -
`01_mitochondrial_gene_count_fraction.csv`

### Part 2

**Figures (`results/figures/`)** - `05_EGR1_observed_by_diagnosis.png` /
`.pdf` - `06_EGR1_adjusted_estimates.png` / `.pdf` -
`07_EGR1_model_diagnostics.png` / `.pdf`

**Tables (`results/tables/`)** - `02_analysis_missingness.csv` -
`02_covariate_scaling.csv` - `02_design_by_diagnosis.csv` -
`02_analysis_dataset.csv` - `02_fit_log.csv` -
`02_model_coefficients.csv` - `02_omnibus_lrt.csv` -
`02_variance_components.csv` - `02_pairwise_contrasts.csv` -
`02_adjusted_means.csv` - `02_model_diagnostics.csv` -
`02_sensitivity_cluster_robust.csv` - `02_part2_summary.csv`

### Part 3

**Figures (`results/figures/`)** - `08_part3_pvalue_diagnostics.png` /
`.pdf` - `09_part3_top_gene_heatmap.png` / `.pdf`

**Tables (`results/tables/`)** - `03_feature_filter_summary.csv` -
`03_feature_filter_sensitivity.csv` - `03_model_scan_results.csv` -
`03_scan_settings.csv` - `03_part3_summary.csv`

### Part 4

**Figures (`results/figures/`)** - `10_part4_feature_distributions.png`
/ `.pdf` - `11_part4_model_comparison.png` / `.pdf` -
`12_part4_best_model_evaluation.png` / `.pdf` -
`13_part4_logistic_coefficients.png` / `.pdf`

**Tables (`results/tables/`)** - `04_dataset_overview.csv` -
`04_cv_fold_metrics.csv` - `04_model_comparison.csv` -
`04_best_hyperparameters.csv` - `04_out_of_fold_predictions.csv` -
`04_confusion_matrix.csv` - `04_per_class_metrics.csv` -
`04_logistic_coefficients.csv` - `04_top_gene_coefficients.csv` -
`04_part4_summary.csv`

The exact output values are generated by running the notebook. The
summary CSV files contain the key numerical results for each part.

**Pickle-file note:** pickle files preserve pandas indexes and data
types, but should only be loaded from a trusted source. For
reproducibility, load them using a compatible Python/package
environment.

------------------------------------------------------------------------

## 6. Important interpretation notes and limitations

-   The dataset contains 96 donors and 281 RNA-seq libraries. Libraries
    from the same donor are repeated measurements, not independent
    individuals.
-   Three libraries from one donor have missing brain pH. They remain
    available for Part 1 preprocessing, but are excluded from analyses
    that require complete pH data. Parts 2--4 use the resulting
    complete-case sample of 278 libraries from 95 donors.
-   The supplied files do not include PRUA, alignment-level
    mitochondrial-read percentage or sequencing-batch information. The
    notebook therefore cannot reproduce every sequencing-quality
    correction described in the original publication.
-   The mitochondrial gene-count fraction is only an exploratory proxy
    calculated from the count matrix.
-   The VST expression matrix is used for exploratory analysis and the
    continuous-expression analyses in this project. It is not a
    replacement for raw integer counts in a negative-binomial RNA-seq
    model.
-   Part 2 uses a mixed-effects model with a donor random intercept.
    Part 3 uses OLS with donor-clustered standard errors as a
    computationally efficient genome-wide screening approach. These
    approaches account for donor dependence differently.
-   Part 3 uses Benjamini--Hochberg correction because thousands of
    genes are tested simultaneously. Interpret adjusted p-values as
    screening evidence, not proof of causality.
-   Part 4 keeps donors together during cross-validation, but its
    predictions and metrics are library-level. Donors contributing more
    libraries therefore contribute more prediction rows.
-   Part 4's feature selection is performed inside the cross-validation
    pipelines. The gene-expression filtering and VST transformation are
    unsupervised and are performed before cross-validation without using
    diagnosis labels.
-   All machine-learning estimates are internal to this cohort. There is
    no independent external validation cohort, prospective evaluation or
    evidence of clinical utility.
-   Predictive model coefficients and selected genes are not
    automatically statistically significant differential-expression
    findings, causal effects or validated biomarkers.

------------------------------------------------------------------------

## 7. Sources used

1.  **LSABD Group Project Introduction (2026--2027)** --- Dataset 2 and
    the four project-part requirements.
2.  **LSABD Group Project Assessment Rubric (2026--2027)** ---
    evaluation criteria for preprocessing, statistical analysis,
    multiple testing, machine learning and interpretation.
3.  Ramaker RC et al. (2017). *Post-mortem molecular profiling of three
    psychiatric disorders*. **Genome Medicine**, 9:72.
    https://doi.org/10.1186/s13073-017-0458-5
4.  **PyDESeq2 0.5.4 documentation** ---
    https://pydeseq2.readthedocs.io/en/v0.5.4/
5.  **Ensembl GRCh37 release 75** --- gene annotation used by the
    notebook: https://ftp.ensembl.org/pub/release-75/gtf/homo_sapiens/
6.  **NCBI Gene: EGR1**, Gene ID 1958; Ensembl gene ID ENSG00000120738
    --- https://www.ncbi.nlm.nih.gov/gene/1958/
7.  **Statsmodels documentation** --- https://www.statsmodels.org/
8.  **scikit-learn documentation** --- https://scikit-learn.org/stable/

------------------------------------------------------------------------

## 8. Reproducibility

-   Python 3.11 is used for the project environment.
-   PyDESeq2 is pinned to version 0.5.4.
-   The notebook uses a fixed random seed (`42`) for stochastic analysis
    steps where applicable.
-   The notebook records relevant software versions and checks the
    PyDESeq2 version before analysis.
-   All paths are relative to the project root, and all result folders
    are created automatically.

For a reproducible run, use the same input files, the Ensembl GRCh37
release 75 annotation, Python 3.11 and the dependencies described above.
Run the notebook from top to bottom using the project-specific kernel.
