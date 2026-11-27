# CASE 001: Transaction Pattern Investigation

**Investigative Analytics | SQL | SQLite | Pattern Recognition**

## Project Overview

Can a small set of transaction records reveal unusual customer activity?

For my first investigative analytics project, I created a fictional transaction dataset and used SQL to examine customer behaviour, transaction amounts, locations, and timestamps.

The objective was to identify unusual patterns that could warrant further investigation.

This project was inspired by my interest in investigative analytics and how data can help analysts identify patterns and ask better questions.

## Project Objectives

The investigation focused on the following questions:

1. Which customers made the highest-value transactions?
2. Were there customers with repeated high-value transactions?
3. Did any customers show unusual transaction patterns?
4. Were transactions concentrated around particular locations or times?
5. Could SQL queries help identify records requiring further review?

## Dataset Description

The dataset contained 20 fictional transaction records.

It included the following fields:

| Column | Description |
|---|---|
| Transaction_ID | Unique transaction reference |
| Customer_ID | Customer identifier |
| Date | Transaction date |
| Time | Transaction time |
| Location | Transaction location |
| Amount | Transaction value |
| Transaction_Type | Type of transaction |

**Note:** This is a fictional learning dataset. It does not contain real customer information or represent actual financial activity.

## Tools Used

| Tool | Purpose |
|---|---|
| SQLite | Database management and SQL investigation |
| SQL | Querying, filtering, grouping and aggregation |
| Visual Studio Code | Writing and executing SQL queries |
| CSV | Initial dataset format |

## Investigation Process

### 1. Data Preparation

The transaction dataset was imported into SQLite.

The database was inspected to understand its structure and verify the available records.

### 2. SQL Investigation

I used SQL to practise and apply:

- SELECT statements
- WHERE conditions
- ORDER BY
- LIMIT
- COUNT and COUNT DISTINCT
- SUM and AVG
- GROUP BY
- HAVING
- CASE statements
- Subqueries
- Common Table Expressions (CTEs)

These techniques helped me examine transaction values, customer activity, locations, and transaction timing.

## Key Findings

### 1. Unusual Activity Associated With Customer C107

Customer C107 recorded three notably high-value transactions:

| Amount | Location | Time |
|---:|---|---|
| 5,000 | Madrid | Evening |
| 4,800 | Madrid | Evening |
| 5,100 | Madrid | Evening |

The repeated high-value transactions in the same location and general time period made C107 an interesting subject for further examination.

### 2. Transaction Timing

The investigation also examined transaction timestamps to identify activity occurring at unusual hours.

This helped demonstrate how time-based filtering can support transaction pattern analysis.

### 3. Customer Activity

SQL queries were used to compare customer transaction activity and identify records that stood out within the small dataset.

The results highlighted the value of grouping and aggregating transactions by customer.

## Investigative Interpretation

Customer C107 displayed repeated high-value transactions in Madrid during the evening.

This pattern is unusual within the context of the fictional dataset and could justify additional questions, such as:

- Is this transaction behaviour consistent with the customer's previous activity?
- Are there other transactions associated with the same customer?
- Is there a legitimate explanation for the transaction amounts and timing?

The available dataset does not establish fraud or criminal activity.

An unusual pattern is an investigative lead, not proof of wrongdoing.

## Limitations

- The dataset contains only 20 fictional records.
- The analysis cannot establish real-world financial risk.
- No external customer or merchant information was available.
- The dataset does not provide enough context to determine the reason behind unusual transactions.
- Findings are limited to the records supplied for this exercise.

## Key Learning Outcomes

Through this project, I developed practical experience in:

- Creating and querying a SQLite database.
- Writing SQL queries to investigate records.
- Aggregating transaction data.
- Identifying unusual transaction patterns.
- Using subqueries and CTEs.
- Distinguishing an unusual pattern from confirmed wrongdoing.
- Communicating findings responsibly.

## Conclusion

CASE_001 introduced me to investigative analytics through transaction pattern analysis.

Using SQL and SQLite, I examined fictional transaction records and identified repeated high-value activity associated with customer C107.

The project reinforced an important analytical principle:

**Finding an unusual pattern is the beginning of an investigation, not the conclusion.**

---

**Project:** CASE_001 — Transaction Pattern Investigation  
**Dataset:** Fictional transaction records  
**Tools:** SQL | SQLite | Visual Studio Code  
**Focus:** Investigative Analytics  
**Status:** Completed
