# Implementation Steps

## 1. Project Overview

This document describes the step-by-step implementation of an AWS Secure Storage, Backup and Disaster Recovery solution using Amazon S3 across two AWS regions.

## 2. AWS Regions

| Component | Region |
|---|---|
| Primary Bucket | Asia Pacific (Mumbai) – ap-south-1 |
| Destination / DR Bucket | Asia Pacific (Singapore) – ap-southeast-1 |

## 3. Implementation Process

### Step 1: Create S3 Buckets

- Open the Amazon S3 console.
- Create the primary S3 bucket in the Mumbai region.
- Create the destination S3 bucket in the Singapore region.
- Configure the required bucket settings.
- Verify that both buckets are available.

### Step 2: Configure IAM Access

- Review IAM users and roles.
- Configure the required permissions for S3 operations.
- Configure the permissions needed for replication.
- Test access using the appropriate IAM identity or assumed role.

### Step 3: Enable S3 Versioning

- Open the primary S3 bucket.
- Navigate to the Properties section.
- Enable bucket versioning.
- Upload a test object.
- Modify the object and upload another version.
- Verify that multiple versions are available.

### Step 4: Test Object Recovery

- Open the object versions section.
- Identify the previous version.
- Restore the required version.
- Verify that the recovered object is accessible.

### Step 5: Configure Lifecycle Management

- Navigate to the Management section of the S3 bucket.
- Create a lifecycle rule.
- Configure the transition of eligible objects from S3 Standard to S3 Standard-IA.
- Review the lifecycle rule configuration.

### Step 6: Configure Cross-Region Replication

- Ensure versioning is enabled on both buckets.
- Create a replication rule in the primary bucket.
- Select the destination bucket in the Singapore region.
- Configure the required IAM replication role.
- Save the replication rule.

### Step 7: Test Cross-Region Replication

- Upload a test object to the primary bucket.
- Wait for replication to complete.
- Open the destination bucket.
- Verify that the replicated object is available.

### Step 8: Verify Data Integrity

- Download the original test file.
- Download the corresponding recovered or replicated file.
- Generate SHA-256 hashes using Windows PowerShell.
- Compare both hash values.
- Verify that the hashes match.

## 4. Implementation Validation

The following activities were used to validate the solution:

- S3 bucket accessibility.
- Versioning configuration.
- Previous object version recovery.
- Lifecycle rule configuration.
- Cross-Region Replication testing.
- Destination object verification.
- SHA-256 hash comparison.

## 5. Final Result

Successfully completed hands-on testing of S3 storage management, object version recovery, lifecycle configuration, cross-region replication and file integrity verification.

All practice resources were deleted after testing to avoid unnecessary AWS charges.