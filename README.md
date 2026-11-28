# AWS Secure Storage, Backup & Disaster Recovery

## Project Overview

This project demonstrates the implementation of a secure and reliable storage solution using Amazon S3, focusing on data protection, version recovery, lifecycle management, and cross-region disaster recovery.

The project uses Amazon S3 in two AWS regions to demonstrate how data can be replicated and recovered in the event of accidental deletion or regional failures.

## Architecture Diagram

![AWS Architecture Diagram](architecture-diagram.png)

### AWS Regions

| Component | AWS Region |
|---|---|
| Primary S3 Bucket | Asia Pacific (Mumbai) – `ap-south-1` |
| DR S3 Bucket | Asia Pacific (Singapore) – `ap-southeast-1` |

## Project Objectives

- Implement secure object storage using Amazon S3.
- Configure IAM users, roles, and permissions.
- Enable S3 bucket versioning for data recovery.
- Configure lifecycle management to transition objects to Standard-IA.
- Implement Cross-Region Replication (CRR).
- Verify replicated data and recovery.
- Perform SHA-256 hash verification to validate data integrity.
- Understand AWS storage management and cost optimization.

## AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon S3 | Object storage |
| AWS IAM | Identity and access management |

## Project Implementation

### 1. S3 Bucket Creation
- Created the primary S3 bucket in the Mumbai region.
- Created the destination S3 bucket in the Singapore region.
- Configured the buckets for the replication workflow.

### 2. IAM and Access Management
- Worked with IAM users and roles.
- Configured permissions required for S3 access.
- Tested role-based access and permissions.

### 3. S3 Versioning
- Enabled bucket versioning.
- Uploaded and modified objects.
- Tested recovery of previous object versions.
- Verified object recovery after deletion testing.

### 4. Lifecycle Management
- Created an S3 Lifecycle rule.
- Configured object transition to S3 Standard-IA.
- Reviewed lifecycle management settings.

### 5. Cross-Region Replication (CRR)
- Configured replication between the Mumbai and Singapore buckets.
- Tested object replication.
- Verified the replicated object in the destination bucket.

### 6. Data Integrity Verification
- Downloaded the original and recovered files.
- Generated SHA-256 hashes using Windows PowerShell.
- Compared both hash values.
- Verified that the file contents were identical.

## Testing and Validation

The following activities were performed:

- S3 version recovery testing.
- Cross-Region Replication testing.
- Lifecycle rule configuration verification.
- Object accessibility verification.

## Project Screenshots

Implementation screenshots are available in the `screenshots/` directory.

The screenshots are organized into the following categories:

- Bucket Creation
- IAM and Access Management
- S3 Security Configuration
- Versioning
- Lifecycle Management
- Cross-Region Replication
- Backup and Recovery Testing
- Integrity Verification

## Challenges and Troubleshooting

During implementation, I worked on troubleshooting:

- IAM role-based access and permission issues.
- S3 object listing permission errors.
- Object version recovery.
- Cross-Region Replication validation.
- File integrity verification.

## Cost Management and Cleanup

- Reviewed AWS resource usage.
- Monitored potential AWS costs.
- Deleted practice resources after completing the implementation.
- Performed cleanup to avoid unnecessary ongoing charges.

## Key Learning Outcomes

Through this hands-on project, I gained practical experience with:

- Amazon S3 storage management.
- IAM users, roles, and permissions.
- S3 versioning and recovery.
- Lifecycle configuration and storage optimization.
- Cross-Region Replication.
- Data integrity verification using SHA-256.
- AWS troubleshooting and resource cleanup.

## Disclaimer

This project was created for educational and hands-on learning purposes. All AWS resources used during the practical implementation were cleaned up after testing.


## Detailed Documentation

Explore the detailed implementation documentation:

1. [Implementation Steps](documentation/implementation-steps.md)
2. [Security Configuration](documentation/security-configuration.md)
3. [Backup and Recovery](documentation/backup-and-recovery.md)
4. [Disaster Recovery](documentation/disaster-recovery.md)
5. [Cost Management and Cleanup](documentation/cost-management-and-cleanup.md)
6. [Learning Outcomes](documentation/learning-outcomes.md)



## Author
# Nitesh Upadhyay

# GitHub: [https://github.com/Niteshupadhyay085]

# LinkedIn: [https://www.linkedin.com/in/nitesh-upadhyay08/]