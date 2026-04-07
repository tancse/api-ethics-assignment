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



