# Amazon EBS — Backup and disaster recovery

## Objective

Attach a persistent block volume, create data, restore a snapshot and validate recovery without altering the original volume.

```mermaid
flowchart LR
 A[EC2-01] --> B[Original 1 GiB gp3 EBS]
 B --> C[EBS snapshot]
 C --> D[Restored 1 GiB gp3 EBS]
 D --> A
 B --> E[Compare files and SHA-256]
 D --> E
```

## Console configuration

Create a 1 GiB gp3 data volume in ap-south-1a, with 3,000 IOPS and 125 MiB/s throughput. Attach to EC2-01 in the same AZ. The original device appeared as `/dev/nvme1n1` and the restored volume as `/dev/nvme2n1`. Identify each disk by volume serial; never assume the device name. Do not touch the root disk or unrelated volumes.

## Format and mount original volume

**Warning:** formatting destroys existing filesystem data. Only format a verified new empty data volume.

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir -p /mnt/ebs-data
sudo mount /dev/nvme1n1 /mnt/ebs-data
sudo chown ec2-user:ec2-user /mnt/ebs-data
findmnt /mnt/ebs-data
df -hT /mnt/ebs-data
```

Create sample files:

```bash
cd /mnt/ebs-data
mkdir -p logs projects
echo 'Hello AWS! This is my first EBS storage practical.' > lab.txt
date > logs/created.txt
echo 'AWS Cloud and DevOps Learning' > projects/project.txt
```

## Persistent mounting

```bash
sudo blkid /dev/nvme1n1
sudo cp /etc/fstab /etc/fstab.backup
```

Add the following **configuration line** to `/etc/fstab` (not a shell command), replacing the UUID with the actual value:

```fstab
UUID=<DATA_FILESYSTEM_UUID> /mnt/ebs-data ext4 defaults,nofail 0 2
```

```bash
sudo systemctl daemon-reload
cd ~
sudo umount /mnt/ebs-data
sudo mount -a
findmnt /mnt/ebs-data
cat /mnt/ebs-data/lab.txt
```

Remounting was verified. An EBS-specific reboot test was not independently recorded.

## Snapshot and restoration

See [snapshot-recovery.md](snapshot-recovery.md) for the recovery steps and verified results.
