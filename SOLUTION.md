# Create S3 Bucket Lab - Solution

**Student Name:** Guangzheng Li
**Date:** 22/04/2026

---

## Exercise 1: Bucket Creation

**Bucket Name:** [your-name-bootcamp-demo-2024]  
**Region:** [us-east-1]

![Bucket Created](screenshots/bucket-created.png)

---

## Exercise 2: Object Uploads

### Files Uploaded:
1. bucket-test.pdf
2. bucket-test.png
3. bucket-test.txt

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
- Standard-IA: 0 objects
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

**Files Synced:** [Number]  
**Total Size:** [Size]

---

## Exercise 7: Metrics

![Bucket Metrics](screenshots/bucket-metrics.png)

**Bucket Statistics:**
- Total objects: [X]
- Total size: [X GB]
- Storage class distribution: [Details]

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
I learned that Amazon S3 is a scalable object storage service where every file is stored as a Key-Value pair with a globally unique name. It provides high accessibility via URLs and offers robust metadata management through system and user-defined tags.

**When would you use different storage classes?**
Storage classes are used to optimize costs based on data access patterns and retention needs. For instance, Standard is for active data, Standard-IA is for infrequent access, and Glacier is for long-term archiving, allowing a balance between performance and budget.

---

## Checklist

- [ ] Bucket created
- [ ] Objects uploaded (console and CLI)
- [ ] Folders created
- [ ] Storage classes configured
- [ ] Versioning enabled and tested
- [ ] Encryption enabled
- [ ] Tags added
- [ ] Sync completed
- [ ] All screenshots captured
- [ ] Bucket cleaned up (deleted)

**Completed By:** Guangzheng Li
