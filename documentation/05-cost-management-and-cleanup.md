# Cost Management and Resource Cleanup

## 1. Overview

AWS resources may generate charges depending on storage usage, data transfer, requests and configuration.

Cost management was considered throughout the practical implementation to avoid unnecessary expenses.

## 2. Cost Management Practices

The following practices were followed:

- Used AWS resources only for hands-on learning.
- Monitored resource usage during implementation.
- Avoided keeping unnecessary resources running.
- Reviewed storage lifecycle configuration.
- Planned cleanup after completing practical testing.

## 3. S3 Lifecycle Management

An S3 Lifecycle rule was configured to transition eligible objects from S3 Standard to S3 Standard-IA.

### Benefits

- Helps optimize storage costs for infrequently accessed data.
- Automates storage-class transitions.
- Reduces manual storage management.

**Note:** Standard-IA has minimum storage duration and retrieval charges. It is not automatically cheaper for every object.

## 4. AWS Resource Cleanup

After completing the project implementation and testing, the practice resources were deleted.

### Cleanup Activities

- Deleted test objects and S3 bucket contents.
- Deleted the primary and destination S3 buckets.
- Removed temporary IAM roles and policies created specifically for the lab, where applicable.
- Reviewed the AWS environment for remaining practice resources.

## 5. Cost Monitoring Recommendations

For future AWS projects, the following services and features can help:

- AWS Cost Explorer
- AWS Budgets
- AWS Billing Dashboard
- AWS Free Tier usage monitoring

## 6. Conclusion

Resource cleanup is an important part of AWS administration.

This project reinforced the importance of monitoring resource usage and removing unnecessary resources after completing practical exercises.