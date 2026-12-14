# Resource cleanup — pending verification

Deleting EFS permanently removes shared files. Copy out needed data first and verify that no other workloads use the filesystem.

On both EC2 servers, remove only the EFS line from `/etc/fstab`, preserving root, EFI and EBS entries. Use the actual EFS ID in the command below; inspect the file before and after.

```bash
cd ~
sudo cp /etc/fstab /etc/fstab.pre-cleanup
sudo sed -i '\|^<EFS_ID>:/[[:space:]]|d' /etc/fstab
sudo systemctl daemon-reload
cat /etc/fstab
sudo umount /mnt/efs
findmnt /mnt/efs
```

If unmount reports a busy target, identify and stop the relevant process safely before retrying; do not force it by default.

In the AWS console, delete the lab EFS filesystem and verify mount targets are gone. Delete its dedicated security group when no longer referenced. Terminate EC2-02 if no longer needed and confirm root EBS deletion. Retain EC2-01 only if required for the next lab; otherwise consider stopping or terminating it after preserving needed data. Review original EBS volume and snapshot separately. Never modify unrelated resources.

Check EC2, EBS, EFS and billing dashboards for remaining billable resources. Closing SSH does not stop AWS charges. No final cleanup has been verified in the captured session.
