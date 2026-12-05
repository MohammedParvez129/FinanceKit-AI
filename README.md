# FinanceKit AI+: A Stage-Wise Evaluated and Grounded Framework for Automated Bank-Statement Analysis and Personal Financial Intelligence

---

## 📌 1. Project Overview

**FinanceKit AI+** is an AI-driven personal financial management framework that transforms unstructured bank statement documents into structured financial information, meaningful spending insights, and verified financial reports.

Traditional bank statements provide transaction records but do not explain an individual's financial behaviour. Users often need to manually identify expenses, categorize transactions, monitor recurring payments, calculate monthly spending, and understand their financial position.

FinanceKit AI+ addresses these challenges through an automated, stage-wise processing pipeline that integrates document parsing, duplicate detection, machine learning-based transaction categorization, financial analytics, recurring payment detection, spending alerts, and grounded report generation.

The central idea behind this framework is that financial information must be accurate before it is explained by artificial intelligence.

Therefore, FinanceKit AI+ separates deterministic financial calculations from generative AI reporting. Financial indicators are computed from validated transaction records, while the generative model is intended only to convert these structured facts into understandable reports. A claim-level verification mechanism checks the generated statements before presenting them to users.

Unlike conventional personal finance applications, this research evaluates the individual processing stages and their impact on the reliability of the complete statement-to-report pipeline.

### Core Research Highlights

- Evaluated using **258,779 real, anonymized bank transactions from 880 customers**.
- Developed a layout-aware bank statement parser supporting three statement layouts.
- Introduced multiset-based duplicate detection to preserve legitimate repeated transactions.
- Proposed FinCat, a two-stage transaction categorization framework.
- Developed a gap-consistency recurring payment detector.
- Introduced claim-level verification for trustworthy financial reporting.
- Evaluated six research questions using customer-disjoint and temporal experimental protocols.

---

## 🎯 2. Research Objectives

The primary objective of FinanceKit AI+ is to develop and evaluate a reliable automated framework for personal financial management.

The specific objectives are:

1. **Automated Statement Processing:** Extract structured transaction records from different bank statement formats.

2. **Data Integrity:** Identify duplicate statement uploads without accidentally deleting legitimate transactions.

3. **Intelligent Categorization:** Automatically classify financial transactions into meaningful spending categories using machine learning.

4. **Financial Analysis:** Calculate income, expenditure, net financial position, and category-wise spending.

5. **Recurring Payment Identification:** Detect regular financial commitments despite variations in payment dates, descriptions, and amounts.

6. **Spending Awareness:** Identify unusual changes in spending patterns and provide budget-related notifications.

7. **Grounded Financial Reporting:** Generate understandable financial reports while verifying every important financial claim against computed indicators.

8. **Stage-Wise Evaluation:** Measure the reliability, performance, and limitations of every major component.

---

## ⚠️ 3. Problem Statement

Bank statements contain large volumes of financial transactions, but extracting useful financial knowledge from them is challenging.

Existing personal finance management systems face several limitations:

- Bank statement formats differ between financial institutions.
- Conventional extraction methods may fail when transaction descriptions span multiple lines or columns.
- Repeated statement uploads can increase financial totals incorrectly.
- Simple duplicate detection methods may remove genuine transactions.
- Merchant descriptions are often inconsistent, abbreviated, or truncated.
- Rule-based transaction categorization does not generalize effectively to unseen merchants.
- Recurring payments may have varying transaction dates and amounts.
- Monthly spending patterns are often too irregular for reliable anomaly detection.
- Large language models can generate incorrect financial figures or attribute spending to the wrong categories.

FinanceKit AI+ addresses these problems through a combination of layout-aware document processing, machine learning, multiset-based record matching, statistical analysis, and claim-level verification.

---

## 💡 4. Proposed Solution

FinanceKit AI+ introduces a modular statement-to-report framework.

The complete processing pipeline consists of five major stages:

