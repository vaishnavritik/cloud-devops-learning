# Linux and EC2

## 1. Compute and SSH architecture

```mermaid
flowchart LR
 M[Mac SSH client] -->|TCP 22| SG[EC2 security group - client IP only]
 subgraph VPC[Default VPC in Mumbai]
 SG --> A[EC2-01 - AZ 1a]
 SG --> B[EC2-02 - AZ 1b]
 A --> R1[8 GiB root gp3]
 A --> D[1 GiB data gp3]
 B --> R2[8 GiB root gp3]
 end
```

Both instances were t3.micro with Amazon Linux 2023. The private key stays on the Mac; SSH proves possession of the key to the server. A security group is a stateful network firewall, not Linux authentication. A VPC is a logical network; AZs are distinct infrastructure locations in a region. Each instance has its own OS and root disk. The separate EBS data volume belongs to EC2-01.

| Command | What it does |
|---|---|
| `chmod 400 ~/Downloads/storage-lab-key.pem` | Restricts private key to owner read access |
| `ssh -i KEY ec2-user@HOST` | Opens remote shell; replace KEY and HOST |
| `hostname` | Confirms which server receives commands |
| `pwd`, `cd ~`, `ls -lah` | Navigate and inspect directories |
| `uptime`, `who -b` | Check running duration and last boot |
| `exit` | Close SSH, not the instance |

Run Git commands on Mac; storage commands on the intended EC2. Check hostname before modifying devices.

## 2. Storage layers

```mermaid
flowchart TD
 B[EBS volume] --> N[NVMe block device]
 N --> F[ext4 filesystem]
 F --> M[/mnt/ebs-data]
 M --> T[Files and directories]
 E[Remote EFS filesystem] -->|NFS| X[/mnt/efs]
 X --> Y[Shared files]
```

A block device exposes bytes in blocks. A filesystem organizes those bytes into files. A mount makes that filesystem accessible at a directory. EFS already provides a remote filesystem: do not format it with mkfs. Mounting can hide underlying local files until unmounted.

| Command | Layer inspected |
|---|---|
| `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL` | Disks, partitions and EBS serials |
| `blkid` | Filesystem type and UUID |
| `findmnt /mnt/efs` | Exact mount and options |
| `df -hT /mnt/efs` | Capacity/type of filesystem containing path |
| `mkdir -p /mnt/efs` | Local directory creation, not storage allocation |
| `mount`, `umount` | Connect/disconnect filesystem from directory tree |

A successful df command alone does not prove EFS is mounted: it can report the parent filesystem. Confirm using findmnt.

## 3. Identity and permissions

```mermaid
flowchart TD
 U[ec2-user UID and GID 1000] --> P[POSIX permission check]
 O[Directory owner and group] --> P
 M[Mode 755] --> P
 P --> W[Owner: read write execute]
 P --> R[Group and others: read execute]
```

Both servers had UID/GID 1000. EFS root was owned by root. Creating a shared directory owned by ec2-user allowed both lab users to write. On directories, read allows listing, execute traversal, and write plus execute creation/deletion of entries, subject to other controls. File permissions are checked separately. Network access does not grant write access.

```bash
id
ls -ld /mnt/efs/shared
sudo chown ec2-user:ec2-user /mnt/efs/shared
sudo chmod 755 /mnt/efs/shared
```

## 4. SSH reboot troubleshooting

```mermaid
flowchart TD
 A[sudo reboot] --> B[SSH disconnects]
 B --> C[Retry may return connection refused]
 C --> D[Check EC2 state, status and public address]
 D --> E{SSH available?}
 E -->|Yes| F[Verify uptime and boot time]
 E -->|No| G[Inspect system logs and SSH service]
 F --> H[Verify mounts and data]
```

Observed: EC2-02 briefly refused port 22, then accepted the same SSH key without changing the security group. Uptime was about two minutes. Likely the service was not ready during boot; the exact service-level cause was not diagnosed. Connection refused differs from timeout (often connectivity/filtering) and permission denied (authentication/authorization). A normal reboot keeps the instance address; stop/start can change an automatically assigned public IPv4.
