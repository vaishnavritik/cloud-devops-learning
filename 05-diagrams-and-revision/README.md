# AWS storage — visual revision notebook

December 2026 | Mumbai | Amazon Linux 2023

Diagrams recreated from the chat as editable Mermaid (rather than exact screenshots), with explanations and extra revision diagrams. GitHub renders Mermaid in Markdown. Existing lab documents remain unchanged.

| Study guide | Topics |
|---|---|
| [01 — Linux and EC2](01-linux-ec2.md) | SSH, devices, permissions, reboot |
| [02 — EBS and recovery](02-ebs.md) | Block storage, UUIDs, snapshots, integrity |
| [03 — EFS](03-efs.md) | Cross-AZ shared files, security, fstab, boot test |
| [04 — Git and cleanup](04-git-cleanup.md) | Staging, publishing, safe resource removal |
| [05 — Self-test](05-self-test.md) | Interview questions and active recall |

```mermaid
flowchart TD
 Mac[Mac terminal] -->|SSH TCP 22| A[EC2-01]
 A --> R[Root EBS - OS]
 A --> D[Data EBS - ext4]
 D --> S[EBS snapshot]
 A -->|NFS over TLS| E[Regional EFS]
 B[EC2-02 in another AZ] -->|NFS over TLS| E
 Mac -->|git push| G[GitHub documentation]
```

EC2 is compute, EBS is block storage, EFS is a network filesystem, snapshots are recovery points, and Git is version control. They are complementary rather than interchangeable.

**Study method:** explain each diagram from memory, predict the output of each command, then compare with observed results. Use the self-test to identify weak areas.

**Evidence:** EBS remount and selected-file recovery, EFS sequential shared reads/writes, EFS fstab remount and EC2-02 reboot were verified. EBS reboot persistence, concurrent EFS writes, AZ failure and final cleanup were not tested or confirmed. Resource IDs and addresses are masked. Device names are examples; inspect your own environment. Commands are reconstructed, not a full transcript.

Original labs: [Linux](../01-linux-fundamentals/README.md) · [EC2](../02-aws-ec2/README.md) · [EBS](../03-aws-ebs/README.md) · [EFS](../04-aws-efs/README.md).
