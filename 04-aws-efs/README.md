# Amazon EFS — Cross-AZ shared storage

## Objective

Mount one Regional EFS filesystem on two EC2 instances in different AZs, verify shared read/write access, and demonstrate automatic mounting after a reboot.

```mermaid
flowchart TB
 subgraph VPC[Default VPC — Mumbai]
  subgraph AZ1[ap-south-1a]
   A[EC2-01] -->|NFS over TLS| M1[EFS mount target]
  end
  subgraph AZ2[ap-south-1b]
   B[EC2-02] -->|NFS over TLS| M2[EFS mount target]
  end
  M1 --> E[Regional EFS]
  M2 --> E
  M3[Mount target in ap-south-1c] --> E
 end
```

## AWS console configuration

| Setting | Value |
| --- | --- |
| Name | Storage-Lab-EFS-01 |
| Type | Regional |
| Performance mode | General Purpose |
| Throughput | Elastic |
| Encryption at rest | Enabled, AWS-managed EFS KMS key |
| Encryption in transit | TLS via EFS mount helper |
| Mount targets | ap-south-1a, 1b, 1c |
| Backup and lifecycle | Disabled/not configured for temporary lab |
| Dedicated EFS security group | TCP 2049 inbound from EC2 security group |

The file system policy allowed mount, write and root access via mount targets and denied insecure transport. This was a temporary lab policy, not a recommended unrestricted production policy. Production deployments should apply least privilege, appropriate IAM authorization/access points, backups and POSIX permissions.

## Install and mount (both servers)

```bash
sudo dnf install -y amazon-efs-utils
sudo mkdir -p /mnt/efs
sudo mount -t efs -o tls <EFS_ID>:/ /mnt/efs
findmnt /mnt/efs
df -hT /mnt/efs
id
```

Replace `<EFS_ID>` with your actual file system ID. The mount helper sets up the encrypted connection; Linux reports NFS 4.1 and may display `127.0.0.1:/` due to the local TLS proxy. The reported 8.0E capacity is not allocated storage or actual usage.

## Shared read/write experiment

On EC2-02:

```bash
sudo mkdir -p /mnt/efs/shared
sudo chown ec2-user:ec2-user /mnt/efs/shared
sudo chmod 755 /mnt/efs/shared
```

On EC2-01:

```bash
echo 'Hello from EC2-01! This file is stored in Amazon EFS.' > /mnt/efs/shared/demo.txt
```

On EC2-02:

```bash
cat /mnt/efs/shared/demo.txt
echo 'Hello from EC2-02! I can also modify this shared file.' >> /mnt/efs/shared/demo.txt
```

On EC2-01:

```bash
cat /mnt/efs/shared/demo.txt
```

Observed both lines on both servers during the lab. This verifies sequential cross-AZ read/write access, not concurrent write locking or failure recovery of an entire AZ.

## Further steps

- [Persistent mounting and reboot verification](persistent-mounting.md)
- [Troubleshooting](troubleshooting.md)
- [Resource cleanup](cleanup.md)
