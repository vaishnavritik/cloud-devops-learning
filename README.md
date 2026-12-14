# Cloud & DevOps Learning

Hands-on AWS and Linux learning portfolio. The storage labs were performed in AWS Mumbai (`ap-south-1`) in December 2026 using Amazon Linux 2023.

| Module | Status |
| --- | --- |
| [Linux fundamentals](01-linux-fundamentals/README.md) | Initial storage exercises completed |
| [Amazon EC2](02-aws-ec2/README.md) | Two-instance lab completed |
| [Amazon EBS](03-aws-ebs/README.md) | Attachment, persistence and snapshot recovery tested |
| [Amazon EFS](04-aws-efs/README.md) | Cross-AZ sharing and automatic mounting tested |
| Resource cleanup | Pending verification |
| Instance Store, FSx, S3, VPC, IAM, ELB/ASG, monitoring, Docker, Terraform, CI/CD, Kubernetes | Planned |

## Projects

- EBS backup and disaster recovery: restore a snapshot, resolve a duplicate filesystem UUID, and verify file integrity.
- Regional EFS: share a filesystem between two EC2 instances in different Availability Zones, using NFS over TLS and persistent mounts.

## Reproduction notes

Commands are grouped by workflow and reconstructed from the practical session; this is not a verbatim shell history. Actual infrastructure IDs, addresses and filesystem UUIDs are omitted. Replace placeholders with values from your own environment. Device names are examples observed in this lab, not guaranteed assignments. Console actions are distinguished from shell commands. Cleanup instructions are proposed, not evidence of deletion.

Never commit private keys, credentials, raw shell history or unreviewed screenshots. Review resources and billing after each lab.