| Stage | Function       | Description                                                              |
| ----- | -------------- | ------------------------------------------------------------------------ |
| P     | Parsing        | Converts bank statement documents into transaction records               |
| V     | Validation     | Validates transactions and removes duplicate records                     |
| C     | Categorization | Assigns financial categories using FinCat                                |
| A     | Analytics      | Calculates financial indicators, recurring payments, and spending alerts |
| G     | Generation     | Produces financial reports with claim-level verification                 |

The framework can be represented as:

```text
Bank Statement Document
          |
          v
   P - Parsing
          |
          v
 V - Validation and
  Duplicate Detection
          |
          v
 C - Categorization
          |
          v
    A - Analytics
          |
          v
 Structured Financial Facts
          |
          v
   G - Report Generation
          |
          v
 Claim-Level Verification
          |
          v
 Verified Financial Report
```

Each stage has explicitly defined inputs, outputs, and evaluation metrics. This modular design allows individual components to be tested independently while maintaining the integrity of the complete processing pipeline.

---

## 🏗️ 5. System Architecture

FinanceKit AI+ follows a modular web application architecture integrating frontend interfaces, authenticated backend services, Python-based analytics, database storage, and generative AI reporting.

### Architecture Components

**1. Frontend Layer**

The React-based frontend provides the user interface for:

- Bank statement uploads.
- Financial dashboards.
- Transaction history.
- Category-wise spending visualization.
- Budget management.
- Transaction review.
- Financial report presentation.

**2. Backend Layer**

The Node.js and Express backend provides authenticated REST APIs and coordinates the application's processing services.

Responsibilities include:

- User authentication.
- Request validation.
- Statement upload management.
- Communication with analytics services.
- Database operations.
- Financial report management.

**3. Analytics Layer**

Python-based processing services perform the computational tasks:

- Layout-aware PDF parsing.
- OCR-based document processing.
- Duplicate transaction detection.
- FinCat transaction categorization.
- Recurring payment detection.
- Spending anomaly analysis.
- Financial report verification.

**4. Database Layer**

MongoDB Atlas stores:

- User-specific transactions.
- Financial categories.
- Budgets.
- Recurring payment candidates.
- Cached financial reports.

Database queries are scoped to the authenticated user identified through JWT authentication.

**5. Generative AI Layer**

The Gemini-based reporting integration is designed to transform structured financial indicators into readable monthly reports.

The generative model is not intended to calculate financial totals independently. Its output must pass through the claim-level verification mechanism.

### System Architecture Diagram

```text
                   USER
                    |
                    v
             REACT FRONTEND
                    |
                    v
          NODE.JS / EXPRESS API
                    |
                    v
           JWT AUTHENTICATION
                    |
                    v
          PYTHON ANALYTICS SERVICES
                    |
       +------------+-------------+
       |            |             |
       v            v             v
    STATEMENT    DUPLICATE      FINCAT
     PARSING     DETECTION   CATEGORIZATION
       |            |             |
       +------------+-------------+
                    |
                    v
             FINANCIAL ANALYTICS
                    |
       +------------+-------------+
       |            |             |
       v            v             v
    RECURRING     SPENDING       BUDGET
    DETECTION      ALERTS       ANALYSIS
       |            |             |
       +------------+-------------+
                    |
                    v
           STRUCTURED FACT SHEET
                    |
                    v
               GEMINI API
                    |
                    v
          CLAIM-LEVEL VERIFIER
                    |
                    v
           VERIFIED FINANCIAL
                  REPORT
                    |
                    v
              MONGODB ATLAS
```

---

## 🔬 6. Major Algorithmic Contributions

FinanceKit AI+ introduces four major algorithmic improvements over the earlier framework.

### 6.1 Layout-Aware Bank Statement Parsing

**Problem:**

Bank statements contain different date formats, transaction descriptions, debit and credit columns, sign conventions, and table structures.

