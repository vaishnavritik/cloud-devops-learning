# Amazon EC2 lab

## Configuration (AWS console)

| Setting | Value |
| --- | --- |
| Region | ap-south-1 (Mumbai) |
| Names | Storage-Lab-EC2-01 and Storage-Lab-EC2-02 |
| AZs | ap-south-1a and ap-south-1b respectively |
| AMI | Amazon Linux 2023 x86_64 |
| Instance type | t3.micro |
| Root storage | 8 GiB encrypted gp3, delete on termination enabled |
| Network | Same default VPC, different AZ subnets |
| SSH security group | TCP 22 restricted to client public IP /32 |
| Key pair | storage-lab-key (private key not included) |

## SSH from Mac

```bash
chmod 400 ~/Downloads/storage-lab-key.pem
ssh -i ~/Downloads/storage-lab-key.pem ec2-user@<EC2_PUBLIC_DNS>
```

Replace the placeholder before executing. Keep separate terminal tabs for the two servers.

On EC2:

```bash
hostname
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL
uptime
who -b
```

The root filesystem was XFS on an NVMe partition. A separate ext4 EBS data volume was attached to EC2-01.

## Reboot troubleshooting

During EC2-02 reboot, SSH temporarily returned `Connection refused`. A later retry succeeded. Uptime and boot time confirmed the restart. This was consistent with SSH not yet accepting connections during boot; no service failure was independently diagnosed. Check instance state, status checks and public address before changing security groups or keys. A normal reboot differs from stop/start, which can change an automatically assigned public IPv4 address.

Closing an SSH session does not stop an instance. Running instances and other resources can incur charges.
