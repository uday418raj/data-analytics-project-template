# Data Analytics Project – Documentation & Publishing Checklist

## 1. Purpose

This checklist provides a standardized process for reviewing, documenting, validating, and publishing Data Analytics projects on GitHub.

It ensures that reusable automation tools and project-specific analytical deliverables are properly organized, documented, and published separately.

---

## 2. Project Information

| Attribute | Details |
|---|---|
| Project Name | [Project Name] |
| Business Domain | [Domain] |
| Project Type | [Sample / Course / Real] |
| Project Status | [Completed / In Progress] |
| Repository URL | [GitHub URL] |
| Review Date | [Date] |
| Publication Permission | [Yes / No / Restricted] |

---

## 3. Repository Architecture Audit

### Reusable Automation Framework

- [ ] Reusable Python scripts are maintained in the appropriate repository.
- [ ] Reusable AI prompts are organized.
- [ ] Automation workflows are documented.
- [ ] Framework README is available.
- [ ] Script dependencies are documented where applicable.
- [ ] Framework repository link is available in relevant project READMEs.

### Individual Project Repository

- [ ] Root README.md is available.
- [ ] Project-specific outputs are organized.
- [ ] External automation framework is referenced where used.
- [ ] Reusable scripts are not unnecessarily duplicated.
- [ ] Project-specific modifications are documented.

---

## 4. Project Structure Audit

| Component | Present | Missing | Not Applicable |
|---|---|---|---|
| Root README.md | ☐ | ☐ | ☐ |
| Data Information | ☐ | ☐ | ☐ |
| Python Scripts | ☐ | ☐ | ☐ |
| Python Notebooks | ☐ | ☐ | ☐ |
| SQL Files | ☐ | ☐ | ☐ |
| Power BI Files | ☐ | ☐ | ☐ |
| Excel Reports | ☐ | ☐ | ☐ |
| Presentation | ☐ | ☐ | ☐ |
| Documentation | ☐ | ☐ | ☐ |
| External Framework Link | ☐ | ☐ | ☐ |

**Rule:** Mark components as Not Applicable when they are not part of the project. External framework links are required only when an external framework is actually used.

---

## 5. Data Quality & Preparation Audit

- [ ] Original data source is documented.
- [ ] Dataset format is identified.
- [ ] Row and column counts are documented where available.
- [ ] Data cleaning steps are explained.
- [ ] Duplicate handling is documented.
- [ ] Missing-value handling is documented.
- [ ] Data type transformations are documented.
- [ ] Data quality reports are available where applicable.
- [ ] Dataset limitations are identified.
- [ ] Data publication permissions are verified.

---

## 6. Python & Automation Audit

### Reusable Automation Framework

- [ ] Reusable Python scripts are organized.
- [ ] AI prompts are documented.
- [ ] Script purpose and inputs are explained.
- [ ] Dependencies are documented.
- [ ] Execution instructions are provided.
- [ ] Scripts have been tested.
- [ ] Outputs are generated as expected.

### Project-Specific Python

- [ ] Project-specific scripts are included where applicable.
- [ ] Project-specific notebooks are included where applicable.
- [ ] Project-specific modifications are documented.
- [ ] Outputs are stored in the relevant project folders.

**Note:** A project does not require a Python folder when Python scripts are maintained externally and no project-specific Python code is included.

---

## 7. SQL Audit

- [ ] Database schema is documented.
- [ ] Table structures are available.
- [ ] Primary and foreign keys are documented where applicable.
- [ ] Data loading queries are available.
- [ ] Incremental loading logic is documented where applicable.
- [ ] Validation queries are available.
- [ ] Business analysis queries are available.
- [ ] SQL scripts have been tested.
- [ ] Database credentials are not exposed.

---

## 8. Power BI & Excel Audit

### Power BI

- [ ] Data model is documented.
- [ ] Table relationships are reviewed.
- [ ] DAX measures are documented.
- [ ] Dashboard design is available where applicable.
- [ ] Dashboard file is available where permitted.
- [ ] Dashboard visuals are readable.
- [ ] Filters and interactions are tested.

### Excel

- [ ] Excel workbooks are organized.
- [ ] EDA reports are available where applicable.
- [ ] Charts and dashboards are documented.
- [ ] Formulas and calculations are validated.
- [ ] Workbook outputs are checked.

---

## 9. Documentation Audit

- [ ] Project overview is documented.
- [ ] Business problem is explained.
- [ ] Project objectives are listed.
- [ ] Dataset information is documented.
- [ ] Tools and technologies are listed accurately.
- [ ] Actual folder structure is represented.
- [ ] Analysis workflow is documented.
- [ ] External automation framework is referenced where used.
- [ ] Key deliverables are listed.
- [ ] Business insights are supported by actual results.
- [ ] Limitations and assumptions are documented.
- [ ] Author information is included.

---

## 10. GitHub Links Validation

- [ ] All folder links point to the correct folders.
- [ ] Important file links open the correct files.
- [ ] Dashboard links are functional.
- [ ] Documentation links are functional.
- [ ] External framework links are functional.
- [ ] Dataset links are accessible where permitted.
- [ ] No placeholder links remain.
- [ ] Repository links are correct.

---

## 11. Security & Publication Audit

- [ ] Publication permission is verified.
- [ ] No passwords or API keys are included.
- [ ] No confidential information is exposed.
- [ ] No restricted personal information is published.
- [ ] Dataset licensing is checked.
- [ ] Large files are reviewed.
- [ ] Temporary and unnecessary files are removed.
- [ ] `.gitignore` is configured appropriately.
- [ ] External dataset hosting is documented where required.
- [ ] Sensitive SQL outputs and database exports are reviewed.

---

## 12. Accuracy & Completeness Review

- [ ] README claims match actual project files.
- [ ] Missing components are clearly identified.
- [ ] Not Applicable components are not falsely presented as completed.
- [ ] No unperformed analysis is claimed.
- [ ] Business insights are evidence-based.
- [ ] Screenshots represent actual dashboard outputs.
- [ ] File names follow the naming convention.
- [ ] Folder structure reflects actual deliverables.
- [ ] Reusable tools and project outputs are correctly distinguished.

---

## 13. Final Publishing Decision

| Review Status | Meaning |
|---|---|
| Ready to Publish | All critical checks passed |
| Needs Revision | Documentation or project issues remain |
| Restricted | Publication permission is unavailable |
| Not Ready | Critical files, validations or security checks are incomplete |

**Final Status:** [Ready to Publish / Needs Revision / Restricted / Not Ready]

**Reviewed By:** [Name]

**Review Date:** [Date]

**Remarks:**

[Document remaining issues and required improvements.]

---

## 14. Final Publishing Checklist

- [ ] Final project structure verified.
- [ ] README reviewed.
- [ ] All important links tested.
- [ ] Sensitive information removed.
- [ ] Publication permission confirmed.
- [ ] External framework references verified.
- [ ] GitHub repository updated.
- [ ] Final repository checked in public view.

---

**Document:** Project Documentation & Publishing Checklist

**Version:** 2.0

**Purpose:** Standardized Data Analytics Project Review and GitHub Publishing
