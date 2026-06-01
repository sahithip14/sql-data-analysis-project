### 🧹 SQL Data Cleaning & Exploratory Analysis — Customer Transactions
<p align="left">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white"/>
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Level-Beginner%20Friendly-blueviolet?style=for-the-badge"/>
</p>

### 📌 Project Overview
This project focuses on cleaning and standardizing a real-world style Customer Transaction dataset using MySQL.
Raw data is often messy — with missing values, duplicates, formatting issues, and invalid entries.
This project tackles all of those problems step-by-step using SQL queries.

### 🎯 Objectives

Handle missing/null values in key columns
Identify and remove duplicate records
Fix email format inconsistencies
Standardize categorical fields like payment method
Remove invalid/failed transactions
Replace negative/invalid numeric values
Normalize text formatting in customer names


### 🗂️ Dataset
ColumnDescriptionTransactionIDUnique ID for each transactionCustomerNameName of the customerEmailCustomer email addressPhoneNumberCustomer phone numberPurchaseAmountAmount spent in the transactionPaymentMethodMode of payment (e.g., credit card, UPI)StatusTransaction status (success / failed)

Table Name: customertransaction


### 🛠️ Tools Used

MySQL — Data cleaning & querying
MySQL Workbench — Query execution environment


### 🔧 Data Cleaning Steps
✅ Step 1 — Fill Missing Emails
Replaced blank email fields with a placeholder value to avoid null-related errors downstream.
sqlUPDATE customertransaction 
SET email = 'unknownemail@example.com'
WHERE email = '';

✅ Step 2 — Remove Duplicate Records
Identified duplicates based on PhoneNumber and kept only the record with the minimum TransactionID.
sqlDELETE FROM customertransaction
WHERE TransactionID NOT IN (
  SELECT * FROM (
    SELECT MIN(TransactionID)
    FROM customertransaction
    GROUP BY phonenumber
  ) AS temp_table
);

✅ Step 3 — Fix Email Format Issues
Appended .com to emails that were missing the domain extension.
sqlUPDATE customertransaction
SET email = CONCAT(email, '.com')
WHERE email NOT LIKE '%com';

✅ Step 4 — Standardize Payment Method Names
Unified all card-based payment entries under a consistent label 'credit card'.
sqlUPDATE customertransaction
SET paymentmethod = 'credit card'
WHERE paymentmethod LIKE '%card%';

✅ Step 5 — Remove Failed Transactions
Deleted all records where the transaction status was 'failed' to retain only valid data.
sqlDELETE FROM customertransaction 
WHERE status = 'failed';

✅ Step 6 — Replace Negative Purchase Amounts
Set all negative purchase amounts to NULL as they represent invalid or erroneous entries.
sqlUPDATE customertransaction
SET purchaseamount = NULL
WHERE purchaseamount < 0;

✅ Step 7 — Capitalize Customer Names
Standardized all customer names to Proper Case (first letter uppercase, rest lowercase).
sqlUPDATE customertransaction
SET customername = CONCAT(
  UPPER(LEFT(customername, 1)),
  LOWER(SUBSTRING(customername, 2))
)
WHERE customername IS NOT NULL;

### 📊 Summary of Cleaning Operations
#Issue FoundAction Taken1Missing email addressesFilled with placeholder2Duplicate phone numbersRemoved duplicate rows3Incomplete email formatsAppended .com4Inconsistent payment labelsStandardized to credit card5Failed transactionsDeleted from dataset6Negative purchase amountsReplaced with NULL7Inconsistent name casingApplied Proper Case formatting

### 💡 Key Learnings

How to use UPDATE with WHERE conditions safely (SQL_SAFE_UPDATE)
Using subqueries inside DELETE to remove duplicates smartly
String functions: CONCAT(), UPPER(), LOWER(), LEFT(), SUBSTRING(), LIKE()
Importance of data validation before analysis

