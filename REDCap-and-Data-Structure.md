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



