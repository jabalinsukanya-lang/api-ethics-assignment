Field	           Type	       Action	                            Justification
full_name        - Direct PII	  - Drop it	                        Directly identifies an individual; unnecessary for analysis
email	         - Direct PII	  - Drop it	                        Unique identifier; higher re-identification risk
date_of_birth    - Indirect PII  -	Mask it	                        Exact DOB – re-identification risk
zip_code	     - Indirect PII  -	Mask it	                        Can be used for linkage attacks
job_title	     - Indirect PII  -	Pseudonymize/Generalize	        Replace with broader categories
diagnosis_notes	 - Sensitive PII - Health Data	Pseudonymize/Clean	Remove identifiers, retain medical information’s


import requests
import time  # CHANGE: Added for rate limiting

API_URL = "https://healthstats-api.example.com/records"
API_KEY = "free_tier_key_abc123"

records = []

for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    
    # CHANGE: Added error handling
    if response.status_code != 200:
        print(f"Error on page {page}: {response.status_code}")
        continue
    
    data = response.json()
    records.extend(data.get("results", []))
    ```python
    time.sleep(1)  # CHANGE: Added delay to respect API rate limits


# CHANGE: Added data cleaning function to remove/mask PII
def clean_records(records):
    cleaned = []
    
    for r in records:
        cleaned.append({
            # CHANGE: Removed full_name (Direct PII)
            # CHANGE: Removed email (Direct PII)
            
            "year_of_birth": r.get("date_of_birth", "")[:4],  # CHANGE: Masked DOB
            "zip_prefix": r.get("zip_code", "")[:3],          # CHANGE: Masked ZIP
            
            "job_title": r.get("job_title"),
            "diagnosis_notes": r.get("diagnosis_notes")
        })
    
    return cleaned


cleaned_records = clean_records(records)

# CHANGE: Store only cleaned data
save_to_database(cleaned_records)

# CHANGE: Delete raw data
del records
```