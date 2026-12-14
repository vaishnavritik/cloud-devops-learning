# Git, GitHub and safe cleanup

## 1. Git workflow (chat diagram)

```mermaid
flowchart TD
 W[Working directory - Markdown files] -->|git add| S[Staging area]
 S -->|git commit| L[Local repository]
 L -->|git push| R[GitHub origin/main]
 R -->|git pull --ff-only| L
```

The first commit failed because the staging area was empty. `git add .` staged the files; review with `git diff --cached`; the next commit succeeded (10 files, 417 insertions). The first push set upstream tracking with `git push -u origin main`. A clean working tree means there are no pending local changes, not necessarily that everything has been pushed.

| Command | Meaning |
|---|---|
| `git status` | Inspect staged/unstaged/untracked files and branch state |
| `git add .` | Stage changes under the current directory |
| `git diff --cached` | Review staged changes |
| `git commit -m "message"` | Create local snapshot |
| `git remote -v` | Inspect fetch/push URLs |
| `git push` | Publish local commits to tracked remote |
| `git pull --ff-only` | Fetch and update only if fast-forward possible |

## 2. AWS cleanup dependency diagram

```mermaid
flowchart TD
 A[Preserve needed data and verify resource IDs] --> B[Remove only EFS entry from fstab on both hosts]
 B --> C[Unmount EFS on both hosts]
 C --> D[Delete EFS and confirm mount targets removed]
 D --> E[Delete dedicated EFS security group]
 C --> F[Terminate EC2-02 if no longer needed]
 F --> G[Confirm root EBS deletion]
 A --> H[Review EC2-01, original EBS and snapshot]
 E --> I[Review remaining billable resources]
 G --> I
 H --> I
```

Deleting a filesystem destroys data; unmounting does not. Before deletion copy out needed data. Remove the correct fstab entry and keep unrelated root, EFI and EBS entries. If unmount fails with target busy, identify the process and safely stop it; avoid forced unmount by default. A security group cannot be removed while referenced by mount targets. Root EBS deletion depends on delete-on-termination configuration. Other EBS volumes and snapshots may remain billable. Closing SSH does not stop EC2; stopping EC2 can still leave storage charges.

See [cleanup commands](../04-aws-efs/cleanup.md). Final cleanup is pending verification. Do not modify unrelated resources. Do not push keys, credentials, unreviewed screenshots, raw terminal history or real infrastructure identifiers. Review staged changes even with .gitignore.
