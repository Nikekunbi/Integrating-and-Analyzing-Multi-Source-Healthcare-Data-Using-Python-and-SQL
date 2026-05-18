# Integrating-and-Analyzing-Multi-Source-Healthcare-Data-Using-Python-and-SQL
Import and combine patient, claims, and lab data into Excel for unified analysis.  Identify and fix missing values, duplicates, and inconsistencies in the datasets.
In this project, you will demonstrate your ability to:

Import and combine patient, claims, and lab data into Excel for unified analysis.

Identify and fix missing values, duplicates, and inconsistencies in the datasets.

Utilize formulas, sorting, and filtering in Excel to summarize trends and gain valuables formulas, sorting, and filtering in Excel to summarize trends and insights.

Write SELECT and JOIN queries to analyze the data sets. 

Your final deliverable is a document titled "Healthcare Data Integration and Analysis_Your Initials," which can be created using the template document, Template_Healthcare Data Integration and Analysis.  

In this document, you will capture each step of your work by including answers or screenshots of your code and outputs, as applicable, for different tasks within the project. You can expect to spend about 1 hour and 30 minutes completing the project and this document.

You can complete this project as either an AI-graded assignment or a peer-reviewed one. If you choose the AI-graded option, your work will be evaluated automatically by an AI tool. If you choose the peer-review option, your submission will be reviewed by fellow learners. 

You can earn a maximum of 40 points in this final project. The points are distributed across the four key tasks:

Task 1: Import the data sets from text files into spreadsheet format (4 points)

Task 2: Analyze the data sets using Excel (12 points)

Task 3: Identify and fix the issues in a data set using Python (16 points)

Task 4: Analyze the data sets using SQL (8 points)

Recall of the project scenario
You have been hired as a Healthcare Data Analyst at a multi-clinic system managing a large number of patients. The organization is launching a Population Health Improvement Initiative focusing on health ailments such as hypertension, diabetes, Osteoarthritis, and high LDL cholesterol. 

The leadership of the organization needs a unified, clean, and trustworthy dataset combining information from:

Electronic Health Record (EHR) system (patient demographics + chronic condition status)

Pharmacy system (medication fills)

Lab_Test_Results (Clinical diagnostic test results)

About the datasets
Patients– Contains patient demographics (such as DOB, Gender, ZipCode and primary chronic condition (with ICD-10 code)) derived from an Electronic Health Record system. This is provided in the Jupyter Notebook template. 

Pharmacy_Claims – A data set including medication dispensing events, detailing the prescribed drug, dosage, fill date, billing charge amount, and reimbursement paid amount by the payer. This is provided as a text file, Pharmacy_Claims. 

Lab_Results– A data set including clinical diagnostic test results (e.g., HbA1c, LDL) with the date of collection, the measured result value, reference ranges, and an abnormal flag indicator. This is provided as a tsv file, Lab_Results.

Note: The data sets provided are AI-generated. 

Project structure
The project comprises two main parts: Part 1 and Part 2. 

Part 1 includes task 1 and task 2, which are to be attempted using a spreadsheet tool such as MS Excel.

Task 1: Import the data sets from text files into a spreadsheet format 

Task 2: Analyze the data sets using Excel

Part 2 includes task 3 and task 4, which are to be attempted in a Jupyter Notebook template.

Task 3: Identify and fix issues in a data set using Python

Task 4: Analyse the data sets using SQ

Project tasks
Part 1
To complete the tasks in Part 1, download the text file for the  Pharmacy_Claims data set and the TSV file for the Lab_Results data sets.

Task 1: Import the datasets from text files into spreadsheet format

a.  Import the data set from Pharmacy_Claims.txt into Pharmacy_Claims.xlsx (or any other spreadsheet format)

b. Import the data set from Lab_Results.tsv into Lab_Results.xlsx (or any other spreadsheet format)

Instructions: Take screenshots of Pharmacy_Claims.xlsx and Lab_Results.xlsx, displaying the column headers and at least 5 data rows (records). Insert your screenshots in the relevant fields of the submission template. 

Task 2: Analyze the data sets using Excel

2.1: Considering the Pharmacy_Claims data set, answer the following questions:

a. How many paid amounts exceed $250? (Hint: Filter the Pharmacy_Claims sheet to show PaidAmount > $250.)

b. Which payer has paid the highest amount (Hint: Sort on PaidAmount (Z to A))?

c. What is the total amount paid by the payer identified in part b, across all claims. (Hint: UseSUMIF)

2.2: Based on the Lab_Results data set, answer the following questions:

a. Within the “LDL Cholesterol” test, what is the top result? (Hint: Filter the sheet to only ‘LDL Cholesterol’ test and then sort on TestResultValue (Z to A)). 

b.  What is the average value for the “LDL Cholesterol” test? (Hint: Use AVERAGEIF)

c.  How many patients have high LDL Cholesterol (> 160 mg/dL)? (Hint: Use AVERAGEIF)

Instructions: Enter the generated answers in the relevant fields of the submission template.  For AI evaluation purposes, do NOT include units or any additional text—only provide the numeric value.

Part 2

For attempting this part, download the Project_Healthcare Data Integration and Analysis Jupyter Notebook template.

For Task 3, the link to the Patients_EHR_raw_data.csv dataset is already included in this template. Alternatively, you can download the dataset .  

For Task 4, the required database and tables are already created in the Jupyter Notebook template. 

Task3: Identify and fix the issues in a data set using Python

3.1: Write the Python code to identify

a. Number of missing values 

b.  Number of duplicate rows

c. Inconsistent categorical entries in the Gender column

d. Inconsistent date formats in the AdmissionDate column

3.2: Write the Python code to fix the issues

a. If the missing value is in a numerical column, fill it with mean or median, or mode. If the missing value is in a categorical column, fill it with 'Unknown.'

b. Identify and remove exact duplicate rows, keeping only the first occurrence.

c. Standardize the entries in the Gender column. Convert M/male/m → Male', F/Female/f → 'Female' 

d. Standardize date formats using pandas.to_datetime() with infer_datetime_format

e. Save the cleansed data set to a CSV file. 

Instructions: For each part, take screenshots of the code. Insert your screenshots in the relevant fields of the submission template. 

Task4: Analyze the data sets using SQL

a. List all patients born before 1980. 

b. List all female patients suffering from Type 2 Diabetes.

c. Display all lab tests performed. List each patient (PatientID, Gender, and DateOfBirth from patients) with their lab test name and result value (TestName and TestResultValue from lab_results).

d. Display all distinct patients with their payer(s). List each patient (PatientID, Gender, and DateofBirth from patients) with their payer(s) from pharmacy_claims).

Instructions: For each part, take screenshots of the query. Insert your screenshots in the relevant fields of the submission template. 
