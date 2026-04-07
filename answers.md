# Task 1 answer:

Field : full_name
Type of PII : Direct PII
Action : Drop
Justification : Directly identifies an individual; not needed for analysis in most cases.   

Field : email
Type of PII : Direct PII
Action : Pseudonymize
Justification : Useful for tracking unique users across records, but must not reveal identity (e.g hash the email).

Field : date_of_birth
Type of PII : Indirect PII
Action : Mask
Justification : Can be used for age-based analysis; replace with age or age range (e.g 20–30).

Field : zip_code
Type of PII : Indirect PII
Action : Mask
Justification : Can lead to re-identification when combined with other data.

Field : job_title
Type of PII : Indirect PII
Action : Keep or Mask (in rare cases)
Justification : Generally safe, but rare job titles could identify individuals; group into categories if needed.

Field : diagnosis_notes
Type of PII : Indirect PII (Sensitive)
Action : Mask / Redact
Justification :  May contain personal or sensitive info; remove identifiers and keep only relevant clinical insights.

# Task 2 answer:

1. Excessive Data Collection (Bulk Scraping Without Limits)
    The script loops through 100 pages blindly, which may:
      Violate API rate limits or usage policies
      Over-collect data beyond what is necessary (data minimization principle violation)
      Potentially abuse a free-tier API key
    This is both an ethical issue and a TOS risk.
    To Fix this do:
      Pagination stop condition
      Rate limiting
      Limit to required records only

2. Permanent Storage of Potentially Sensitive Data
   Stores all collected data permanently
   Likely includes PII or sensitive health data
  Violates:
    Data retention policies
    Privacy principles (GDPR-like: purpose limitation, storage limitation)
  To Fix this do:(Before storing)
    Filter out unnecessary fields (PII)
    Anonymize/pseudonymize sensitive data
    Avoid indefinite storage


# CODE:
```
import requests
import time

API_URL = "https://healthstats-api.example.com/records"
API_KEY = "free_tier_key_abc123"

records = []
MAX_RECORDS = 500  # collect only what is needed

for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    
    if response.status_code != 200:
        break

    data = response.json()
    results = data.get("results", [])
    
    if not results:
        break  # stop if no more data
    
    records.extend(results)

    if len(records) >= MAX_RECORDS:
        break  # enforce data minimization

    time.sleep(1)  # respect rate limits

def sanitize_record(record):
    return {
        "age": record.get("age"),  # instead of DOB
        "zip_code": str(record.get("zip_code", ""))[:3],  # masked
        "job_title": record.get("job_title"),
        "diagnosis_summary": redact_sensitive_info(record.get("diagnosis_notes"))
    }

cleaned_records = [sanitize_record(r) for r in records]

# Store only cleaned data
save_to_database(cleaned_records)
```
   
