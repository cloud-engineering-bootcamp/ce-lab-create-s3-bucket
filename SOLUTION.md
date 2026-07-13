# Create S3 Bucket Lab - Solution

**Student Name:** Julio Aldana 
**Date:** 07/13/2026

---

## Exercise 1: Bucket Creation

**Bucket Name:** julio-aldana-bootcamp-demo-2026  
**Region:** [us-east-1]

![Bucket Created](screenshots/bucket-created.png)

---

## Exercise 2: Object Uploads

### Files Uploaded:
1. README.txt
2. Resume.pdf
3. logo.png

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
- Standard: 3 objects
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
**Total Size:** 3

---

## Exercise 7: Metrics

![Bucket Metrics](screenshots/bucket-metrics.png)

**Bucket Statistics:**
- Total objects: 0
- Total size: 0
- Storage class distribution: No metrics since it is updated until first 24 hours have passed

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
It is a service that manage the storage of any file. 

**When would you use different storage classes?**
When I want different types of files in my project in the same bucket, but with differente usage frequency

---

## Checklist

- [X] Bucket created
- [X] Objects uploaded (console and CLI)
- [X] Folders created
- [X] Storage classes configured
- [X] Versioning enabled and tested
- [X] Encryption enabled
- [X] Tags added
- [X] Sync completed
- [X] All screenshots captured
- [X] Bucket cleaned up (deleted)

**Completed By:** Julio Aldana
