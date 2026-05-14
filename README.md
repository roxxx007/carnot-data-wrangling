## Engineering Considerations

### Virtual Environment & Dependency Management
A dedicated Python virtual environment was used to isolate project dependencies and ensure reproducibility across environments. 

### Why PySpark for a Small Dataset?
Although the dataset size (~3.5K rows) is small enough for Pandas-based processing, PySpark(In daily practice) was intentionally incorporated to simulate scalable transformation patterns commonly used in production telemetry and agricultural analytics pipelines.

### Data Quality Philosophy
The pipeline prioritizes:
- schema consistency
- validation-first processing
- join integrity checks
- anomaly detection
- operationally realistic assumptions

### Great Expectations was evaluated for automated expectation management. Due to API/version compatibility considerations within the lightweight local setup, core validation logic was implemented directly using Pandas-based validation routines to maintain reproducibility and simplicity.
## 🧾 Data Quality Audit – Key Findings

1. **Inconsistent date formats**  
   Dates were stored in `YYYY-MM-DD`, `DD/MM/YYYY`, and `DD-Mon-YYYY` formats.  
   ➜ All dates were standardized to `YYYY-MM-DD`.

2. **Missing sensor status**  
   137 rows (~4%) had no `sensor_status`.  
   ➜ Filled with `UNKNOWN` to keep the rows and flag the gap.

3. **Sensor status inconsistencies**  
   Values like `ok`, `Error`, `NA` created messy categories.  
   ➜ Normalized to three clear statuses: `OK`, `ERROR`, `UNKNOWN`.

4. **NDVI values out of range**  
   104 readings were outside the valid range of -1 to 1.  
   ➜ Flagged for review – likely sensor or ingestion errors.

5. **Duplicate (parcel_id, date) pairs**  
   Found 8 repeated combinations.  
   ➜ Flagged to avoid double‑counting in analytics.

6. **Referential gaps**  
   - 2 parcels appeared in readings but not in metadata.  
   - 3 parcels were in metadata with no readings at all.  
   ➜ Flagged – likely new parcels not yet activated or sync issues.

7. **Readings before sowing date**  
   499 records had a reading date earlier than the parcel’s sowing date.  
   ➜ Kept the rows but added a `pre_sowing_flag` for downstream checks.

8. **Weather values checked**  
   Temperature and rainfall look plausible – no extreme anomalies found.

## ✅ Overall Verdict
The data is **usable** after the above cleaning and flagging steps. Even a small dataset can hide schema inconsistencies and business‑rule violations – a validation‑first approach is essential before any reporting or modeling.