A conventional table extraction method may work for ruled tables but fail on borderless or compact statement formats.

**Proposed Approach:**

The proposed parser reconstructs transaction lines using word bounding boxes and layout-independent rules.

Its processing includes:

1. Extract text and word positions from the PDF.
2. Identify header lines using transaction-related keywords.
3. Determine column positions using header coordinates.
4. Identify transaction rows using supported date formats.
5. Assign numerical values to the nearest column roles.
6. Reconstruct wrapped transaction descriptions.
7. Interpret debit, credit, and balance information.
8. Produce structured transaction records.

For scanned statements, an OCR processing path using Tesseract 5 is incorporated.

**Expected Output:**

```text
Date         Description        Amount
---------------------------------------
2026-01-05   Grocery Store       -850
2026-01-08   Salary Credit      45000
2026-01-12   Electricity Bill   -1200
```

*Illustrative transaction records.*

**Research Outcome:**

The proposed parser achieved 99.0–100.0% exact row recovery across three text-based statement layouts.

It outperformed both conventional table extraction and single-pattern regular expression approaches.

### 6.2 Multiset-Based Duplicate Detection

**Problem:**

A user may upload overlapping or previously uploaded bank statements.

A conventional duplicate detection rule may incorrectly identify two genuine purchases as duplicates when they share the same transaction date, description, and amount.

**Proposed Approach:**

FinanceKit AI+ combines statement fingerprinting with multiset-based transaction matching.

The normalized transaction key is:

```text
Transaction Key =
(Date, Rounded Amount, Normalized Description)
```

The normalization process:

- Converts descriptions to lowercase.
- Removes digits and punctuation.
- Retains the first 24 characters.
- Rounds transaction amounts to two decimal places.

The proposed method considers transaction multiplicity and previously covered date ranges.

**Processing Steps:**

1. Generate a fingerprint for the uploaded statement using SHA-256.
2. Check whether the statement has already been uploaded.
3. Identify the dates covered by previously stored statements.
4. Generate normalized transaction keys.
5. Compare transaction multiplicities between the stored history and new upload.
6. Reject only the excess occurrences already represented in previously covered dates.
7. Preserve legitimate repeated transactions.

**Research Outcome:**

- Duplicate detection precision: 100%.
- Duplicate detection recall: 98.3%.
- Legitimate transactions deleted: 0.

The conventional normalized-key method deleted 4,404 legitimate transactions in the experiment, whereas the proposed method preserved them.

### 6.3 FinCat – Two-Stage Transaction Categorization

**Problem:**

Transaction descriptions are short and frequently contain merchant names, location identifiers, reference numbers, and abbreviations.

Simple keyword-based categorization cannot effectively distinguish transactions belonging to different spending categories.

**Proposed Approach:**

FinCat is a two-stage categorization framework combining textual and numerical transaction information.

**Stage 1 – Text-Based Classification**

The first stage extracts transaction description features using:

- Word-level TF-IDF.
- Character-level TF-IDF.
- N-gram representations.
- Merchant description patterns.

A linear Support Vector Machine provides the text-based classification output.

**Stage 2 – Context-Aware Classification**

The second stage combines:

- Stage-1 text classification scores.
- Transaction amount.
- Calendar information.
- Unlabelled within-user transaction context.

A LightGBM gradient-boosted tree model combines these heterogeneous features to generate the final category prediction.

The system also uses confidence-based selective prediction.

Low-confidence transactions can be routed to a manual review queue instead of being automatically categorized.

**Research Outcome:**

| Metric            | FinCat |
| ----------------- | -----: |
| Accuracy          |  91.6% |
| Macro-F1          |  0.788 |
| Weighted F1       |  0.913 |
| Temporal Accuracy |  94.8% |
| Temporal Macro-F1 |  0.880 |

At a confidence threshold of 0.7, 91.5% of transactions were automatically categorized with 95.9% accuracy.

