# Compliance

HYGEIA maps its detection capabilities to regulatory frameworks and reports coverage per run. The compliance report tells you exactly which identifier classes were addressed and which were not present or not covered in your specific dataset.

---

## HIPAA Safe Harbor (45 CFR 164.514(b)(2))

Flag: `--compliance hipaa`

HIPAA defines 18 categories of protected health information (PHI) identifiers that must be removed for Safe Harbor de-identification:

| # | Identifier | HYGEIA Method |
|---|-----------|---------------|
| 1 | Names | Column-name detection (first_name, last_name, patient_name) |
| 2 | Geographic data below state | Column-name detection (address, city, zip, street) |
| 3 | Dates except year | Configurable date generalization |
| 4 | Phone numbers | Regex pattern (US + international) |
| 5 | Fax numbers | Column-name detection (fax, fax_number) |
| 6 | Email addresses | Regex pattern (RFC 5322) |
| 7 | Social Security numbers | Regex pattern (3-2-4 with invalid prefix exclusion) |
| 8 | Medical record numbers | Column-name detection (mrn, medical_record) |
| 9 | Health plan beneficiary numbers | Column-name detection (beneficiary, health_plan) |
| 10 | Account numbers | Column-name detection (account_number) |
| 11 | Certificate/license numbers | Column-name detection (license_number, certificate) |
| 12 | Vehicle identifiers | Column-name detection (vin, vehicle_id, plate) |
| 13 | Device identifiers | Regex (MAC, IMEI) + column-name detection |
| 14 | Web URLs | Table-level deletion (browsing history tables) |
| 15 | IP addresses | Regex pattern (IPv4 + IPv6) |
| 16 | Biometric identifiers | Table-level deletion (face data tables) |
| 17 | Photographs | EXIF stripping (metadata removal) |
| 18 | Unique codes | Column-name detection (unique_id, identifier) |

### HIPAA Extra Columns

When `--compliance hipaa` is active, HYGEIA extends its sensitive column list with:

`patient_id`, `mrn`, `medical_record`, `health_plan`, `beneficiary`, `fax`, `fax_number`, `vin`, `vehicle_id`, `license_plate`, `plate_number`, `certificate_number`, `license_number`, `dob`, `date_of_birth`, `birth_date`, `admission_date`, `discharge_date`, `death_date`

---

## GDPR Article 4/9

Flag: `--compliance gdpr`

GDPR special category data includes racial/ethnic origin, political opinions, religious beliefs, trade union membership, genetic data, biometric data, health data, and sexual orientation.

### GDPR Extra Columns

`race`, `ethnicity`, `ethnic_origin`, `religion`, `religious_belief`, `political_opinion`, `political_party`, `trade_union`, `union_membership`, `genetic_data`, `genetic_info`, `biometric_data`, `biometric_id`, `health_data`, `health_status`, `medical_condition`, `diagnosis`, `sexual_orientation`, `gender_identity`, `national_id`, `passport_number`, `tax_id`, `tax_number`, `iban`, `bank_account`

### GDPR Extra Tables

`health_records`, `medical_history`, `biometric_records`, `genetic_records`

---

## CCPA

Flag: `--compliance ccpa`

CCPA's definition of personal information explicitly includes browsing history, search history, geolocation data, and commercial information (purchase records).

### CCPA Extra Columns

`purchase_history`, `purchase_amount`, `transaction_id`, `order_id`, `product_viewed`, `search_query`, `browsing_history`, `geolocation`, `geo_lat`, `geo_lng`, `employer`, `job_title`, `salary`, `income`, `education`, `school`, `degree`

### CCPA Extra Tables

`purchase_history`, `transactions`, `orders`, `browsing_history`, `search_queries`, `geolocation`, `location_history`

---

## Combined Mode

Flag: `--compliance all`

Applies the union of all frameworks -- the most aggressive sanitization profile available. All extra columns from HIPAA + GDPR + CCPA are merged. All extra tables from all frameworks are merged.

---

## Coverage Report

Every compliance run generates a coverage report showing:

- Which identifier categories were detected and addressed
- Which categories had no data present in the input
- Which categories have coverage gaps
- Total actions taken per category

```
HIPAA Safe Harbor Coverage:
  [COVERED]  Names: 47 values redacted
  [COVERED]  Phone numbers: 12 matches found and redacted
  [COVERED]  Email addresses: 8 matches found and redacted
  [COVERED]  SSN: 2 matches found and redacted
  [NO DATA]  Fax numbers: no fax columns found
  [NO DATA]  Vehicle identifiers: no VIN columns found
  [COVERED]  IP addresses: 31 matches found and redacted
  ...
```

Coverage is **evidence-based and fail-closed**: an identifier is marked `covered` only when the run produced positive evidence for it — a redacted column, a nuked table, or a regex hit. Absence of evidence is reported as a `gap`, never silently treated as removed. Every report also carries a `limitations` list spelling out what a framework calls for but HYGEIA does not fully do — for example, HIPAA date-generalization and ZIP-truncation are applied to date/ZIP *columns* by name, not to free-text dates elsewhere, and GDPR/CCPA special-category detection is column-name-based, so special-category data in a free-text notes or message column is reported as an explicit gap. The named framework (`HIPAA Safe Harbor`, …) is only a label; `identifiers_covered`, `gaps`, and `limitations` are the honest, per-dataset account of what was actually delivered.

---

## Programmatic Usage

```python
from pathlib import Path
from hygeia.sqlite_sanitizer import sanitize_database_generic
from hygeia.compliance import get_compliance_profile, generate_compliance_report

# Get compliance profile
profile = get_compliance_profile("hipaa")

# Sanitize with compliance-extended detection
result = sanitize_database_generic(
    Path("patient_records.db"),
    extra_columns=profile.extra_sensitive_columns,
    extra_tables=profile.extra_pii_tables,
)

# Generate coverage report
report = generate_compliance_report("hipaa", [result], verification_passed=True)
```
