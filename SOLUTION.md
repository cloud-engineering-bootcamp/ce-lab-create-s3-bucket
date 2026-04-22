# Create S3 Bucket Lab - Solution

**Student Name:** [Eric Rodrigues Borba]  
**Date:** [22/04/2026]

---

## Exercise 1: Bucket Creation

**Bucket Name:** [ericrodriguesborba-bootcamp-demo-2026]  
**Region:** [us-east-1]

![Bucket Created](screenshots/bucket-created.png)

---

## Exercise 2: Object Uploads

### Files Uploaded:
1. [WhatsApp Image 2026-03-26 at 17.40.25.jpeg]
2. [CV_EricBorba__AI_Engineer__Resumake (3).pdf]
3. [README.txt]

### Folder Structure:
![Folder Structure](screenshots/folder-structure.png)

**Folders Created:**
- images/
- documents/
- backups/

![Files Uploaded](screenshots/files-uploaded.png)

---

## Exercise 3: Storage Classes

![Storage Classes 1](screenshots/storage-classes1.png)
![Storage Classes 2](screenshots/storage-classes2.png)

**Storage Classes Used:**
- Standard-IA: [1] objects
- Intelligent-Tiering: [2] objects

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
- [x] Downloaded object via console
- [x] Downloaded object via CLI
- [x] Deleted object via console
- [x] Deleted object via CLI

---

## Exercise 6: Sync Operations

![Synced Files](screenshots/synced-files.png)

**Files Synced:** [3]  
**Total Size:** [51B]

---

## Exercise 7: Metrics

![Bucket Metrics](screenshots/bucket-metrics.png)

**Bucket Statistics:**
- Total objects: [X]
- Total size: [X GB]
- Storage class distribution: [Details]

 "BucketSizeBytes is a daily storage metric — it only shows up if the bucket has been around for at least a day with data in it. "

---

## Bonus Challenges

### Lifecycle Policy:
![Lifecycle Policy](screenshots/lifecycle-policy.png)

**Policy Rules:**
- [x] Transition to Standard-IA: 30 days
- [x] Transition to Glacier: 90 days
- [x] Delete: 365 days

**Inventory Configuration:**

![Inventory Configuration](screenshots/inventory-configuration.png)


---

## CLI Outputs

See `cli-outputs.txt` for all command outputs.

---

## Reflection

**What did you learn about S3?**
I didn't know S3 could be used to host static websites directly, which was a nice surprise. I also learned how important it is to attach the right bucket policies to control access, and that S3 offers different storage classes (like Standard, Glacier, and Intelligent-Tiering) depending on how often you need your data. On top of that, I got familiar with object versioning to keep track of file changes over time and how to enable encryption to keep stored data secure.

**When would you use different storage classes?**
I would use S3 Standard for files that need to be accessed frequently, like assets for an active application, and switch to Standard-IA or Glacier for things like old logs or backups that I rarely touch but still need to keep around. It really comes down to how often you need the data and how much you want to spend, since the less accessible classes are significantly cheaper for storage.

---

## Checklist

- [x] Bucket created
- [x] Objects uploaded (console and CLI)
- [x] Folders created
- [x] Storage classes configured
- [x] Versioning enabled and tested
- [x] Encryption enabled
- [x] Tags added
- [x] Sync completed
- [x] All screenshots captured
- [x] Bucket cleaned up (deleted)

**Completed By:** [Eric Rodrigues Borba]
