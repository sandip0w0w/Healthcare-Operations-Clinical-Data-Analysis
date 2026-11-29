# HealthCare-Analysis

### Business Questions
### 1. What percentage of total hospital admissions does each admission type represent, and how can these ratios guide bed management, cross-ward flex staffing, and alternate capacity strategies (such as reallocating underutilized Trauma or Newborn beds during Emergency surge periods)? 
<img width="447" height="237" alt="image" src="https://github.com/user-attachments/assets/5111d301-e3d1-4082-96a0-5797f3911f4b" />

### Key Highlights and Answer
* **Core Bed & Volume Distribution:** ER takes up over half of all patients (53.05%) staying about 4 days, while planned Elective visits (18.54%, 4 days) and Urgent cases (18.16%, 5 days) take up equal slices of volume—though Urgent patients stay a day longer; Trauma (0.02%, 5 days), Newborn (0.01%, 3 days), and Not Mapped (10.22%, 4 days) cover the rest.
* **Smarter Staffing & Overflow Beds:** Open up rarely used Trauma and Newborn space as temporary beds when the ER gets slammed, and move extra nurses from quiet planned-surgery shifts over to Urgent floors to handle their longer stays.
* **Actionable Next Step:** Fix the missing intake labels for the 10.22% "Not Mapped" group, and set up clear rules to automatically shift staffing and beds whenever ER intake spikes.


### 2. What is the business impact of unmapped admission records, and how should clinical operations resolve this data gap?
<img width="447" height="237" alt="image" src="https://github.com/user-attachments/assets/8e28de9d-1859-42bd-ba64-95062903c789" />

### Key Highlights and Answer
* **Revenue & Reporting Exposure:** Not Mapped records represent 10.22% of total patient encounters with an average stay of 4 days. Leaving 1 in every 10 patients uncategorized risks misallocating department budgets and distorts service-line cost accounting.
* **Actionable Next Step:** Health Information Management (HIM) teams should audit source intake codes for this 10.22% segment to map them to standard categories (Emergency, Urgent, or Elective), ensuring compliance without warping existing length-of-stay benchmarks.

### 3. What are the top medical specialties by distribution of admissions, and what is their average length of stay (ALOS)? How are admissions volume and ALOS related across specialties, and how can we use this insight to optimize workforce allocation?

<img width="596" height="236" alt="image" src="https://github.com/user-attachments/assets/5a4d41c6-8a1e-4caf-8d64-fb8cb355ca77" />


### Key Highlights and Answer
* **Volume Distribution:** Admissions categorized under "Unknown Medical Specialty" represent the highest volume, with an Average Length of Stay (ALOS) of 4 days. This is followed by Internal Medicine (ALOS: 5 days), Emergency/Trauma (4 days), Family/General Practice (4 days), and Cardiology (4 days).
* **Data Quality & Operational Risks:** Approximately 49% of patients are admitted by physicians with an unspecified or "Unknown" specialty. This critical data gap indicates that nearly half of all admissions may lack proper routing to specialized care units, posing potential compliance and regulatory risks. Furthermore, this obscures true patient demand, hindering accurate workforce planning and potentially masking understaffing within defined specialties.
* **Actionable Next Steps:**

      **1. Enforce HIMS Data Governance:** Mandate that all patient admissions are recorded through the Hospital Information Management System (HIMS) with a required specialty field to prevent future "Unknown" classifications.
 
      **2. Conduct a Retrospective Data Audit:** Initiate a review of the existing "Unknown" specialty admissions to retroactively classify them where possible, establishing a reliable baseline for accurate analysis.
  
      **3. Defer Specialty-Specific Staffing Changes:** Due to the high volume of unclassified admissions, reliable workforce allocation recommendations cannot be made at this time. Prioritize data quality improvements before attempting to rebalance staff across specialties.



