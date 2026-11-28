# Backup and Recovery

## 1. Overview

Data protection and recovery are important requirements for cloud storage systems.

This project demonstrates data recovery using Amazon S3 Versioning and Cross-Region Replication.

## 2. S3 Versioning

Amazon S3 Versioning maintains multiple versions of an object within a bucket.

### Implementation

- Enabled versioning on the primary S3 bucket.
- Uploaded a test file.
- Modified the file and uploaded a new version.
- Verified the availability of previous object versions.

### Benefits

- Helps recover accidentally overwritten objects.
- Helps recover previous versions of files.
- Provides protection against accidental deletion when versioning is enabled.

## 3. Object Recovery Testing

A recovery test was performed to validate the availability of previous object versions.

### Testing Procedure

1. Upload a test file to the primary bucket.
2. Modify the file and upload another version.
3. Open the object versions section.
4. Identify the required previous version.
5. Restore the previous version.
6. Verify that the recovered file is accessible.

### Result

Successfully tested the recovery of a previous S3 object version.

## 4. Cross-Region Replication

Cross-Region Replication (CRR) provides automatic asynchronous replication of eligible objects between S3 buckets in different AWS regions.

### Configuration

| Component | Region |
|---|---|
| Source Bucket | Mumbai – ap-south-1 |
| Destination Bucket | Singapore – ap-southeast-1 |

### Testing Procedure

1. Configure the replication rule.
2. Upload a test object to the source bucket.
3. Allow the replication process to complete.
4. Open the destination bucket.
5. Verify the replicated object.

### Result

Successfully verified the availability of replicated objects in the destination bucket.

## 5. File Integrity Verification

To verify that the original and recovered files contained identical data, SHA-256 hashing was used.

Windows PowerShell command:

```powershell
Get-FileHash .\original-file.txt -Algorithm SHA256
```

For the recovered file:

```powershell
Get-FileHash .\recovered-file.txt -Algorithm SHA256
```

Both hash values were compared.

### Result

The SHA-256 hash values matched, confirming that both files contained identical data.

## 6. Important Notes

- S3 Versioning and Cross-Region Replication are separate data-protection mechanisms.
- CRR is asynchronous and does not guarantee immediate replication.
- Replication does not automatically copy existing objects unless an appropriate replication process, such as S3 Batch Replication, is configured.
- Versioning alone is not a complete backup strategy.
- AWS Backup is a separate service and is not claimed as implemented in this project.

## 7. Conclusion

The project demonstrated practical data recovery, object replication and file integrity verification using Amazon S3.