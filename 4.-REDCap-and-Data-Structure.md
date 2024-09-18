## 1. Overall

### 1.1 General REDCap variable notes

* Variable names generally follow the structure “[form prefix]_[variable name]”
* Variables ending in “dt” or “date” are generally dates
* “_fversion” variables are used for form versioning
* “record_id”: unique identifier for each RECOVER participant
* “redcap_event_name”: a label indicating the study visit and arm. See cohort-specific notes [put file/section names here] for more information on visits and arms
* “redcap_repeat_instrument”: name of repeating form. Repeating forms are those that can be completed multiple times per visit.
* “redcap_repeat_instance”: instance of repeating form
* Raw REDCap data structure: one row per participant per visit per instance, columns for every variable
* We have written code (name of file here) to create a list of datasets (formds_list) where only relevant columns and rows are kept for each form’s dataset. For example, the Demographics form can be accessed by referencing formds_list$demographics

### 1.2 Categorical variables

* In the raw data, categorical variables that correspond to multiple-choice “radio button” questions in REDCap will typically have numeric values that map to the responses as described in the data dictionary.
* We have written code to parse the data dictionary and convert raw REDCap categorical variables to factors in R (adult_afmts)

### 1.3 Multi-select/checkbox questions

* These are questions where it is possible to select more than one response
* Each response will show up as a separate binary (0/1) variable in the data. These variables will follow the naming convention “[variable name]___[selection]”
* If a checkbox is not selected, the value for the corresponding variable will be 0
* Once the form is opened, all checkbox variables will default to 0
* Most multi-select questions in RECOVER have a “Prefer not to answer” option, so if all variables for a question are 0, we can assume the entire question was skipped and should be treated as missing.

### 1.4 Branching logic

* Questions with branching logic are only shown when participants meet certain criteria
* Please be aware of branching logic when determining whether a variable should be treated as missing. For example, the “Changes to menstrual cycle” symptom question is only shown to participants who were assigned female at birth and who are currently menstruating. When assessing the prevalence of other symptoms, we might assume that people who did not answer the question did not have the symptom, but in this case, we first need to consider whether the participant was given the opportunity to answer the question at all. 

### 1.5 Merging datasets

* Datasets can be merged using record_id, redcap_event_name (if longitudinal), and redcap_repeat_instance (if repeating)

### 1.6 Special considerations for missing data

* Missing data for multi-select questions should be treated carefully. If a checkbox is not selected, the value for the corresponding variable will be 0. Once the form is opened, all checkbox variables will default to 0. Most multi-select questions in RECOVER have a “Prefer not to answer” option, so if all variables for a question are 0, we can assume the entire question was skipped and should be treated as missing.
* Questions with branching logic are only shown when participants meet certain criteria. Please be aware of branching logic when determining whether a variable should be treated as missing

## 2. Adult and Pregnancy

### 2.1 General notes

* “redcap_event_name”: The first visit is indicated as “baseline_arm_1”. This indication is the same regardless of the time since index. For acute cohort participants, the baseline_arm_1 visit is within 30 days of index date. For post-acute cohort participants, the baseline_arm_1 visit occurs more than 30 days after index. The first follow-up study visit is indicated as “followup_1_arm_1” regardless of how many months since the first visit. That is, if a participant has a first follow-up visit at 3-months or at 6-months after the baseline_arm_1 visit, it will be indicated as the followup_1_arm_1 visit.  The second visit is indicated as “followup_2_arm_1”, again regardless of the timing, and so on.
* Some forms are completed only at enrollment, some are completed at follow-up visits, and others are completed as needed throughout the study. Table 2.1 shows the schedule of assessments
* Table 2.2 contains basic descriptions of each form

### 2.2 Dates and study visits

* Generally, a participant’s study schedule is based on their index date
    * For acutely reinfected participants (post-acute participants with a reinfection within 30 days of a visit), the study schedule is based on their most recent positive COVID test result date or, if test not available, the date of COVID symptom onset. This designation is reflected in the REDCap variable “enrl_reinfacute”. Acutely reinfected participants will still be marked as “post-acute” in the “acute_yn” variable. 
    * Crossover schedule is based on first on-study infection
* Index date (index_dt): 
    * For infected participants, this is the date of their first COVID infection (first positive COVID test result or, if test not available, date of COVID symptom onset). 
    * For crossover participants (those who enroll as uninfected and have an on-study infection), this is the date of their first on-study COVID infection. 
    * For uninfected participants, this is the date of a qualifying negative COVID test result. 
    * For pregnancy sites, the index date for uninfected participants is the prior delivery date.
* Visit date (visit_dt): This is typically the start of the visit. It is manually entered by coordinators based on when surveys are sent out or the planned in-person visit date. Other forms may have different collection dates.
* Variables for form collection dates typically follow the naming structure “[form prefix]_colldt”. These variables are automatically filled in when the form is initiated as a survey.
* The study schedule is calculated based on 90-day increments between visits, with +/- 45 day intervals around the expected visit dates
* The cut_to_fum function can be used to map visits or forms to their corresponding study visit month based on the number of days between index and the visit date or form collection date
* For analyses that primarily use data from one form, we generally recommend using that form’s collection date to determine the time since index, rather than the visit_dt with the same redcap_event_name. This is because forms may sometimes be completed much later than the date the Visit form was initiated.
* Pregnancy:
    * Infected participants were pregnant at the time of their infection, uninfected participants were given an index date of their delivery date

### Table 2.1: Schedule of assessments

<img width="1087" alt="Screenshot 2024-09-18 at 9 44 20 AM" src="https://github.com/user-attachments/assets/207ba9e0-c5d2-4db2-9ab0-a7018b728554">

### Table 2.2: Form descriptions

<img width="969" alt="Screenshot 2024-09-18 at 9 45 16 AM" src="https://github.com/user-attachments/assets/43a342bd-f8f2-41da-9482-fc329d166d04">

## 3. Pediatric