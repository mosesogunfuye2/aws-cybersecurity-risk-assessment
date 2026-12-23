# AWS Resource Inventory

## 1. Purpose

This document identifies the AWS services and security configurations considered within the cybersecurity risk assessment.

The inventory establishes the technology environment that will be evaluated for potential security risks.

## 2. AWS Services in Scope

| AWS Service | Security Area | Assessment Focus |
|---|---|---|
| IAM | Identity & Access Management | User permissions, MFA, least privilege |
| VPC | Network Security | Network segmentation, security groups, access |
| EC2 | Compute Security | Instance configuration, access, patching |
| S3 | Data Protection | Bucket access, encryption, public exposure |
| CloudTrail | Logging & Monitoring | API activity and audit logging |
| CloudWatch | Monitoring | Security monitoring and alerting |
| AWS Backup | Backup & Recovery | Backup configuration and recovery |
| KMS | Data Protection | Encryption key management |

## 3. Assessment Considerations

The assessment will consider whether:

- IAM users and roles follow least-privilege principles.
- Multi-factor authentication (MFA) is appropriately configured.
- Network access is restricted to necessary services and ports.
- Security groups avoid unnecessary inbound exposure.
- S3 resources are protected from unintended public access.
- Sensitive data is encrypted.
- CloudTrail logging is enabled and appropriately protected.
- Monitoring and alerting are configured for security-relevant activity.
- Backups are configured and protected against accidental deletion.
- Encryption keys are appropriately managed.

## 4. Inventory Status

This inventory represents the AWS services included in the scope of the portfolio assessment.

Actual configuration findings will be documented separately in the risk register and supporting evidence.

## 5. Important Note

This portfolio assessment does not claim that every listed AWS service is currently deployed in a production environment.

The services represent the AWS security areas selected for assessment and demonstration purposes.
