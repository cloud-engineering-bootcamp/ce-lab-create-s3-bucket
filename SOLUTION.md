# Create S3 Bucket Lab - Solution

**Student Name:** Adnan Nooruddin
**Date:** 09.07.2026

---

## Exercise 1: Bucket Creation

**Bucket Name:** [adnan-bootcamp-demo-2026]  
**Region:** [us-east-1]

![Bucket Created](screenshots/bucket-created.png)

---

## Exercise 2: Object Uploads

### Files Uploaded:
1. AdnanNooruddin_Resume.pdf
2. test.txt
3. homemade_food_cricket_poster.png

### Folder Structure:
![Folder Structure](screenshots/folder-structure.png)

**Folders Created:**
- images/aws-cli-version.png
- documents/CoverLetter_ESE.pdf
- backups/cli-test.txt

![Files Uploaded](screenshots/files-uploaded.png)

---

## Exercise 3: Storage Classes

![Storage Classes](screenshots/storage-classes.png)

**Storage Classes Used:**
- Standard: [Number] objects
- Standard-IA: [Number] objects
- Intelligent-Tiering: [Number] objects

---

## Exercise 4: Bucket Features

### Versioning:
![Versioning Enabled](screenshots/versioning-enabled.png)
![Versions List](screenshots/versions.png)

**Number of versions created:** [X]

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
- ✅ Downloaded object via console
- ✅ Downloaded object via CLI
- ✅ Deleted object via console
- ✅ Deleted object via CLI

---

## Exercise 6: Sync Operations

![Synced Files](screenshots/synced-files.png)

**Files Synced:** 3  
**Total Size:** 58 B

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
I learned that S3 is a highly scalable and secure object storage service where data is stored as objects inside buckets. 

**When would you use different storage classes?**
I would choose S3 storage classes based on data access frequency and cost requirements. Frequently accessed data uses S3 Standard, rarely accessed data uses Infrequent Access classes, and long-term archival data uses Glacier classes to reduce storage costs.

---

## Checklist

- ✅  Bucket created
- ✅  Objects uploaded (console and CLI)
- ✅  Folders created
- ✅  Storage classes configured
- ✅  Versioning enabled and tested
- ✅  Encryption enabled
- ✅  Tags added
- ✅  Sync completed
- ✅  All screenshots captured
- ✅ Bucket cleaned up (deleted)

**Completed By:** Adnan Nooruddin
