# Create S3 Bucket Lab - Solution

**Student Name:** Faramarz Karamizadeh 
**Date:** 09.07.2026

---

## Exercise 1: Bucket Creation

**Bucket Name:** [faramarz-bootcamp-demo-2024]  
**Region:** [us-east-1]

![Bucket Created](screenshots/bucket-created.png)

---

## Exercise 2: Object Uploads

### Files Uploaded:
1. [File 1 name and type]
2. [File 2 name and type]
3. [File 3 name and type]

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
- Standard: [1] objects
- Standard-IA: [1] objects
- Intelligent-Tiering: [1] objects

---

## Exercise 4: Bucket Features

### Versioning:
![Versioning Enabled](screenshots/versioning-enabled.png)
![Versions List](screenshots/versions.png)

**Number of versions created:** [2]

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

**Files Synced:** [3]  
**Total Size:** [52]

---

## Exercise 7: Metrics

![Bucket Metrics](screenshots/bucket-metrics.png)

**Bucket Statistics:**
- Total objects: [ ] because Bucket is new
- Total size: [  GB]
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
Amazon S3 offers different Storage Classes designed for various use cases based on how often you need to access your data. The main types include S3 Standard for frequently accessed data, S3 Intelligent-Tiering for automatic cost savings on data with changing access patterns, S3 Standard-IA (Infrequent Access) for less active data, and S3 Glacier for low-cost long-term archiving and backups.
I learned that the BucketSizeBytes metric in Amazon S3 updates only once every 24 hours, which often causes empty datapoint outputs for newly created buckets. Additionally, querying these metrics requires exact case-sensitive dimensions and matching AWS regions to retrieve data successfully.

**When would you use different storage classes?**
I choose an S3 storage class based on two main factors: how often I access the data and how quickly I need to retrieve it. Choosing the right one optimizes your AWS costs.

---

## Checklist

- [x ] Bucket created
- [x ] Objects uploaded (console and CLI)
- [x ] Folders created
- [x ] Storage classes configured
- [x ] Versioning enabled and tested
- [x ] Encryption enabled
- [x ] Tags added
- [x ] Sync completed
- [x ] All screenshots captured
- [x ] Bucket cleaned up (deleted)

**Completed By:** Faramarz Karamizadeh
