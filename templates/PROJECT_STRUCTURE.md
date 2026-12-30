# Data Analytics Project – Standard Folder Structure

## 1. Purpose

This document defines a standardized folder structure and naming convention for organizing Data Analytics projects on GitHub.

The structure is designed to support consistency, readability, scalability, and easy project navigation across different business domains.

---

## 2. Recommended Project Structure

```text
project_name/
│
├── README.md
│
├── 01_data/
│   ├── raw/
│   ├── cleaned/
│   └── transformed/
│
├── 02_python/
│   ├── scripts/
│   ├── notebooks/
│   └── requirements.txt
│
├── 03_sql/
│   ├── 01_schema/
│   ├── 02_data_loading/
│   ├── 03_validation/
│   └── 04_business_queries/
│
├── 04_power_bi/
│   ├── data_model/
│   ├── dax_measures/
│   ├── dashboard_design/
│   ├── dashboard.pbix
│   └── dashboard.pdf
│
├── 05_excel/
│   ├── reports/
│   ├── charts/
│   └── logs/
│
├── 06_presentation/
│   └── business_presentation.pptx
│
└── 07_documentation/
    ├── project_report.pdf
    ├── methodology.md
    └── references.md
```

**Important:** This is a recommended structure, not a mandatory structure. Include only folders and files relevant to the actual project.

---

## 3. Folder Description

| Folder | Purpose |
|---|---|
| `01_data` | Dataset storage and data preparation |
| `02_python` | Python scripts and notebooks |
| `03_sql` | Database schema, loading and SQL analysis |
| `04_power_bi` | Semantic model, DAX and dashboards |
| `05_excel` | Excel-based analysis and reporting |
| `06_presentation` | Business presentations |
| `07_documentation` | Supporting reports and methodology |

### 3.1 Data Folder

| Subfolder | Purpose |
|---|---|
| `raw` | Original source data |
| `cleaned` | Cleaned datasets |
| `transformed` | Processed and analysis-ready datasets |

### 3.2 Python Folder

| Subfolder | Purpose |
|---|---|
| `scripts` | Reusable Python scripts |
| `notebooks` | Jupyter notebooks |
| `requirements.txt` | Python dependencies |

### 3.3 SQL Folder

| Subfolder | Purpose |
|---|---|
| `01_schema` | Database and table definitions |
| `02_data_loading` | Initial and incremental loading |
| `03_validation` | Data quality and validation queries |
| `04_business_queries` | Business analysis queries |

### 3.4 Power BI Folder

| Subfolder | Purpose |
|---|---|
| `data_model` | Relationships and model documentation |
| `dax_measures` | DAX measures and supporting files |
| `dashboard_design` | Dashboard layouts, themes and design specifications |

---

## 4. File Naming Convention

Follow these naming rules across all projects:

1. Use lowercase letters.
2. Use snake_case for filenames.
3. Avoid spaces and special characters.
4. Use meaningful and descriptive names.
5. Use sequential numbering where workflow order matters.
6. Use appropriate file extensions.

### Examples

| Incorrect | Recommended |
|---|---|
| Final Report.xlsx | `final_report.xlsx` |
| SQL Queries.sql | `business_queries.sql` |
| Dashboard Final.pbix | `sales_dashboard.pbix` |
| Data Cleaning.py | `data_cleaning.py` |
| EDA Report.pdf | `eda_report.pdf` |

---

## 5. Numbering Convention

Use numbering for main folders and sequential workflow files where appropriate.

Example:

```text
03_sql/
├── 01_schema/
├── 02_data_loading/
├── 03_validation/
└── 04_business_queries/
```

Do not use numbering unnecessarily for every file or nested folder.

---

## 6. GitHub Publishing Rules

Before uploading project files:

- Remove temporary and unnecessary files.
- Do not upload passwords, API keys or credentials.
- Do not publish confidential or restricted datasets.
- Check dataset licensing and publication permissions.
- Avoid uploading duplicate files.
- Include README documentation.
- Verify folder and file links.
- Keep large datasets in appropriate external storage when necessary.

### Large File Guidelines

GitHub has a 100 MB per-file limit for regular Git repository uploads.

For large datasets, consider:

- Git Large File Storage (Git LFS)
- Google Drive
- Kaggle Datasets
- Other appropriate data hosting platforms

Always provide the corresponding dataset access link in the README when permitted.

---

## 7. Optional Components

Not every project requires every tool or folder.

| Component | Include When |
|---|---|
| Python | Python analysis or automation is performed |
| SQL | Database operations or SQL analysis is performed |
| Power BI | Power BI dashboards are developed |
| Excel | Excel analysis or reporting is performed |
| Presentation | A business presentation is created |
| Documentation | Supporting reports or technical documentation are available |

Remove unused folders rather than keeping empty directories.

---

## 8. Repository Organization Principles

- Every project should have its own GitHub repository.
- Every project should have a root-level README.md.
- Keep project documentation organized.
- Use consistent naming conventions.
- Link important files and folders from the README.
- Separate reusable templates from project-specific deliverables.
- Clearly identify unavailable, incomplete or restricted components.

---

## 9. Standardization Policy

This structure serves as the default organizational standard for all Data Analytics projects in the portfolio.

Project-specific modifications are allowed when required by the dataset, business domain, tools, or analytical workflow.

**Standardization should improve organization, not force unnecessary folders or tools into a project.**

---

**Document:** Project Structure Standard  
**Version:** 1.0  
**Purpose:** GitHub Data Analytics Portfolio Standardization
