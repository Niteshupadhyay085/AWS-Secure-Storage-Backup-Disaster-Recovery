# Disaster Recovery

## 1. Overview

Disaster Recovery (DR) is the process of restoring data availability and services after an unexpected failure or disruption.

This project demonstrates a basic cross-region disaster recovery approach using Amazon S3 Cross-Region Replication.

## 2. Architecture

The solution uses two AWS regions:

| Role | AWS Region |
|---|---|
| Primary Region | Mumbai – ap-south-1 |
| DR Region | Singapore – ap-southeast-1 |

The Mumbai bucket acts as the primary storage location, while the Singapore bucket acts as the replication destination.

## 3. Cross-Region Replication

Cross-Region Replication helps maintain copies of eligible objects in a different AWS region.

### Workflow

1. An object is uploaded to the primary S3 bucket in Mumbai.
2. S3 processes the replication rule.
3. The eligible object is asynchronously replicated.
4. The replicated object becomes available in the Singapore bucket.
5. The destination object can be accessed and verified.

## 4. Recovery Testing

The following activities were performed:

- Uploaded test objects to the primary bucket.
- Verified replication to the destination bucket.
- Checked object availability in the DR bucket.
- Downloaded the relevant file.
- Compared file integrity using SHA-256 hashing.

## 5. Disaster Recovery Considerations

A production-ready DR strategy should also consider:

### Recovery Point Objective (RPO)

RPO defines the maximum acceptable amount of data loss measured in time.

### Recovery Time Objective (RTO)

RTO defines the target time required to restore service after a disruption.

### Additional Considerations

- Monitor replication status.
- Review replication failures.
- Ensure appropriate IAM permissions.
- Protect the destination bucket.
- Regularly test recovery procedures.
- Consider object deletion and replication behavior when designing recovery policies.

## 6. Limitations

This project demonstrates S3 replication and recovery testing. It does not implement a complete application-level disaster recovery solution.

Cross-Region Replication is asynchronous, so the destination bucket might not contain the latest changes immediately.

## 7. Conclusion

The project provided practical experience with cross-region data protection and recovery concepts using Amazon S3 across Mumbai and Singapore regions.