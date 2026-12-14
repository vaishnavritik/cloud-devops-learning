# Persistent EFS mounting

On both servers, back up `/etc/fstab`:

```bash
sudo cp /etc/fstab /etc/fstab.bak
ls -l /etc/fstab*
```

Append the following configuration entry once, substituting the actual EFS ID. This line belongs in `/etc/fstab`, not directly in Bash:

```fstab
<EFS_ID>:/ /mnt/efs efs _netdev,tls,noresvport,nofail 0 0
```

| Option | Meaning |
| --- | --- |
| `_netdev` | Network-dependent mount |
| `tls` | Encrypted transport |
| `noresvport` | Use a nonprivileged source port; permits new source ports on reconnect |
| `nofail` | Boot can continue even if mount fails |
| `0 0` | No dump or boot-time local filesystem check |

```bash
sudo systemctl daemon-reload
sudo findmnt --verify --verbose
cat /etc/fstab
```

Both hosts reported zero parse errors, zero errors and three warnings from generic filesystem validation. See troubleshooting notes.

## Remount test on EC2-02

```bash
cd ~
sudo umount /mnt/efs
findmnt /mnt/efs
ls -lah /mnt/efs
sudo mount /mnt/efs
findmnt /mnt/efs
cat /mnt/efs/shared/demo.txt
```

Observed an empty local directory after unmounting, then successful mounting via fstab and recovery of both lines. EC2-01 was left mounted.

## Reboot test on EC2-02

```bash
sudo reboot
```

Reconnect from Mac using SSH when the server is ready. Do not manually mount before verification.

```bash
hostname
uptime
who -b
findmnt /mnt/efs
df -hT /mnt/efs
cat /mnt/efs/shared/demo.txt
```

Observed uptime of two minutes, NFS 4.1 mounted at `/mnt/efs` in read/write mode and both original file lines. Local proxy port changed between sessions (20088, 20925, 20060). Automatic mounting after reboot was verified on EC2-02. EC2-01 was configured but not reboot-tested in this experiment.
