# Adult Social Care Outcomes Framework (ASCOF) – AWS Ingestion

This repository contains code to ingest **Adult Social Care Outcomes Framework (ASCOF)** measures into an AWS data lake.

ASCOF measures how well care and support services achieve the outcomes that matter most to people, and is used locally and nationally to set priorities, track progress, and support transparency.  [oai_citation:42‡NHS England Digital](https://digital.nhs.uk/data-and-information/publications/statistical/adult-social-care-outcomes-framework-ascof?utm_source=chatgpt.com)

---

## Source dataset

- **Name:** Measures from the Adult Social Care Outcomes Framework (ASCOF)  
- **Owner:** NHS England / DHSC  [oai_citation:43‡NHS England Digital](https://digital.nhs.uk/data-and-information/publications/statistical/adult-social-care-outcomes-framework-ascof?utm_source=chatgpt.com)  
- **Publications:** Annual “Measures from the Adult Social Care Outcomes Framework, England, YYYY–YY”  [oai_citation:44‡NHS England Digital](https://digital.nhs.uk/data-and-information/publications/statistical/adult-social-care-outcomes-framework-ascof/england-2023-24?utm_source=chatgpt.com)  
- **Technical definitions:** ASCOF handbook of definitions  [oai_citation:45‡GOV.UK](https://www.gov.uk/government/publications/adult-social-care-outcomes-framework-handbook-of-definitions?utm_source=chatgpt.com)  
- **Licence:** Usually OGL – check each publication.

---

## Geographic coverage & granularity

- **Coverage:** England  
- **Granularity:**  
  - Local authorities with adult social care responsibilities (CASSRs)  
  - Regions  
  - National  

---

## Time coverage & refresh

- Annual publication, covering each financial year (e.g. 2023–24).  [oai_citation:46‡NHS England Digital](https://digital.nhs.uk/data-and-information/publications/statistical/adult-social-care-outcomes-framework-ascof/england-2023-24?utm_source=chatgpt.com)  

---

## This project’s data model

- **Bronze layer**  
  - Raw CSVs for each ASCOF year and measure.  
  - Stored per publication year.  

- **Silver layer**  
  - `fact_ascof_measures` – one row per LA/measure/year, including:
    - `ascof_year`  
    - `measure_code` (e.g. 1A, 2A(1) etc.)  
    - `geographical_code`, `geographical_description`  
    - `measure_type` (numerator/denominator/outcome)  
    - `measure_value` (percentage/rate)  
    - suppression flags  

---

## Repository contents

- Jupyter notebook(s) to ingest Bronze ASCOF CSVs and transform into a flat Silver fact table (e.g. `ascof_bronze.ipynb`, `ascof_silver.ipynb`).  

---

## How to use

1. Download the ASCOF CSVs from the official publication page.  [oai_citation:47‡NHS England Digital](https://digital.nhs.uk/data-and-information/publications/statistical/adult-social-care-outcomes-framework-ascof?utm_source=chatgpt.com)  
2. Run the Bronze ingestion notebook to push them into S3.  
3. Run the Silver transformation to generate the `fact_ascof_measures` table and register it in Athena/Glue.

---

## Attribution

When using ASCOF data, use the official citation from the publication and follow the Adult Social Care Outcomes Framework guidance and handbook.  [oai_citation:48‡NHS England Digital](https://digital.nhs.uk/data-and-information/publications/statistical/adult-social-care-outcomes-framework-ascof?utm_source=chatgpt.com)
