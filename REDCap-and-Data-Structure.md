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
