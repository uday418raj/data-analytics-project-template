# Data Analytics Project – Standard Folder Structure

## 1. Purpose

This document defines the standard folder structure, file organization, and naming conventions for Data Analytics projects published on GitHub.

The structure supports consistency, maintainability, scalability, and clear separation between reusable automation tools and project-specific deliverables.

---

## 2. Project Architecture

Data Analytics projects may use two separate repositories:

### A. Reusable Automation Framework

Contains common tools and resources used across multiple projects.

Examples:

- Reusable Python scripts
- AI prompts
- Data cleaning automation
- EDA automation
- SQL preparation automation
- Power BI automation
- Documentation generation

**Example Repository:**

[AI-Assisted Data Analytics Reporting Automation Framework](https://github.com/uday418raj/AI-Assisted-Data-Analytics-Reporting-Automation-Framework)

### B. Individual Project Repository

Contains project-specific outputs and deliverables.

Examples:

- Project-specific data quality reports
- SQL scripts and database files
- Excel analysis reports
- Power BI dashboards
- Business insights
- Executive presentations
- Project documentation

**Principle:** Reusable tools should be maintained separately, while project-specific results should be stored in the corresponding project repository.

---

## 3. Recommended Project Structure

```text
project_name/
│
├── README.md
│
├── 01_data/
│   └── README.md
│
├── 02_python/
│   ├── scripts/
│   └── notebooks/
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
│   └── dashboard_files/
│
├── 05_excel/
│   ├── reports/
│   ├── charts/
│   └── validation/
│
├── 06_presentation/
│
└── 07_documentation/
```

**Important:**

- Include only folders relevant to the project.
- `02_python` is optional when reusable scripts are maintained in a separate repository.
- If project-specific Python scripts or notebooks are developed, include them in `02_python`.
- Do not create empty folders just to follow this template.
- The actual folder names may be adjusted when required by the project.

---

## 4. Folder Description

| Folder | Purpose |
|---|---|
| `01_data` | Dataset information and permitted data resources |
| `02_python` | Project-specific Python scripts and notebooks |
| `03_sql` | SQL schema, loading, validation and business queries |
| `04_power_bi` | Data models, DAX and dashboards |
| `05_excel` | Excel reports, charts and validation |
| `06_presentation` | Business presentations |
| `07_documentation` | Supporting reports and technical documentation |

### 4.1 Data Folder

| Subfolder | Purpose |
|---|---|
| `raw` | Original source data, only when permitted |
| `cleaned` | Cleaned datasets, only when permitted |
| `transformed` | Processed datasets, only when permitted |

When datasets cannot be published, include a `README.md` documenting their source, access restrictions, format, and availability.

### 4.2 Python Folder

| Subfolder | Purpose |
|---|---|
| `scripts` | Project-specific Python scripts |
| `notebooks` | Project-specific Jupyter notebooks |

Reusable scripts and prompts can remain in a separate automation repository.

### 4.3 SQL Folder

| Subfolder | Purpose |
|---|---|
| `01_schema` | Database and table definitions |
| `02_data_loading` | Initial and incremental loading scripts |
| `03_validation` | Data quality and validation queries |
| `04_business_queries` | Business analysis queries |

### 4.4 Power BI Folder

| Subfolder | Purpose |
|---|---|
| `data_model` | Relationships and model documentation |
| `dax_measures` | DAX measures and supporting files |
| `dashboard_design` | Layouts, themes and design specifications |
| `dashboard_files` | PBIX, PDF and related dashboard deliverables |

### 4.5 Excel Folder

| Subfolder | Purpose |
|---|---|
| `reports` | EDA and business analysis reports |
| `charts` | Charts and visual analysis |
| `validation` | Data and SQL validation reports |

---

## 5. External Framework References

When an external automation framework is used:

- Link its GitHub repository from the project README.
- Mention which reusable tools or prompts were used.
- Keep generated outputs in the project repository.
- Avoid duplicating shared scripts.
- Document any project-specific modifications separately.

Example:

```markdown
## Automation Framework

This project uses reusable automation tools maintained separately.

[View Automation Framework](https://github.com/uday418raj/AI-Assisted-Data-Analytics-Reporting-Automation-Framework)
```

---

## 6. File Naming Convention

Follow these naming rules:

1. Use lowercase letters.
2. Use snake_case for filenames.
3. Avoid spaces and unnecessary special characters.
4. Use meaningful descriptive names.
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

## 7. Numbering Convention

Use numbering for main folders and workflow-specific subfolders.

Example:

```text
03_sql/
├── 01_schema/
├── 02_data_loading/
├── 03_validation/
└── 04_business_queries/
```

Do not add numbering unnecessarily to every nested folder or file.

---

## 8. GitHub Publishing Rules

Before publishing:

- Remove temporary and unnecessary files.
- Do not upload passwords, API keys or credentials.
- Do not publish confidential or restricted datasets.
- Check dataset licensing and publication permissions.
- Avoid duplicate files.
- Include a root-level README.
- Verify folder and file links.
- Document external dataset access where permitted.
- Use `.gitignore` appropriately.

### Large File Guidelines

GitHub's regular Git repository uploads have a 100 MB individual file limit.

For large datasets, consider:

- Git LFS
- Google Drive
- Kaggle Datasets
- Other appropriate data hosting platforms

---

## 9. Optional Components

| Component | Include When |
|---|---|
| Python | Project-specific Python scripts are included |
| SQL | Database operations or SQL analysis are performed |
| Power BI | Power BI dashboards are developed |
| Excel | Excel analysis or reporting is performed |
| Presentation | A business presentation is created |
| Documentation | Supporting documentation is available |
| Data | Data publication is permitted or metadata is documented |

---

## 10. Repository Organization Principles

1. Maintain separate repositories for individual projects.
2. Maintain reusable automation tools in a dedicated repository when appropriate.
3. Give every project a root-level README.
4. Keep project-specific deliverables in the relevant project repository.
5. Link external frameworks and resources.
6. Clearly identify unavailable or restricted components.
7. Avoid empty folders.
8. Follow consistent naming conventions.

---

## 11. Standardization Policy

This structure is the default organizational standard for the Data Analytics Portfolio.

Project-specific modifications are allowed depending on the business domain, tools, dataset, and analytical workflow.

**The goal is consistent organization, not forcing every project to contain every tool or folder.**

---

**Document:** Project Structure Standard  
**Version:** 2.0  
**Purpose:** Data Analytics Project Organization and GitHub Publishing
