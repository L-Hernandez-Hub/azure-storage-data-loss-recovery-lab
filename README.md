# Azure Storage Data Loss & Recovery Lab

---

## Objective
Simulate a real-world data loss scenario in Azure Blob Storage and successfully recover deleted data using built-in protection features such as soft delete and versioning. Extend the lab by implementing lifecycle management and RBAC to demonstrate data governance and access control.

---

## Lab Environment 
- Microsoft Azure Portal

---

## Skills Demonstrated
- Azure Storage configuration
- Data recovery and protection
- Blob versioning and soft delete
- Lifecycle management policies
- Role-Based Access Control (RBAC)

---

## Scenario
A critical file stored in Azure Blob Storage was accidentally deleted. The objective is to recover the file using Azure’s native data protection features and validate data integrity.

---

## Steps

### 1. Create Azure Storage Account
Created a storage account using standard performance and locally redundant storage (LRS) for cost efficiency and availability.

![Screenshot 1](Screenshots/1-storage-account-created.png)

---

### 2. Configured Container and Uploaded Files
Created a private blob container `lab-data` and uploaded test files to simulate production data. Modified and re-uploaded a file to generate multiple versions, enabling rollback capability.

![Screenshot 2](Screenshots/2-container-created.png)

---

### 3. Enabled Data Protection Features
Configured blob versioning, soft delete for blobs (7 day retention), and soft delete for containers. These features ensure recoverability from accidental deletion or modification.

![Screenshot 3](Screenshots/3-data-protection.png)

---

### 4. Implemented Lifecycle Management Policy
Created a lifecycle rule to automatically delete old blob versions, demonstrating data retention and cost optimization.

![Screenshot 4](Screenshots/4-lifecycle-management.png)

---

### 5. Configured Role-Based Access Control (RBAC)
Assigned the `Reader` role to a user to control access to the storage account, ensuring secure and limited resource access.

![Screenshot 5](Screenshots/5-rbac-assignment.png)

---

### 6. Simulated Data Loss (File Deletion)
Deleted the blob `Version 1.docx` to simulate a real-world accidental deletion scenario. Azure retained the file in a soft-deleted state.

![Screenshot 6](Screenshots/6-file-deletion.png)

---

### 7. Recovered Deleted File
Used the `Undelete` feature to restore the deleted blob, confirming successful recovery. Verified that the current version of the file was restored, as shown in the activity notification, and confirmed the file was accessible after recovery.

![Screenshot 7](Screenshots/7-recovered-file.png)

---

## Key Takeaways 
- Azure Blob Storage provides built-in mechanisms for data recovery and protection
- Soft delete allows recovery of deleted files within a retention period
- Versioning enables rollback to previous file states
- Lifecycle management automates data retention and reduces storage costs
- RBAC enforces secure access control and least privilege principles