At a threshold of 0.9, automatic coverage was 83.3%, with 97.6% accuracy.

### 6.4 Gap-Consistency Recurring Payment Detection

**Problem:**

Recurring transactions may not occur on exactly the same date every month.

Payment descriptions can also change because of reference numbers, merchant formatting, and transaction identifiers.

Exact description and amount matching therefore misses many recurring payments.

**Proposed Approach:**

The proposed gap-consistency detector identifies regular transaction intervals and evaluates the consistency of payment timing and amounts.

Supported recurring periods include:

- Weekly – 7 days.
- Fortnightly – 14 days.
- Monthly – 30 days.

The detector:

1. Groups transactions associated with the same merchant.
2. Calculates inter-arrival gaps.
3. Compares gaps against supported recurring periods.
4. Checks for consistency across payment intervals.
5. Evaluates transaction amount stability.
6. Accounts for drifting dates and missed payment cycles.
7. Identifies probable recurring payment series.

**Research Outcome:**

| Detector                          | Precision | Recall |    F1 |
| --------------------------------- | --------: | -----: | ----: |
| Exact matching                    |      100% |  49.1% | 0.659 |
| Conventional interval rule        |      100% |  58.2% | 0.736 |
| Proposed gap-consistency detector |     99.8% |  85.0% | 0.918 |

The proposed approach significantly improved recurring payment detection compared with exact matching.

---

## 📊 7. Financial Analytics and Spending Alerts

### 7.1 Monthly Financial Indicators

For each month, the analytics stage computes the following indicators:

**Total Income**

Sum of all positive transaction amounts.

**Total Expenses**

Sum of the absolute values of all negative transaction amounts.

**Net Financial Position**

Difference between total income and total expenses.

```text
Net Position = Total Income - Total Expenses
```

**Category-Wise Expenses**

Total expenditure grouped by the assigned financial category.

These indicators provide the foundation for financial dashboards and monthly reports.

### 7.2 Recurring Financial Commitments

The system identifies recurring payment series and determines their contribution to the user's overall financial expenditure.

Potential recurring categories include:

- Insurance.
- Digital entertainment.
- Loan-related payments.
- Other regular merchant transactions.

### 7.3 Spending Anomaly Detection

FinanceKit AI+ investigates unusual spending changes using statistical methods.

The proposed volatility-normalized excess approach compares current category spending against the user's historical spending behaviour.

The research evaluates:

- Month-over-month percentage increase.
- Three-month mean comparison.
- Robust z-score using median and MAD.
- Empirical-Bayes shrinkage.
- Volatility-normalized excess.

**Important Research Finding:**

Spending alerts were the weakest component in the evaluation.

The proposed volatility-normalized excess approach achieved an AUPRC of 0.267 and a recall of 0.670, but its precision was only 0.265.

Consequently, user-defined budget alerts remain the primary mechanism, while statistical alerts should be treated as low-priority suggestions.

---

## 🧠 8. Claim-Level Grounded Financial Report Verification

### Problem

Generative AI systems can produce fluent financial summaries containing incorrect numerical values, category attribution errors, incorrect spending directions, or unsupported financial claims.

Such errors are particularly important in personal finance applications because users may rely on generated summaries to understand their financial position.

### Proposed Solution

FinanceKit AI+ introduces a claim-level verification mechanism that checks individual report sentences against computed financial indicators.

**Processing Workflow:**

1. Calculate financial indicators using validated transaction records.
2. Generate a structured financial fact sheet.
3. Pass the structured facts to the reporting component.
4. Generate a natural-language financial report.
5. Extract numerical claims and associated financial entities.
6. Compare reported values with computed indicators.
7. Verify category attribution.
8. Verify the direction of financial changes.
9. Remove or regenerate unsupported sentences.
10. Release the report only after the verification checks pass.

### Verification Categories

