SSBC/PBN Phenotypic Collection

## Instruments

Administration, Demographics, and Tracking instruments can be entered by users confirmed trained by their site lead. Clinical Assessment instruments can only be entered by a certified clinical assessor.

### Admin/Demographics
* ID Administration
* Pre-entry Summary
* Visit Status
* Demographics

### Clinical Assessment
* Medical History
* COVID-19
* Medications Display
* Medications
* Occupation & Education
* General Probes
* General Probes Hospitalization
* SIPS 5 _(removed/CHR only)_
* PANSS (D1)
* Columbia Suicide Severity Rating Scale Adult (CSSRS-A)
* Young Mania Rating Scale (YMRS)
* Quick Inventory of Depressive Symptomatology (Semi-structured Interview) (QIDS-C SSI)
* Global Functioning: Social
* Global Functioning: Role
* Social and Occupational Functioning Assessment Scale (SOFAS)
* DSM-5 Diagnosis
* PNC Substance Use Questionnaire (PNC Substance)
* Pittsburgh Sleep Quality Index (PSQI)
* Morningness-Eveningness Questionnaire (MEQ) [BD2 Mod]
* Adverse Childhood Experiences (ACE) [v2]

### Tracking
* Pre-LP Physical & Blood Test
* Neuroimaging Tracking
* Biosample Collection
* Biosample Collection [Urine]

## Missing Data Codes

* UNK, Unknown
* NA, Not applicable
* M, Missing
* UR, Unable to rate

## Changes

### 2026-12-11

* Added Medications Display instrument

### 2025-08-13

* Updated qualifying diagnosis variables in PBC Collection
> * psy_pd_any -> psy_dx
> * psy_pd_onset_age -> psy_dx_onset_age
> * psy_pd_source -> psy_dx_source

### 2025-07-17

* Separated SSBC and PNB collection.
* Updated SSBC MRI sequence labels and variables to new PBN nomenclature.

### 2025-03-19

* Added Northwell Site ID

### 2025-03-26

_Repeated instruments_

Instruments set to be repeatable within a timepoint and added date of collection:
* Young Mania Rating Scale (YMRS)
* Quick Inventory of Depressive Symptomatology (Semi-structured Interview) (QIDS-C SSI)

### 2024-11-07

*PBN Changes*

_Updated fields_
* group -> added BD option

_Added instruments_
* Young Mania Rating Scale (YMRS)
* Quick Inventory of Depressive Symptomatology (Semi-structured Interview) (QIDS-C SSI)
* Pittsburgh Sleep Quality Index (PSQI)
* Morningness-Eveningness Questionnaire (MEQ) [BD2 Mod]
* Adverse Childhood Experiences (ACE) [v2]

_Added events_
* Removed MRI/Neuroimaging/sample forms from six month visits

### 2024-06-28

_Added instruments_
* MRI forms

### 2023-11-06

_Added instrument_
* Medical History Update

### 2023-10-12

_Removed fields_
* prelp_physical_weight
* prelp_physical_height

_Updated fields_
* local_csf_total_protein to mg/dL

### 2023-08-22

_Added fields_
* visit_date to Visit Status
* visit_end_date to Visit Status
* med_covid19 to Medical History
* med_covid19_hospitalized to Medical History
* psy_pd_any to DSM-5 Diagnosis
* psy_pd_onset_age to DSM-5 Diagnosis
* psy_pd_source to DSM-5 Diagnosis

### 2023-07-20

_Added field_
* visit_status for missing visits

### 2022-07-01

_Added instruments_
* Global Assessment of Functioning (GAF-M)
* [SIPS 5] Schizotypal Personality Disorder Criteria
* [SIPS 5] Summary of SIPS Syndrome Criteria
* DSM-5 Diagnosis
* [SIPS 5] Family History Of Mental Illness

### 2022-05-26
* Added followup prompt and notes to relevant sections
* Added followup items to CSSRS-A

_Added fields_
* prelp_blood_pt
* prelp_blood_ptt

_Removed field_
* prelp_blood_pt_ptt

_Relabled fields_
* prelp_blood_pt_inr_ordered
* prelp_blood_pt_inr_reason
* prelp_blood_pt_inr

### 2022-03-16
_Added fields_
* local_paired_oligoclonal_bands
* local_paired_oligoclonal_bands_num

### 2022-02-04
_Added fields_
* local_blood_oligoclonal_bands
* local_blood_oligoclonal_bands_num
* local_csf_oligoclonal_bands
* local_csf_oligoclonal_bands_num 

_Removed fields_
* local_blood_oligoclonal
* local_csf_oligoclonal

_Updated fields_
* local_csf_wbcl_count to cells/µl
* local_csf_rbc_count to cells/µl
* local_csf_albumin to mg/dL

### 2021-12-10
* Removed NetSCID tracking instrument

### 2021-10-08
* Added "Declined to participate after enrollment" to study_status
* Added "UR, Unable to rate" to the missing data codes

### 2021-09-24
* Added "Excluded after enrollment" to study_status

### 2021-07-23
* Added date of enrollment to ID Administration

## Medications

Medications are entered and coded using RxNorm nomenclature.

### RxNorm
> RxNorm provides normalized names for clinical drugs and links its names to many of the drug vocabularies commonly used in pharmacy management and drug interaction software, including those of First Databank, Micromedex, Multum, and Gold Standard Drug Database. By providing links between these vocabularies, RxNorm can mediate messages between systems not using the same software and vocabulary.
> * https://www.nlm.nih.gov/research/umls/rxnorm/index.html

### The Anatomical Therapeutic Chemical (ATC) Classification
> The Anatomical Therapeutic Chemical (ATC) classification, a system developed by the World Health Organization (WHO) Collaborating Centre for Drug Statistics Methodology, is recommended for worldwide use to compile drug utilization statistics.
> * http://www.whocc.no/atc_ddd_index/

RxNorm medications are represented only once however WHO-ATC codes can have multiple codes for the same RXNORM medications, depending on the anatomical system or therapeutic domain in which it is used.

As a consequence there may be multiple ATC mappings for a given medication. Here we have used only the first mapping from ATC. It is recommended to look at the medication itself before analyzing just the levels of ATC.
