# Active recall and interview revision

## Storage comparison

| Property | EBS gp3 | Regional EFS | EBS snapshot |
|---|---|---|---|
| Interface | Block device | NFS filesystem | Backup/recovery resource |
| Scope | Single AZ volume | Regional filesystem | Regional backup, can restore to a volume in a chosen AZ |
| Shared access | Normally one EC2 for gp3 | Many clients | Not directly mounted |
| Format with mkfs? | New empty disk only | No | No; restore volume first |
| Example | Database disk | Shared application assets | Recover deleted/corrupted disk data |
| Persistence | Independent of reboot; deletion policy matters | Independent of client reboot | Retained until deleted |

## Questions (answer before expanding)

<details><summary>1. Why did we create two EC2 instances in different AZs?</summary>

To demonstrate Regional EFS access from distinct AZs via separate mount targets. This was not an AZ outage test.
</details>
<details><summary>2. Why can we attach EBS but still not see files?</summary>

Attachment exposes a block device. A filesystem must exist and be mounted to a directory. Only format a verified new empty disk; formatting a used disk destroys data.
</details>
<details><summary>3. Why use UUID in fstab rather than a device name?</summary>

Device names can change. A filesystem UUID is normally stable, but clones may inherit it, so assign the restored copy a unique UUID before UUID-based mounting.
</details>
<details><summary>4. Why check with diff and SHA-256?</summary>

Both provide evidence that selected restored file contents match originals. They do not prove every volume block or recovery SLA.
</details>
<details><summary>5. Why does EFS not need mkfs?</summary>

It exposes a managed filesystem over NFS rather than a raw disk.
</details>
<details><summary>6. What is a mount target?</summary>

A network endpoint in the VPC that clients use to reach the same EFS filesystem. It is not a separate copy of the data.
</details>
<details><summary>7. What are TCP 22 and 2049 used for?</summary>

SSH and NFS respectively. The lab restricted SSH to the client IP and NFS to the EC2 security group.
</details>
<details><summary>8. Why did EFS show 127.0.0.1?</summary>

The EFS helper established a local TLS proxy. Linux NFS communicates through it to the remote endpoint; it is not a local data disk.
</details>
<details><summary>9. Why did chmod/chown matter if NFS was connected?</summary>

Network reachability is different from filesystem permissions. Both clients had matching UID/GID; the shared directory owner was allowed to write.
</details>
<details><summary>10. Why did generic findmnt validation warn about efs?</summary>

The source and type are interpreted by the EFS helper rather than a native local device. Actual remount and boot verification succeeded. Investigate real mount failures rather than ignoring all warnings.
</details>
<details><summary>11. How do you prove automatic mounting after reboot?</summary>

Check hostname, uptime and boot time, then findmnt and the original file without executing mount manually. Boot success alone is insufficient because nofail allows boot without storage.
</details>
<details><summary>12. What happens to EFS if one EC2 unmounts or terminates?</summary>

That client disconnects. The filesystem and data persist independently, unless the EFS resource itself is deleted.
</details>
<details><summary>13. Why was the first Git commit empty?</summary>

Files were untracked and not staged. git add populated the index; git commit saved that staged snapshot; git push published it.
</details>
<details><summary>14. Is deleting EC2 enough to stop all charges?</summary>

No. Check EBS, snapshots, EFS and other resources independently. Root volume deletion depends on configuration.
</details>

## Explain the project in an interview

I configured Amazon Linux EC2 instances in two AZs and attached a separate gp3 EBS disk. I formatted and mounted the verified empty disk, created test data, configured fstab, then restored an EBS snapshot and resolved a duplicate ext4 UUID. I validated three recovered files and SHA-256 for the main sample file. I also configured Regional EFS with mount targets and restricted NFS access, used TLS, tested shared read/write across instances and verified automatic EFS mounting after reboot on the second server. I documented commands, observed results and troubleshooting in GitHub.

This is a lab, not a claim of production-scale disaster recovery, simultaneous writes, performance benchmarking or AZ failover.

## Practice without AWS charges

Draw the architecture from memory; describe the difference between attach, format, mount, detach and delete; write an fstab example; explain how to diagnose a failed mount; describe Git staging versus commits. Use existing documentation instead of recreating billable infrastructure just for revision.