| Error Type        | Description                                            |
| ----------------- | ------------------------------------------------------ |
| Wrong Figure      | Reported amount differs from the computed value        |
| Wrong Attribution | Correct amount is assigned to the wrong category       |
| Wrong Direction   | Spending increase or decrease is incorrectly described |
| Fabricated Claim  | Report contains unsupported figures or claims          |
| Benign Rounding   | Minor acceptable numerical rounding                    |

### Research Outcome

| Verification Condition                   | Claim Verifier Detection |
| ---------------------------------------- | -----------------------: |
| Faithful reports flagged                 |                     0.8% |
| Benign rounding flagged                  |                     0.8% |
| Wrong figures                            |                    93.1% |
| Wrong category attribution               |                    98.1% |
| Wrong direction of change                |                     100% |
| Fabricated figures or unsupported claims |                     100% |

The verifier was evaluated on 475 reports using template-generated text and controlled error injections.

The evaluation measures the verification logic; it does not establish the error-detection performance of the verifier on unrestricted live LLM-generated text.

---

## 📚 9. Dataset and Experimental Methodology

### Dataset Description

The research uses a public, anonymized bank transaction corpus containing:

| Dataset Attribute       | Description                              |
| ----------------------- | ---------------------------------------- |
| Total Transactions      | 258,779                                  |
| Customers               | 880                                      |
| Data Type               | Anonymized banking transactions          |
| Transaction Information | Dates, descriptions, amounts, categories |
| Evaluation Approach     | Customer-disjoint and temporal testing   |

The transaction corpus is supplemented with statement documents and controlled perturbations generated from real transaction records.

### Experimental Research Questions

The evaluation is structured around six research questions.

| Research Question | Evaluation Objective                                                         |
| ----------------- | ---------------------------------------------------------------------------- |
| RQ1               | How accurately are bank statements parsed?                                   |
| RQ2               | Are duplicate uploads removed without losing legitimate transactions?        |
| RQ3               | How accurately are transactions categorized for unseen customers?            |
| RQ4               | Can recurring payments be detected despite timing and amount variations?     |
| RQ5               | Can the system identify unusual spending patterns?                           |
| RQ6               | Are generated financial reports faithful, and what are the processing costs? |

### RQ1 – Statement Parsing Evaluation

- 60 statements rendered using three different layouts.
- 7,256 transaction rows.
- 192 document pages.
- 30 statements additionally converted into noisy 200-DPI scans.
- Evaluation using row-level precision, recall, F1, and date-and-amount recall.

### RQ2 – Duplicate Detection Evaluation

- 600 accounts.
- Four uploads per account.
- 155,786 uploaded transaction rows.
- 74,156 duplicate rows in the experimental setup.
- Evaluation using precision, recall, F1, legitimate transaction loss, and financial amount error.

### RQ3 – Categorization Evaluation

- Five-fold cross-validation grouped by customer.
- Customer-disjoint testing.
- Temporal evaluation using June–August for training and September for testing.
- Evaluation using accuracy, macro-F1, weighted F1, calibration, and selective accuracy.

### RQ4 – Recurring Payment Evaluation

- 500 accounts.
- Injected weekly, fortnightly, and monthly payment series.
- Date variations of approximately 1–2 days.
- 8% missed cycles.
- Optional amount variations of up to 3%.
- Irregular decoy merchants.
- Evaluation using precision, recall, and F1.

### RQ5 – Spending Alert Evaluation

- 6,404 account-category pairs.
- 10% of pairs received injected spending spikes.
- Spending increases ranged from 1.5× to 3×.
- Evaluation using precision, recall, F1, AUPRC, and alert burden.

### RQ6 – Report Verification and Runtime Evaluation

- 475 reports from 400 real accounts.
- August and September account-months.
- Five injected report error types.
- Evaluation using error-detection rate, false-alarm rate, runtime, and report caching.

---

## 📈 10. Overall Research Performance

The following table summarizes the major experimental findings reported in the manuscript.

