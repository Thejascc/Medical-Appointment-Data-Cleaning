# Medical Appointment No-Show Data Cleaning and Preprocessing

## Overview
This project focuses on cleaning and preparing the **Medical Appointment No-Show dataset** for analysis. The dataset contains information about patient demographics, appointment scheduling, and attendance. The main objective was to handle inconsistencies, missing values, and create a structured dataset ready for analysis and visualization.

---

## Dataset
- **Source:** Kaggle - Medical Appointment No Shows  
- **Key Features:**
  - Patient ID
  - Gender
  - Age
  - Scheduled Day
  - Appointment Day
  - Neighbourhood
  - Health and Social Factors
  - No-Show Status

---

## Data Cleaning and Preprocessing Steps
1. **Handling Missing Values and Duplicates**
   - Identified null values and addressed them appropriately.  
   - Removed duplicate records to maintain data quality.  

2. **Standardizing Column Names and Formats**
   - Cleaned column headers for consistency (lowercase, underscores).  
   - Standardized categorical text values like gender.  

3. **Data Type Conversion**
   - Converted dates to a consistent datetime format.  
   - Ensured numeric columns, such as age, had the correct data type.  

4. **Removing Invalid Data**
   - Removed negative ages.  
   - Dropped unnecessary columns such as Patient ID.  

5. **Encoding Categorical Variables**
   - Converted the target variable (No-Show) from Yes/No to numeric values.  

6. **Creating Derived Features**
   - Extracted weekdays from appointment and scheduled dates.  
   - Calculated waiting days between scheduling and appointment.  

7. **Final Verification**
   - Checked data types, null values, and overall dataset consistency.  

---

## Exploratory Data Analysis (Visual Insights)
- Distribution of patients by gender  
- Count of attended vs missed appointments  
- Age distribution of patients    
- Appointments by weekday  
- Waiting days distribution  
- No-show patterns by social factors (e.g., scholarship status)  

---

## Key Learnings
- How to handle missing values and duplicates efficiently  
- Importance of data type conversion and standardization  
- Creation of new features for deeper insights  
- Preparing a clean dataset for analysis and visualization
