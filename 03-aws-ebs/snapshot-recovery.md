# EBS snapshot recovery

## AWS console actions

1. Create snapshot `Storage-Lab-Snapshot-01` from the original data volume. For a consistent production snapshot, quiesce writes and unmount when feasible, or use application-aware backup procedures. The exact write-quiescing procedure was not recorded here.
2. Once available, create a new 1 GiB gp3 volume from the snapshot in ap-south-1a.
3. Attach `Storage-Lab-EBS-Restored-01` to EC2-01.

## Linux recovery

The restored filesystem retained the original ext4 UUID. A unique UUID was assigned to the restored copy to avoid ambiguity when both disks were attached. Run filesystem tools only on the verified, unmounted restored device.

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL
sudo blkid
sudo e2fsck -f /dev/nvme2n1
sudo tune2fs -U random /dev/nvme2n1
sudo blkid /dev/nvme2n1
sudo mkdir -p /mnt/ebs-restored
sudo mount -o ro /dev/nvme2n1 /mnt/ebs-restored
```

## Integrity verification

```bash
diff /mnt/ebs-data/lab.txt /mnt/ebs-restored/lab.txt
diff /mnt/ebs-data/logs/created.txt /mnt/ebs-restored/logs/created.txt
diff /mnt/ebs-data/projects/project.txt /mnt/ebs-restored/projects/project.txt
sha256sum /mnt/ebs-data/lab.txt /mnt/ebs-restored/lab.txt
```

Observed: all three comparisons matched, and both `lab.txt` checksums were identical. The filesystem check completed cleanly. The recovered copy was mounted read-only.

## Cleanup and troubleshooting

```bash
cd ~
sudo umount /mnt/ebs-restored
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL
```

Detach the restored volume in the console, then delete it if no longer needed. Refresh the console if attachment state is stale. Linux confirmed the restored disk was gone after detachment; final deletion was not independently confirmed. The original data volume and snapshot were retained at that point. Verify their eventual deletion separately if no longer required. Do not delete unrelated volumes.
