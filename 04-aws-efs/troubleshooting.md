# Troubleshooting notes

| Symptom | Explanation / resolution |
| --- | --- |
| Dedicated EFS security group missing initially | Created a group in the same VPC allowing inbound TCP 2049 from the EC2 group |
| EFS mount reports localhost | Local TLS proxy used by the EFS mount helper; not a separate local filesystem |
| Cannot write to EFS root as ec2-user | Created a shared directory with appropriate ownership and permissions |
| `findmnt --verify` warns unreachable source, unsupported efs type and unknown on-disk filesystem | Generic validation cannot fully interpret the EFS mount-helper source/type; actual fstab remount and reboot tests succeeded |
| `-bash: ... No such file or directory` after typing fstab entry | Configuration entry was mistakenly executed as a command; no configuration change resulted |
| SSH connection refused during reboot | Later retry succeeded after boot; no key or security group change was necessary |

For real failures, inspect mount helper logs, systemd mount unit status, mount target readiness, VPC DNS and NFS security group rules. Do not disable TLS or broadly open inbound access merely to troubleshoot.
