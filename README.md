# etl-pandas-project
Mini ETL pipeline and analysis on Pakistan Jobs data using Pandas
# Pakistan Jobs ETL Project

Name: Awais Qurni

Mini ETL pipeline and analysis on Pakistan's Job Market dataset using Pandas.

## Dataset
- Name: Pakistan's Job Market (Dec 2019 - Mar 2021)
- Download link: https://www.kaggle.com/zusmani/pakistans-job-market
- Size: 6,680 rows and 9 columns

## What I cleaned and why
- Column names: made lowercase with underscores, so they are easy to type.
- Duplicates: removed 1,055 duplicate rows, then 226 more after fixing the text. Rows went from 6,680 to 5,399.
- Missing values: dropped label (about 80% missing). Filled missing company_name with "Unknown".
- Data types: converted date_posted to datetime, so I could get month and year.
- Text: used strip() and title() on city. Fixed "Job" and "Jobs" in job_type and department.
- Experience: extracted a number from text like "2 Years Job Exp.".
- New columns: post_month, post_year, experience_years and level (Fresher, Junior, Mid, Senior).

## Questions answered
1. Which city has the most jobs?
2. Which department has the most jobs?
3. Which companies post the most jobs?
4. Which month had the most jobs?
5. What percent of jobs are in each experience level?

## Top 3 findings
1. IT is the biggest department with 1,191 jobs, followed by Computer Software (719).
2. Junior (43.8%) and Fresher (33.4%) jobs make up about 77% of all postings.
3. Jobs are spread over many companies. The top 10 companies posted only about 5.7% of all jobs.

Other results: the busiest month was Feb 2021 (499 jobs). The top city is ___ with ___ jobs.

## How to run
1. pip install pandas numpy matplotlib
2. Put the raw CSV in the data/ folder
3. Open etl_analysis.ipynb and run all cells
