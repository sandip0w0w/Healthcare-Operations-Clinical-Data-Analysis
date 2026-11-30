# Healthcare Operations & Clinical Data Analysis

## Executive Summary
This repository contains an operational and data quality analysis evaluating patient admission dynamics, data integrity, physician specialty utilization, and laboratory test volume across hospital encounters. 
While hospital operations handle significant volume through Emergency (**53.05%**) and Urgent/Elective pathways (**36.7%**), major data quality gaps—specifically unmapped admission types (**10.22%**) and missing medical specialties (**49%**) currently obscure operational demand and introduce financial and compliance risks.

## Business Questions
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


### 4. How do average length of stay (LOS) and lab procedure volume vary across primary payer categories and admission types?
<img width="723" height="723" alt="image" src="https://github.com/user-attachments/assets/a493a14b-b29f-4c86-b1ac-01e1bf1cafc9" />


### Key Highlights and Answer
* **Reason for Admission Drives Test Volume:** How a patient enters the hospital (admission type) has the biggest impact on lab tests. Emergency and Trauma patients average 43 to 52 lab tests per stay, while scheduled (Elective) patients average 32 to 35 lab tests.
* **Insurance Differences Are Minor:** Within the same admission type, patients with different insurance types receive roughly the same number of lab tests (for example, Elective stays differ by only 3 tests across insurance groups).
* **Trauma Patients Have the Highest Care Needs:** Patients admitted through Trauma Centers with Commercial insurance have the longest average hospital stays (6 days) and the highest number of lab tests (52 tests).
* **Patient Health, Not Insurance, Explains High Test Counts:** Patients on government programs (like Medicare) are generally older and have more medical conditions. Their higher test counts reflect complex health needs rather than unnecessary testing.


## Strategic Summary Matrix

| Focus Area | Key Observation | Operational Risk | Business Impact |
| :--- | :--- | :--- | :--- |
| **Admission & Bed Volume** | ER admissions account for **53.05%** of total volume (4-day ALOS), while Urgent stays average **5 days**. | Bed bottlenecks during peak ER surges and misaligned staffing on Urgent floors. | Increased wait times, ED crowding, and reduced patient throughput. |
| **Admission Data Integrity** | **10.22%** of encounters are recorded as "Not Mapped" (4-day ALOS). | Misrepresented department utilization and cost allocation. | Revenue reporting exposure and compliance audit risks. |
| **Specialty Data Governance** | **49%** of admissions lack a recorded specialty ("Unknown Medical Specialty"). | Inability to track specialty demand or establish evidence-based staffing ratios. | Suboptimal clinical workforce allocation and operational inefficiency. |
| **Lab Utilization & Payers** | Admission acuity (Emergency/Trauma: 43–52 labs) is the main driver of lab volume, not payer type. | Misinterpreting higher Medicare lab counts as over-utilization rather than clinical need. | Ineffective cost-cutting strategies targeting insurance groups instead of care pathways. |

---

## Action Plan

1. **Capacity Management:** Establish automated surge triggers to shift staffing and utilize underutilized beds (e.g., Newborn/Trauma overflow) during ER intake surges.
2. **Data Governance:** Update HIMS system validation to make admission type and physician specialty mandatory fields upon registration.
3. **Data Remediation:** Instruct HIM to conduct retrospective chart audits on the 10.22% "Not Mapped" admissions and 49% "Unknown Specialty" records.
4. **Utilization Reviews:** Shift clinical performance audits to focus on admission acuity pathways rather than payer categories.