| Component           | Metric                      |  Result |
| ------------------- | --------------------------- | ------: |
| Statement Parsing   | Exact row recovery          | 99–100% |
| Duplicate Detection | Precision                   |    100% |
| Duplicate Detection | Recall                      |   98.3% |
| Duplicate Detection | Legitimate rows deleted     |       0 |
| FinCat              | Accuracy                    |   91.6% |
| FinCat              | Macro-F1                    |   0.788 |
| Recurring Detection | Precision                   |   99.8% |
| Recurring Detection | Recall                      |   85.0% |
| Spending Alerts     | AUPRC                       |   0.267 |
| Spending Alerts     | Precision                   |   26.5% |
| Report Verification | Attribution error detection |   98.1% |
| Report Verification | Direction error detection   |    100% |
| Report Verification | Fabrication detection       |    100% |

### Processing Efficiency

The research reports:

- 23 ms median processing time for the complete analytics chain per account, excluding OCR and model calls.
- Less than 60 ms for the largest evaluated accounts.
- Approximately 60–100 ms per text PDF page for parsing.
- Approximately 4–6 seconds per scanned PDF page.
- 27% fewer language-model calls through report caching in the simulated usage scenario.

These results demonstrate the computational efficiency of the analytics stages under the reported experimental conditions.

---

## 🛠️ 11. Technology Stack

The research manuscript describes the application architecture and experimental implementation using the following technologies.

| Layer            | Technology                | Purpose                                |
| ---------------- | ------------------------- | -------------------------------------- |
| Frontend         | React.js                  | Interactive user interface             |
| Backend          | Node.js                   | Application server                     |
| API Framework    | Express.js                | REST API development                   |
| Database         | MongoDB Atlas             | Financial transaction storage          |
| Authentication   | JWT                       | Secure user authentication             |
| Analytics        | Python                    | Financial data processing              |
| Machine Learning | Scikit-learn              | Transaction classification             |
| Machine Learning | LightGBM                  | FinCat second-stage model              |
| NLP              | TF-IDF                    | Transaction description representation |
| PDF Processing   | pdfplumber                | Text and layout extraction             |
| OCR              | Tesseract 5               | Scanned statement processing           |
| Generative AI    | Google Gemini integration | Natural-language financial reporting   |
| Fingerprinting   | SHA-256                   | Statement identification               |
| Reporting        | ReportLab                 | Document generation                    |

---

## 🔄 12. Complete System Workflow

```text
START
  |
  v
User Authentication
  |
  v
Upload Bank Statement PDF
  |
  v
Generate SHA-256 Fingerprint
  |
  v
Check Previously Uploaded Statement
  |
  v
Extract Transaction Information
  |
  v
Layout-Aware Parsing / OCR
  |
  v
Validate Extracted Transactions
  |
  v
Multiset-Based Duplicate Detection
  |
  v
FinCat Transaction Categorization
  |
  v
Confidence-Based Review
  |
  v
Calculate Financial Indicators
  |
  v
Detect Recurring Payments
  |
  v
Analyze Spending and Budgets
  |
  v
Generate Structured Financial Facts
  |
  v
Generate Natural-Language Report
  |
  v
Claim-Level Verification
  |
  v
Present Verified Financial Insights
  |
  v
END
```

---

## 🔐 13. Security and Privacy Considerations

FinanceKit AI+ incorporates architectural security measures for managing personal financial information.

- JWT-based authentication.
- User-specific transaction storage.
- Owner-scoped database queries.
- Controlled access to financial records.
- Environment-based secret management.
- Aggregate-only information for AI reporting prompts.
- Verification of generated financial claims.

**Research limitation:** The manuscript addresses privacy architecturally but does not provide formal privacy guarantees or a formal security proof.

---

## ⚠️ 14. Research Limitations

The research identifies several limitations that should be considered when interpreting the experimental results.

1. **Scanned Statement Processing:** OCR performance varies across different scanned document layouts. Some scans lose a substantial proportion of exact transaction rows.

