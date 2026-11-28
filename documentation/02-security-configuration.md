# Security Configuration

## 1. Overview

Security is an important part of the AWS storage and disaster recovery solution.

This section documents the identity and access management concepts and S3 security controls used during the project.

## 2. IAM – Identity and Access Management

AWS IAM was used to manage access to AWS resources.

### IAM Users

IAM users represent identities that can access AWS resources based on their assigned permissions.

### IAM Roles

IAM roles provide temporary credentials to authorized identities or AWS services.

During the practical implementation, role-based access was tested to understand how permissions control access to S3 resources.

### IAM Policies

IAM policies define which actions are allowed or denied on AWS resources.

Examples of S3 permissions include:

- s3:ListBucket
- s3:GetObject
- s3:PutObject
- s3:DeleteObject

Permissions should follow the principle of least privilege.

## 3. S3 Security Controls

The following security controls are relevant to the project:

### Block Public Access

S3 Block Public Access helps prevent unintended public access to buckets and objects.

### Server-Side Encryption

Server-side encryption protects stored objects at rest.

Amazon S3 supports encryption options such as SSE-S3 and SSE-KMS.

### Bucket Policies

Bucket policies are resource-based policies used to control access to an S3 bucket.

### HTTPS-Only Access

A bucket policy can enforce secure transport by denying requests that do not use HTTPS.

## 4. IAM Permission Troubleshooting

During implementation, an access issue was encountered while listing objects in an S3 bucket.

The error indicated insufficient permission for:

`s3:ListBucket`

### Troubleshooting Approach

1. Identify the IAM identity or role currently being used.
2. Review the attached IAM policies.
3. Check the bucket policy.
4. Verify whether the required S3 permissions are allowed.
5. Refresh the S3 console and test access again.

### Learning

An IAM identity may have permission to access AWS services but still lack permission to perform specific operations on individual resources.

## 5. Security Best Practices

- Follow the principle of least privilege.
- Avoid unnecessary public bucket access.
- Use encryption for stored data.
- Enforce HTTPS for secure data transfer.
- Review IAM policies regularly.
- Never share AWS access keys or secret keys.
- Avoid using the AWS root account for routine administrative tasks.

## 6. Conclusion

This project provided practical exposure to IAM users, roles, policies, permission management and S3 security concepts.

These configurations help improve the security of cloud storage environments.