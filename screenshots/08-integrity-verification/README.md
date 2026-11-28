# Data Integrity Verification

## Objective
To verify that the recovered file contains the same data as the original file.

## Test Procedure
1. Created an original text file.
2. Uploaded the file to the primary S3 bucket.
3. Performed the recovery/replication test.
4. Downloaded the recovered file.
5. Compared both files using SHA-256 hashing.

## Result
The SHA-256 hash values of the original and recovered files matched, confirming that the file contents remained identical during the tested recovery process.

## Files
- `original-file.txt` – AWS-Original test file.
- `recovered-file.txt` – AWS Disaster Recovered test file.