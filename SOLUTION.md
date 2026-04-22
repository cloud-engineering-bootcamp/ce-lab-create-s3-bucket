# Create S3 Bucket Lab - Solution

**Student Name:** Mos
**Date:** 22.04.2026

---

## Exercise 1: Bucket Creation

**Bucket Name:** [m-bootcamp-demo-2026]  
**Region:** [us-east-1]

![Bucket Created](screenshots/bucket-created.png)

---

## Exercise 2: Object Uploads

### Files Uploaded:
1. README.txt
2. logo.png
3. resume.pdf

### Folder Structure:
![Folder Structure](screenshots/folder-structure.png)

**Folders Created:**
- images/
- documents/
- backups/

![Files Uploaded](screenshots/files-uploaded.png)

---

## Exercise 3: Storage Classes

![Storage Classes](screenshots/storage-classes.png)

**Storage Classes Used:**
- Standard: 6 objects
- Standard-IA: 1 objects
- Intelligent-Tiering: 1 objects

---

## Exercise 4: Bucket Features

### Versioning:
![Versioning Enabled](screenshots/versioning-enabled.png)
![Versions List](screenshots/versions.png)

**Number of versions created:** 2

### Encryption:
![Encryption Enabled](screenshots/encryption-enabled.png)

**Encryption type:** SSE-S3

### Tags:
![Tags](screenshots/tags.png)

**Tags Added:**
- Environment: Development
- Project: Bootcamp

---

## Exercise 5: Download/Delete

**Operations Completed:**
- [x] Downloaded object via console
- [x] Downloaded object via CLI
- [x] Deleted object via console
- [x] Deleted object via CLI

---

## Exercise 6: Sync Operations

![Synced Files](screenshots/synced-files.png)

**Files Synced:** 3
**Total Size:** 12K
-> du -h local-project

---

## Exercise 7: Metrics

![Bucket Metrics](screenshots/bucket-metrics.png)
Metric data not showing up it need up to 24 hours.

**Bucket Statistics:**
- Total objects: 15
- Total size: 580.2 MiB
- Storage class distribution: shown below

```bash
aws s3 ls s3://m-bootcamp-demo-2026 --recursive --human-readable --summarize

2026-04-22 15:10:19  580.2 MiB Docker.dmg
2026-04-22 14:10:06    0 Bytes README.txt
2026-04-22 14:13:00    0 Bytes backups/
2026-04-22 14:21:30   16 Bytes backups/cli-test.txt
2026-04-22 14:12:52    0 Bytes documents/
2026-04-22 14:15:48    0 Bytes documents/test-doc.txt
2026-04-22 14:12:42    0 Bytes images/
2026-04-22 14:15:21    0 Bytes images/test-image.png
2026-04-22 14:27:08    0 Bytes large-file.png
2026-04-22 14:30:00    0 Bytes logo.png
2026-04-22 15:02:19   11 Bytes project/assets/index.html
2026-04-22 15:02:19   16 Bytes project/docs/README.md
2026-04-22 15:03:42   24 Bytes project/src/app.js
2026-04-22 14:10:06    0 Bytes resume.pdf
2026-04-22 14:39:08   11 Bytes version-test.txt
```

```bash
aws s3api list-objects-v2 \
  --bucket m-bootcamp-demo-2026 \
  --query "Contents[*].{Key:Key,StorageClass:StorageClass,Size:Size}" \
  --output table

-------------------------------------------------------------------
|                          ListObjectsV2                          |
+----------------------------+------------+-----------------------+
|             Key            |   Size     |     StorageClass      |
+----------------------------+------------+-----------------------+
|  Docker.dmg                |  608377609 |  STANDARD             |
|  README.txt                |  0         |  STANDARD             |
|  backups/                  |  0         |  STANDARD             |
|  backups/cli-test.txt      |  16        |  STANDARD             |
|  documents/                |  0         |  STANDARD             |
|  documents/test-doc.txt    |  0         |  STANDARD             |
|  images/                   |  0         |  STANDARD             |
|  images/test-image.png     |  0         |  STANDARD             |
|  large-file.png            |  0         |  STANDARD_IA          |
|  logo.png                  |  0         |  INTELLIGENT_TIERING  |
|  project/assets/index.html |  11        |  STANDARD             |
|  project/docs/README.md    |  16        |  STANDARD             |
|  project/src/app.js        |  24        |  STANDARD             |
|  resume.pdf                |  0         |  STANDARD             |
|  version-test.txt          |  11        |  STANDARD             |
+----------------------------+------------+-----------------------+
```

---

## Bonus Challenges

### Lifecycle Policy:
![Lifecycle Policy](screenshots/lifecycle-policy.png)

**Policy Rules:**
- [x] Transition to Standard-IA: 30 days
- [x] Transition to Glacier: 90 days
- [x] Delete: 365 days

---

## CLI Outputs

See `cli-outputs.txt` for all command outputs.

---

## Reflection

**What did you learn about S3?**
I learned how to create a bucket, upload and organize files, enable versioning and encryption, as well as  manage objects using both the console and CLI, all the way from downloading syncing and deleting files.

**When would you use different storage classes?**
I would use Standard for frequently accessed files, Standard-IA for less-used files, and Glacier for long term backups or archives.

---

## Checklist

- [X] Bucket created
- [X] Objects uploaded (console and CLI)
- [x] Folders created
- [x] Storage classes configured
- [x] Versioning enabled and tested
- [x] Encryption enabled
- [x] Tags added
- [x] Sync completed
- [x] All screenshots captured
- [x] Bucket cleaned up (deleted)

**Completed By:** Mos
