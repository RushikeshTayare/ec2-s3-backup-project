# EC2 to S3 Backup and Restore

A Bash-based backup demo for copying files from an EC2-hosted Linux directory to Amazon S3. The backup script creates a timestamped `.tar.gz` archive and uploads it with AWS CLI. A companion script downloads a selected archive and extracts it to a restore directory.

> **Current implementation:** backup and restore are run from the EC2 instance (or another configured Linux host). A daily cron entry is an optional manual setup. This repository does not contain infrastructure as code or a GitHub Actions deployment/backup workflow.

## Contents

- [What it does](#what-it-does)
- [Architecture](#architecture)
- [Repository layout](#repository-layout)
- [Requirements](#requirements)
- [AWS setup](#aws-setup)
- [Configure and run a backup](#configure-and-run-a-backup)
- [Restore a backup](#restore-a-backup)
- [Schedule backups with cron](#schedule-backups-with-cron)
- [Security and operations](#security-and-operations)
- [Current workflow and scope](#current-workflow-and-scope)
- [Screenshots](#screenshots)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## What it does

- Archives the files in the configured local data directory into a timestamped gzip-compressed tar archive.
- Saves the archive under the configured local backup directory.
- Uploads the archive to the S3 `backups/` prefix using AWS CLI.
- Lists available S3 objects and restores a selected archive into a local `restore/extracted/` directory.
- Includes sample files in `data/` for trying the backup flow.

The restore script extracts files to a separate directory. It does **not** overwrite the original data directory.

## Architecture

### Backup data flow

```mermaid
flowchart LR
  Data[EC2 local data directory] --> Tar[backup-to-s3.sh]
  Tar --> Archive[Timestamped .tar.gz archive]
  Archive --> Local[EC2 local backup directory]
  Archive -->|AWS CLI with EC2 instance role| S3[Private S3 bucket / backups prefix]
  Cron[Optional crontab entry] -. starts script on schedule .-> Tar
```

### Restore data flow

```mermaid
flowchart LR
  S3[S3 backups prefix] -->|aws s3 ls| Select[Choose an object key]
  Select -->|restore-from-s3.sh / aws s3 cp| Download[Local restore/backup.tar.gz]
  Download --> Extract[restore/extracted/]
```

### Object naming

The backup script creates a path similar to:

```text
s3://YOUR_BUCKET/backups/YYYY-MM-DD_HH-MM-SS/backup_YYYY-MM-DD_HH-MM-SS.tar.gz
```

The timestamp comes from the EC2 host's local clock and timezone.

## Repository layout

```text
.
├── scripts/
│   ├── backup-to-s3.sh       # Create and upload a timestamped archive
│   └── restore-from-s3.sh    # Download and extract a selected archive
├── data/                     # Sample files and configured backup source
├── backup/                   # Small demo archives currently tracked in Git
├── Screenshots/              # Screenshot directory
├── *.png                     # EC2, IAM, S3, CLI, website, and backup screenshots
├── .gitignore                # Excludes key and local credential file patterns
├── LICENSE                   # MIT License
└── README.md
```

The scripts currently use absolute paths under `/home/ec2-user/ec2-s3-backup`. If you clone elsewhere or use a different Linux username, edit the paths near the top of both scripts.

## Requirements

- An EC2 Linux instance or another Linux host with Bash, `tar`, and `gzip`
- AWS CLI installed and configured for the target AWS Region
- An S3 bucket that you own
- An IAM role attached to the EC2 instance with the required S3 permissions
- Network access from the instance to the S3 regional endpoint

For EC2, prefer an instance role/instance profile to long-lived AWS access keys. See AWS documentation on [IAM roles for EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-roles-for-amazon-ec2.html) and [S3 IAM permissions](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html).

## AWS setup

1. **Create an S3 bucket** in the intended AWS account and Region. S3 bucket names are globally unique.
2. **Keep the bucket private.** Leave S3 Block Public Access enabled. Consider enabling bucket versioning, default encryption, and a lifecycle/retention policy in the AWS console. These bucket controls are not created or changed by this repository's scripts.
3. **Create an EC2 IAM role** trusted by EC2 and attach it to the instance as an instance profile. Do not put access keys in the scripts or repository.
4. **Grant only the permissions needed** for the bucket and `backups/*` objects:
   - `s3:ListBucket` on the bucket ARN (needed by the restore script to list backups)
   - `s3:GetObject` and `s3:PutObject` on the `backups/*` object ARNs
   - `s3:DeleteObject` is not used by the current scripts and should not be granted unless you add a deletion feature
5. **Restrict EC2 network access.** Limit SSH to a trusted IP range. The backup/restore scripts need outbound access to S3; they do not need an inbound S3 port.

Example permission scope (replace the placeholder with your bucket name; review and adapt the policy to your account):

```text
Bucket resource: arn:aws:s3:::YOUR_BUCKET
Object resources: arn:aws:s3:::YOUR_BUCKET/backups/*
Actions:
  s3:ListBucket
  s3:GetObject
  s3:PutObject
```

S3 bucket operations such as listing use the bucket ARN; object reads and writes use object ARNs. AWS documents the distinction in [How Amazon S3 works with IAM](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security_iam_service-with-iam.html).

## Configure and run a backup

Clone the repository into the path expected by the scripts, or edit their `SOURCE_DIR`, `BACKUP_DIR`, and `S3_BUCKET` values:

```bash
git clone https://github.com/RushikeshTayare/ec2-s3-backup-project.git /home/ec2-user/ec2-s3-backup
cd /home/ec2-user/ec2-s3-backup
```

Edit `scripts/backup-to-s3.sh` and `scripts/restore-from-s3.sh` so both use your own S3 bucket name. Do not assume the example bucket belongs to you.

Make the scripts executable and verify that the instance role is active:

```bash
chmod +x scripts/backup-to-s3.sh scripts/restore-from-s3.sh
aws sts get-caller-identity
aws s3 ls s3://YOUR_BUCKET/
```

Run the backup:

```bash
./scripts/backup-to-s3.sh
```

The script archives the contents of `data/`, writes a timestamped file into `backup/`, then uploads that file under `s3://YOUR_BUCKET/backups/<timestamp>/`. It exits with an error if archive creation or upload fails.

To inspect uploaded backups:

```bash
aws s3 ls s3://YOUR_BUCKET/backups/ --recursive
```

## Restore a backup

Run the restore script:

```bash
./scripts/restore-from-s3.sh
```

It lists objects under the S3 `backups/` prefix and prompts for the object key. Enter the key relative to the bucket, for example:

```text
backups/2026-10-04_12-38-15/backup_2026-10-04_12-38-15.tar.gz
```

The archive is downloaded to `restore/backup.tar.gz` and extracted to `restore/extracted/`. Review the extracted files before copying them into any live application directory.

## Schedule backups with cron

Scheduling is **not configured in the repository**. To run a daily backup at 02:00 host-local time, add a crontab entry for the EC2 user after confirming the script works manually:

```cron
0 2 * * * /home/ec2-user/ec2-s3-backup/scripts/backup-to-s3.sh >> /home/ec2-user/ec2-s3-backup/backup-cron.log 2>&1
```

Open the crontab with `crontab -e`. Make sure the cron environment can locate `aws` (use an absolute path or define a suitable `PATH` in the crontab), and check the log after the scheduled run. The schedule uses the instance's configured timezone.

## Security and operations

- **No credentials in source:** use an EC2 IAM role; do not commit access keys, SSH private keys, or credential files.
- **Least privilege:** scope S3 permissions to the bucket and backup prefix. The scripts need list, read, and write actions; they do not need delete access.
- **Private storage:** keep public access blocked. Backups can contain sensitive data; apply encryption, retention, and access logging appropriate to the data.
- **Retention is manual:** the scripts do not delete old S3 objects or local archives. Add an S3 lifecycle policy and local cleanup policy if required.
- **Repository artifacts:** the repo currently tracks small demo archives in `backup/`. Never commit real or sensitive backup archives; consider removing demo archives from Git and excluding `backup/*.tar.gz` for future changes.
- **Recovery test:** periodically restore a backup to a separate directory and inspect its contents. A successful upload alone does not prove a backup is recoverable.
- **Failure alerting:** the scripts print errors and exit nonzero, but they do not send notifications or publish metrics.
- **No infrastructure automation:** the S3 bucket, EC2 instance, IAM role, and cron schedule are configured outside this repo.

## Current workflow and scope

The implemented workflow is:

1. Prepare an EC2 Linux instance, S3 bucket, and EC2 IAM role.
2. Clone the repo and configure the bucket name and local paths in the scripts.
3. Run `backup-to-s3.sh` manually or schedule it with a crontab entry.
4. List uploaded objects with AWS CLI.
5. Run `restore-from-s3.sh`, select an object key, and inspect the extracted files.

There is no `.github/workflows/` directory, so Git pushes do not trigger tests, backups, or AWS deployments. The sample data and screenshots document a learning/demo setup; they are not an infrastructure deployment specification.

## Screenshots

Representative screenshots committed to this repository:

- [EC2 instances](EC2%20Instances.png)
- [IAM role](IAM%20%20Role.png)
- [S3 bucket](s3%20Bucket.png)
- [AWS CLI](AWS%20cli.png)
- [Backup objects](Backups.png)
- [Website](Website.png)

## Troubleshooting

| Symptom | Checks |
|---|---|
| `Unable to locate credentials` | Confirm an IAM role is attached to the EC2 instance and that the AWS CLI is using instance-role credentials; check with `aws sts get-caller-identity` |
| `AccessDenied` from S3 | Check the role's bucket-level `s3:ListBucket` and object-level `s3:GetObject`/`s3:PutObject` resources, bucket policy, and requested prefix |
| Backup archive creation fails | Confirm `SOURCE_DIR` exists and the EC2 user can read it; confirm `BACKUP_DIR` exists or is writable |
| Upload fails | Check bucket name, AWS Region, outbound network access, and `s3:PutObject` permission |
| Restore says object not found | Enter the complete key shown by `aws s3 ls --recursive`, without the `s3://YOUR_BUCKET/` prefix |
| Cron run fails but manual run works | Check cron logs and `PATH`; cron does not inherit the same environment as an interactive shell |
| Extracted files are missing | Check the selected archive key and inspect `restore/backup.tar.gz` before extracting again |

## License

This project is available under the [MIT License](LICENSE).
