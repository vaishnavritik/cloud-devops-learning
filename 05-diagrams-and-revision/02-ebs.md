# EBS — block storage and recovery

## 1. Attach, format, mount

```mermaid
flowchart TD
 C[Create gp3 in same AZ] --> A[Attach to EC2]
 A --> L[Identify disk by serial and lsblk]
 L --> Q{Verified new empty data disk?}
 Q -->|No| STOP[Stop and inspect]
 Q -->|Yes| F[mkfs.ext4]
 F --> M[Create directory and mount]
 M --> O[Set ownership]
 O --> V[Verify mount and test files]
```

Original data disk was 1 GiB gp3, configured for 3000 IOPS and 125 MiB/s (not benchmarked). IOPS measures operations per second, throughput bytes per second, latency time per operation. The OS root disk was separate (8 GiB gp3, XFS). EBS is a virtual disk; attaching exposes the device, formatting creates a filesystem, mounting makes files accessible. gp3 normally attaches to one instance in the same AZ.

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL
# Only on a verified NEW EMPTY disk; formatting destroys data.
sudo mkfs.ext4 /dev/nvme1n1
sudo mkdir -p /mnt/ebs-data
sudo mount /dev/nvme1n1 /mnt/ebs-data
sudo chown ec2-user:ec2-user /mnt/ebs-data
findmnt /mnt/ebs-data
df -hT /mnt/ebs-data
```

## 2. Persistent mounting

```mermaid
flowchart TD
 A[blkid finds ext4 UUID] --> B[Back up /etc/fstab]
 B --> C[Add UUID based mount entry]
 C --> D[Reload systemd]
 D --> U[Unmount data filesystem]
 U --> M[mount -a reads fstab]
 M --> V[Verify mount and original file]
 C -.-> R[Future system boot]
```

Configuration example, NOT a terminal command:

```fstab
UUID=<DATA_FILESYSTEM_UUID> /mnt/ebs-data ext4 defaults,nofail 0 2
```

Six fields: source, mount point, type, options, dump flag, fsck pass. UUID persists even if the device name changes; nofail permits boot to continue if mounting fails. Pass 2 marks a non-root filesystem for boot-time checking. `mount -a` attempts eligible fstab entries; `sudo mount /mnt/ebs-data` targets one. Remount through fstab was verified, not EBS reboot persistence.

## 3. Backup and recovery — recreated chat diagram

```mermaid
flowchart LR
 O[Original EBS] -->|Snapshot| S[EBS snapshot]
 S -->|Restore| R[New EBS volume]
 O --> V[Compare files and SHA-256]
 R --> V
 V --> X[Selected data integrity verified]
```

A snapshot is a point-in-time backup of volume data, not a mountable disk. Snapshots are incremental at storage level but restore a complete volume state. Create a new volume in the target instance's AZ and attach it. In production quiesce writes or use application-aware backups; exact quiescing procedure was not recorded in our lab.

## 4. Duplicate UUID recovery

```mermaid
flowchart TD
 S[Snapshot copies ext4 metadata] --> R[Restored disk inherits UUID]
 R --> I[Identify restored disk by volume serial]
 I --> U[Ensure restored disk is unmounted]
 U --> C[e2fsck -f]
 C --> T[tune2fs -U random]
 T --> B[blkid confirms unique UUID]
 B --> M[Mount restored disk read-only]
```

The EBS resource ID and filesystem UUID identify different layers. Cloning duplicates filesystem metadata, so two attached disks may have the same UUID. Changing the restored copy's UUID avoids ambiguous UUID mounts. Do not change the original. These tools are for ext filesystems, not XFS or EFS.

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL
sudo blkid
# Only on the verified, unmounted restored ext4 device:
sudo e2fsck -f /dev/nvme2n1
sudo tune2fs -U random /dev/nvme2n1
sudo blkid /dev/nvme2n1
sudo mkdir -p /mnt/ebs-restored
sudo mount -o ro /dev/nvme2n1 /mnt/ebs-restored
```

## 5. Data integrity

```mermaid
flowchart LR
 A[Original file] --> D[diff]
 B[Restored file] --> D
 A --> H[sha256sum]
 B --> H
 D --> V[Matching contents]
 H --> V
```

```bash
diff /mnt/ebs-data/lab.txt /mnt/ebs-restored/lab.txt
diff /mnt/ebs-data/logs/created.txt /mnt/ebs-restored/logs/created.txt
diff /mnt/ebs-data/projects/project.txt /mnt/ebs-restored/projects/project.txt
sha256sum /mnt/ebs-data/lab.txt /mnt/ebs-restored/lab.txt
```

All three comparisons matched; lab.txt had matching SHA-256 hashes. No diff output with exit status 0 means equal. This validates selected files, not every block. RPO means acceptable data loss; RTO means acceptable recovery time. Neither was measured. Restored disk detachment was observed; final deletion needs confirmation.

[Original EBS practical](../03-aws-ebs/README.md) · [Recovery commands](../03-aws-ebs/snapshot-recovery.md).
