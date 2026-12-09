# Customer Dataset Analysis

## Overview
This project explores a customer dataset to understand customer demographics, income levels, spending behavior, professional backgrounds, work experience, and household size.

## Dataset & Fields Analyzed
Key fields in the dataset include:
- **CustomerID:** Unique customer identifier
- **Gender:** Customer gender
- **Age:** Customer age
- **Annual Income ($):** Annual income in USD
- **Spending Score (1-100):** Customer spending score on a 1–100 scale
- **Profession:** Customer occupation (e.g., Healthcare, Engineer, Lawyer, Entertainment, Artist, Executive, Doctor, Homemaker)
- **Work Experience:** Years of work experience
- **Family Size:** Household/family size

## Data Preparation & Cleaning (Power Query)
- Checked data types and column quality (valid, error, and empty distributions).
- Handled missing/null values in the **Profession** column by replacing `null` values with `"Unspecified"` (`Table.ReplaceValue`).

## Key Questions / Analysis Areas
- How does **Spending Score (1–100)** vary across **Annual Income ($)**, **Age**, and **Gender**?
- Which **Professions** and **Work Experience** levels are associated with higher spending scores or income?
- How does **Family Size** relate to spending patterns and income?

## Tools Used
- Power BI / Power Query

## Project Files
- Power BI report file and dashboard visuals/notes (to be added as the report is finalized)
