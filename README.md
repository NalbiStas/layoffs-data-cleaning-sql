**Layoffs Data Cleaning Project**

**Overview**

This project focuses on cleaning a layoffs dataset using SQL.

The goal was to prepare raw data for future analysis by removing duplicates, standardizing values, handling blank and null fields, and converting date values into the correct format.

**Tools Used**

• MySQL
• MySQL Workbench

**Dataset**

The dataset contains information about company layoffs, including:

• company
• location
• industry
• total_laid_off
• percentage_laid_off
• date
• stage
• country
• funds_raised_millions

**Project Steps**

**1. Created a staging table**

A staging table was created to keep the original raw data unchanged.

CREATE TABLE layoffs_staging
LIKE layoffs;

**2. Removed duplicate rows**

Duplicate rows were identified using ROW_NUMBER() together with PARTITION BY.

ROW_NUMBER() OVER (
    PARTITION BY company, location, industry, total_laid_off,
    percentage_laid_off, `date`, stage, country, funds_raised_millions
) AS row_num

Rows with row_num > 1 were treated as duplicates and removed.

**3. Standardized text values**

Several text fields were cleaned and standardized.

Examples:

• Trimmed extra spaces from company names
• Standardized crypto-related industries to Crypto
• Removed unnecessary punctuation from country names

**4. Converted date values**

The date column was converted from text format into a proper SQL date format.

STR_TO_DATE(`date`, '%m/%d/%Y')

**5. Handled blank and null values**

Blank values were converted into NULL.

Missing industry values were filled using other rows from the same company when possible.

**6. Removed unnecessary data**

Rows where both total_laid_off and percentage_laid_off were missing were removed.

The helper column row_num was dropped after duplicate handling was completed.

**Key SQL Concepts Used**

• CREATE TABLE
• INSERT INTO
• UPDATE
• DELETE
• ALTER TABLE
• CTE
• ROW_NUMBER()
• PARTITION BY
• JOIN
• STR_TO_DATE()
• TRIM()

**Final Result**

The final cleaned table is ready for exploratory data analysis.

This project demonstrates basic SQL data cleaning skills, including duplicate removal, data standardization, null handling, and date conversion.
