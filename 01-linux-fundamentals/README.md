# Linux fundamentals

The storage lab used Amazon Linux 2023 on EC2 and a Mac as the SSH client.

| Command | Purpose |
| --- | --- |
| `pwd`, `cd`, `ls -lah` | Navigate and inspect directories |
| `mkdir -p` | Create directories |
| `echo`, `cat` | Write and read test content |
| `sudo` | Run privileged administration commands |
| `id` | Inspect UID and GID |
| `chown`, `chmod` | Manage ownership and permissions |
| `lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,SERIAL` | Identify disks and EBS volume serials |
| `blkid` | Inspect filesystem identifiers |
| `findmnt`, `df -hT` | Inspect mounts and filesystem capacity |
| `mount`, `umount` | Attach/detach a filesystem from the directory tree |
| `diff`, `sha256sum` | Compare recovered data |
| `hostname`, `uptime`, `who -b` | Identify a host and verify reboot |
| `dnf` | Install packages |
| `systemctl daemon-reload` | Reload systemd unit configuration |

## Ownership and permissions

Both EC2 users had UID/GID 1000. The EFS root was owned by root with mode 755. A shared directory was created and assigned to ec2-user. Mode 755 grants owner read/write/execute and group/others read/execute. NFS access depends on numeric identity and POSIX permissions; a security group alone does not grant filesystem write access.

## Persistent mounts

`/etc/fstab` declares filesystems and mount options. Back it up before changes. Use `findmnt --verify --verbose` as a configuration check and a real mount test as confirmation. A mount can hide preexisting local directory contents; unmounting does not delete remote data.
