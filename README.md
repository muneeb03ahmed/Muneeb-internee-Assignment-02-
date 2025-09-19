# Internee's Assignment 02 – Cloud Security Audit with ScoutSuite

This repo contains the security audit report for **GCP Project: muneeb-project-80482** using [ScoutSuite](https://github.com/nccgroup/ScoutSuite).

## Files
- `report.html` → Main ScoutSuite HTML report
- `results.js` → Full scan results (JSON)
- `exceptions.js` → Exceptions
- `errors.json` → Errors and skipped services

## Steps Performed
1. Configured Google Cloud SDK with project and billing
2. Installed and authenticated ScoutSuite
3. Ran ScoutSuite scan:
   ```bash
   scout gcp --user-account --project-id muneeb-project-80482 --report-dir ~/scout-report --no-browser
