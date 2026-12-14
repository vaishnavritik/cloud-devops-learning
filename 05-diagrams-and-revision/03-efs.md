# Amazon EFS — cross-AZ shared storage

## 1. Architecture from our chat

```mermaid
flowchart TB
 subgraph VPC[Default VPC - Mumbai]
 subgraph AZ1[ap-south-1a]
 A[EC2-01 - /mnt/efs] -->|NFS over TLS| M1[Mount target]
 end
 subgraph AZ2[ap-south-1b]
 B[EC2-02 - /mnt/efs] -->|NFS over TLS| M2[Mount target]
 end
 subgraph AZ3[ap-south-1c]
 M3[Mount target - no lab client]
 end
 M1 --> E[Regional EFS - shared/demo.txt]
 M2 --> E
 M3 --> E
 end
```

EFS is managed elastic file storage. The Regional filesystem stores data redundantly across AZs; a mount target is a network endpoint, not an independent filesystem copy. Our two EC2 instances connected through their respective AZ endpoints to the same files. Lab settings: General Purpose, Elastic throughput, encryption at rest using AWS-managed EFS KMS key, TLS in transit, temporary backup/lifecycle configuration. No AZ failure or throughput benchmark was performed.

## 2. Network security and encryption

```mermaid
flowchart LR
 C[EC2 client and EC2 security group] -->|TCP 2049| SG[EFS security group - source EC2 SG]
 SG --> T[Mount target]
 T --> P[File system policy]
 P --> X[POSIX identity and permissions]
 X --> F[Shared files]
```

SSH uses TCP 22 from the Mac, NFS uses TCP 2049 between EC2 and EFS. The dedicated EFS group referenced the EC2 group rather than allowing all sources. Security groups control connectivity; file system policy governs supported EFS client authorization and transport conditions; POSIX permissions govern file access. The temporary lab policy allowed mount/write/root access through mount targets and denied insecure transport; production needs least privilege, appropriate IAM authorization/access points and backups. TLS protects data in transit; KMS encryption protects data at rest.

```bash
sudo dnf install -y amazon-efs-utils
sudo mkdir -p /mnt/efs
# Replace EFS_ID with the actual ID before executing:
sudo mount -t efs -o tls EFS_ID:/ /mnt/efs
findmnt /mnt/efs
df -hT /mnt/efs
```

`amazon-efs-utils` provides the EFS mount helper, which manages the encrypted NFS connection. `127.0.0.1:/` in findmnt is the local TLS proxy, not a local disk. `nfs4` and `vers=4.1` identify NFS. Proxy ports changed between mounting sessions. The displayed 8.0E logical capacity is not provisioned or billed storage.

## 3. Shared read/write experiment

```mermaid
sequenceDiagram
 participant A as EC2-01
 participant E as Regional EFS
 participant B as EC2-02
 B->>E: Create shared directory and set ownership
 A->>E: Write first line to demo.txt
 B->>E: Read demo.txt
 B->>E: Append second line
 A->>E: Read both lines
 E-->>A: Both original lines
```

On EC2-02, create shared directory and set owner:

```bash
sudo mkdir -p /mnt/efs/shared
sudo chown ec2-user:ec2-user /mnt/efs/shared
sudo chmod 755 /mnt/efs/shared
```

On EC2-01: `echo 'Hello from EC2-01! This file is stored in Amazon EFS.' > /mnt/efs/shared/demo.txt`.
On EC2-02: `cat /mnt/efs/shared/demo.txt`, then `echo 'Hello from EC2-02! I can also modify this shared file.' >> /mnt/efs/shared/demo.txt`.
On EC2-01: `cat /mnt/efs/shared/demo.txt`.

`>` replaces contents; `>>` appends. Both lines were observed. This proves shared sequential reads/writes across AZs, not simultaneous writer correctness or failure of an AZ.

## 4. Persistent vs temporary mounting (chat diagram)

```mermaid
flowchart TD
 A[EC2 with EFS mounted] --> B{fstab entry configured?}
 B -->|No| C[Reboot]
 C --> D[No automatic mount unless other configuration exists]
 B -->|Yes| E[Reboot]
 E --> F[Systemd reads fstab and network becomes ready]
 F --> G[Mount helper connects over TLS]
 G --> H[EFS automatically mounted if successful]
```

Back up `/etc/fstab` with `sudo cp /etc/fstab /etc/fstab.bak`. Add the configuration entry once on each server (not a shell command):

```fstab
<EFS_ID>:/ /mnt/efs efs _netdev,tls,noresvport,nofail 0 0
```

| Option | Meaning |
|---|---|
| `_netdev` | Network-dependent mount |
| `tls` | Encrypted transport |
| `noresvport` | Nonprivileged source port; enables new source ports on reconnect |
| `nofail` | Boot can proceed if mount fails |
| `0 0` | No dump or local filesystem boot check |

`sudo systemctl daemon-reload` reloads systemd configuration; `sudo findmnt --verify --verbose` checks fstab. Our result was zero parse errors, zero errors, three warnings (unreachable source, unsupported efs kernel type, unknown on-disk filesystem). Generic validation cannot fully interpret the mount helper, so real mounting is the decisive test. Typing the fstab line into Bash produced `No such file or directory`; it did not change fstab.

## 5. Unmount one server without deleting data (chat diagram)

```mermaid
flowchart LR
 A[EC2-01 remains mounted] --> E[EFS shared demo.txt]
 B[EC2-02 unmounted] -. disconnected .-> E
 E --> D[Data still exists]
```

```mermaid
flowchart TD
 A[EC2-02: umount /mnt/efs] --> B[findmnt empty; local directory visible]
 B --> C[EC2-01 remains mounted]
 C --> D[EC2-02: sudo mount /mnt/efs]
 D --> E[findmnt and cat confirm original lines]
```

```bash
cd ~
sudo umount /mnt/efs
findmnt /mnt/efs
ls -lah /mnt/efs
sudo mount /mnt/efs
findmnt /mnt/efs
cat /mnt/efs/shared/demo.txt
```

Observed on EC2-02: empty local directory, successful fstab-based remount, both lines recovered. EC2-01 was left mounted; independent reading during the precise unmounted interval was not separately captured. Unmount disconnects a client, not the server-side data.

## 6. Reboot experiment (chat diagram)

```mermaid
flowchart TD
 A[EC2-01 stays running] --> E[Regional EFS]
 B[EC2-02 sudo reboot] --> C[SSH temporarily refused]
 C --> D[SSH restored - uptime about 2 minutes]
 D --> F[findmnt shows NFS 4.1 without manual mount]
 F --> G[cat shows both original lines]
 E --> G
```

On EC2-02 after reconnecting, without manually mounting:

```bash
hostname
uptime
who -b
findmnt /mnt/efs
df -hT /mnt/efs
cat /mnt/efs/shared/demo.txt
```

Observed boot time 19:11 UTC on Dec 14, uptime two minutes, mount read/write, NFS 4.1, both original lines. This verifies automatic mounting and data persistence on EC2-02; EC2-01 was configured but not reboot-tested. `nofail` means boot success alone does not guarantee mount success. An application requiring the mount should check availability or have explicit systemd mount dependencies to avoid accidentally writing to the local directory.

[Original EFS lab](../04-aws-efs/README.md) · [Persistent mounting](../04-aws-efs/persistent-mounting.md) · [Troubleshooting](../04-aws-efs/troubleshooting.md).