2. **Dataset Generalization:** The evaluated transaction corpus represents anonymized US banking accounts over four months. Generalization to Indian banking formats, UPI transactions, other languages, and longer histories remains to be established.

3. **Rare Transaction Categories:** Some infrequent categories perform poorly because of limited training examples.

4. **Spending Alerts:** Statistical alerts remain unreliable when only short financial histories are available.

5. **Recurring Payment Evaluation:** Recurring payment series were generated using controlled injection procedures, and the detector was refined after observing injection results. Therefore, the reported recall may be optimistic.

6. **Report Verification:** The verifier was tested on template-generated reports because a live LLM was not called in the experimental environment.

7. **User Evaluation:** No user study was conducted to establish the effect of the system on financial understanding and decision-making.

8. **Privacy Guarantees:** The architectural safeguards were not supported by formal privacy guarantees.

---

## 🚀 15. Future Enhancements

The following improvements are identified as future research directions:

- Extend statement parsing to Indian banking formats.
- Improve extraction of UPI references and multilingual transactions.
- Evaluate the framework using real scanned bank statements.
- Improve categorization of rare transaction classes.
- Introduce active learning using user-corrected transaction labels.
- Improve spending anomaly detection using longer transaction histories.
- Evaluate claim verification on unrestricted LLM-generated reports.
- Investigate stronger financial data privacy guarantees.
- Conduct controlled user studies to measure financial understanding and decision-making.
- Improve recurring payment detection using real-world recurring payment ground truth.

---

## 📖 16. Research Contributions

The major contributions of this work are:

**1. Stage-Wise Financial Processing Framework**

A formal processing model that defines parsing, validation, categorization, analytics, and grounded report generation as independently testable stages.

**2. Improved Statement Parsing**

A layout-aware parser with an OCR processing path for different bank statement formats.

**3. Reliable Duplicate Detection**

A fingerprint-based multiset approach that removes repeated uploads while preserving legitimate repeated transactions.

**4. FinCat Categorization Framework**

A two-stage classification architecture combining word-level and character-level textual features with numerical, calendar, and within-user contextual information.

**5. Recurring Payment Detection**

A gap-consistency approach that identifies recurring financial commitments despite changes in transaction timing and amounts.

**6. Grounded Financial Reporting**

A claim-level verification approach that checks figures, category attribution, and financial change directions before a report is released.

**7. Reproducible Experimental Evaluation**

A six-question evaluation framework incorporating customer-disjoint testing, temporal testing, controlled perturbations, and component-level performance measurements.

---

## 📄 17. Publication Information

**Full Research Title:**

*FinanceKit AI+: A Stage-Wise Evaluated and Grounded Framework for Automated Bank-Statement Analysis and Personal Financial Intelligence*

**Research Domain:**

- Artificial Intelligence.
- Machine Learning.
- Financial Technology.
- Personal Financial Management.
- Natural Language Processing.
- Document Intelligence.
- Grounded Generative AI.
- Financial Data Analytics.

**Research Dataset:**

Bank transaction classification with DeBERTaV3 – code and anonymized transaction data.

Repository: [https://github.com/wanadzhar913/bank-transaction-classification-debertav3](https://github.com/wanadzhar913/bank-transaction-classification-debertav3)


---

## ⭐ 18. Acknowledgement

We acknowledge the use of the publicly available anonymized bank transaction dataset used in the experimental evaluation.

We also acknowledge the research and development contributions of the Department of Artificial Intelligence and Machine Learning and the Department of Computer Science and Engineering, Saveetha Engineering College.

---

\<p align="center">   \<strong>FinanceKit AI+\</strong> \</p>

\<p align="center">   Turning Financial Transactions into Reliable Financial Intelligence. \</p>

\<p align="center">   \<em>Accuracy in Data. Intelligence in Analysis. Trust in Every Report.\</em> \</p>
