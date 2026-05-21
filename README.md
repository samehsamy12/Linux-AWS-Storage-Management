# Linux Systems Administration & AWS Cloud Storage Lifecycle Project

## 📌 Project Overview
This project serves as a comprehensive, production-grade demonstration of Linux system administration coupled with cloud infrastructure operations on AWS. The core objective was to simulate a real-world enterprise environment: provisioning access for multiple engineering departments, implementing network-attached block storage, configuring file system persistence, and executing a rigorous infrastructure decommissioning process to enforce cloud cost optimization and security best practices.

---

## ⚙️ Detailed Project Breakdown: What We Built and Managed

### Phase 1: Identity and Access Management (IAM) & Session Control
In any secure enterprise infrastructure, isolating access based on departmental roles is critical. We established a structured environment by handling the following system operations:
- **Departmental Isolation:** We created four distinct administrative groups representing core engineering teams: `app`, `aws`, `database`, and `devops`.
- **User Provisioning:** We generated five independent user accounts (`user1` through `user5`) and securely assigned each to their respective primary group to enforce strict role-based access control.
- **Access Auditing:** We inspected the system's identity databases (`/etc/passwd` and `/etc/group`) to verify the integrity of the user IDs and group mappings.
- **Active Session Eviction:** To simulate an emergency security response or prepare the system for safe modifications, we used advanced process-management tools (`pkill -u`) to forcefully terminate all active processes and user sessions running under specified accounts, ensuring zero stale background activity.

### Phase 2: AWS EBS Storage Partitioning & Persistent Mounting
Cloud scalability requires managing external storage volumes dynamically. We executed a full storage lifecycle deployment on our running EC2 instance:
- **Block Storage Attaching:** We provisioned an external **5GB AWS Elastic Block Store (EBS) Volume** via the AWS Console and mapped it to the virtual hardware of our cloud server.
- **File System Partitioning:** After identifying the raw block device path within the OS, we formatted and initialized it with a reliable Linux file system.
- **Logical Directory Mapping:** We constructed a dedicated root directory named `/data` to serve as the unified mount target for the external storage.
- **Enforcing System Persistence:** To prevent data isolation and ensure that the volume automatically remounts whenever the server goes through a critical or unexpected reboot, we safely mapped the system architecture inside the File Systems Table (`/etc/fstab`) database. We validated the successful active storage allocation using the storage reporting command (`df -h`).

### Phase 3: Secure Infrastructure Decommissioning & Cost Optimization
Leaving orphan or unmanaged infrastructure resources active on public cloud platforms leads to severe financial waste (Leaked Cloud Spend). We executed a meticulous, multi-step teardown to completely wipe the footprint and stop billing charges:
- **Identity Purging:** We systematically deleted all five temporary engineering user accounts and forcefully eradicated their entire data footprints from the `/home` directories, verifying a clean slate via operational directory sweeps (`ls -la /home`).
- **Group Liquidating:** We removed the departmental groups (`app`, `aws`, `database`, `devops`), ensuring zero legacy access policies remained in the operating system.
- **Storage Unmounting & Record Swapping:** We broke the active system link with the storage layer using `umount /data`, safely deleted the physical directory, and used streamlined stream editing (`sed`) to completely wipe the persistent configuration line from the `/etc/fstab` file, eliminating the risk of boot-loop failures.
- **AWS Cloud Clean-up:** Moving out of the operating system terminal, we logged into the AWS Management Console to execute the final infrastructure termination sequence: detaching the 5GB storage disk, deleting the EBS Volume, and executing a permanent **Termination** of the EC2 Cloud Server to guarantee that future operational billing drops to zero.
- <img width="1600" height="900" alt="aws-termination-proof" src="https://github.com/user-attachments/assets/6a343032-b8f0-409b-8165-4f3bcb7daaac" />
