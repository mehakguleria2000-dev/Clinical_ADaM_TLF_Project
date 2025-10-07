# Clinical_ADaM_TLF_Project (mock study- Drug X for Type 2 Diabetes)

## Project Overview
"This mock project demonstrates the end-to-end clinical SAS programming workflow from raw data to SDTM, ADaM dataset creation and TLF generation. The study evaluates the efficacy of Drug X compared to Placebo in Type 2 Diabetes using fasting Glucose as efficacy parameter."

## Steps Overview 
### **Step 1 - SDTM Creation**
- Import raw csv data (DM, EX, LB)
- Create SDTM-Compliant datasets
- Converts test dates to sas date format
**Output:**
  SDTM.DM SDTM.EX SDTM.LB

### **Step 2 - ADaM Dataset Derivation**
- Create 'ADSL' (Subject-level Dataset) by merging 'DM' and 'EX'
- Create 'ADLB' (Lab Analysis Dataset) from 'LB' for glucose
- Derives Baseline, Week 12, and Change-From-Baseline (CHG)
**OUTPUT**
'ADAM.ADSL', 'ADAM.ADLB'

### **Step 3 - TLF Generation**
**Table:** Mean change in glucose (Week 12) by Treatment
**Listing:** Subject-level glucose data
**Figure:** Mean change from baseline by visit (PROC SGPLOT)
**Output**
'SUMMARY_TABLE.CSV', 'LISTING.CSV' and glucose change figure

## Key Learning Points
- End-to-end SDTM -> ADaM -> TLF Pipeline
- Realistic CDISC-style mock datasets
- Statistical summary and visualization using PROC MEANS and PROC SGPLOT
- Clinical domain knowledge integration (Diabetes Effcacy Analysis)

## SAS Procedure Used 
| Proc Import | Data Manipulation | Data Step, Merge, Retain | Summary Stats | Proc Means | Listings | Proc Print | Proc SGPLOT | Proc Export |

## Author
**Mehak Guleria**
Clinical SAS Programmer | B.Sc. Nursing |
