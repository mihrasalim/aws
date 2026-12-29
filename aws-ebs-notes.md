# AWS EBS: Volume Types, Snapshots & Multi-Attach

## 1. What is Amazon EBS?

**EBS = Elastic Block Store**

Amazon EBS is a block storage service in AWS that provides persistent storage for EC2 instances.

- Works like a hard disk or SSD attached to a server.
- Stores OS files, application files, databases, and logs.
- Data remains even after an EC2 instance is stopped or terminated, provided the volume is retained.
- EBS volumes are usually attached to EC2 instances within the same Availability Zone.

### Example

Imagine you launch an EC2 instance with:

- 10 GB EBS volume → Ubuntu operating system
- 50 GB EBS volume → Application data
- 100 GB EBS volume → Database storage

The EC2 instance uses these EBS volumes as its disks.

---

## 2. EBS Volume Types

AWS provides different EBS volume types based on performance, cost, and workload.

| Volume Type | Category | Best Use Case |
|---|---|---|
| gp3 | General Purpose SSD | Normal servers, web applications |
| gp2 | General Purpose SSD | Older general-purpose workloads |
| io2 | Provisioned IOPS SSD | Critical databases |
| io1 | Provisioned IOPS SSD | High-performance databases |
| st1 | Throughput Optimized HDD | Big data, logs |
| sc1 | Cold HDD | Infrequently accessed data |

### A. General Purpose SSD (gp3)

*Recommended for most workloads.*

- Balanced price and performance.
- Suitable for web servers, application servers, and boot volumes.
- Default baseline: 3,000 IOPS.
- Default throughput: 125 MiB/s.
- Volume size: 1 GiB to 16 TiB.

**Example:** Hosting an Apache web server on EC2.

### B. Provisioned IOPS SSD (io2)

- Designed for high-performance and mission-critical workloads.
- Provides high IOPS and low latency.
- Suitable for Oracle, SQL Server, and high-performance databases.

**Example:** A production banking database requiring consistent disk performance.

### C. Throughput Optimized HDD (st1)

- HDD storage designed for high throughput.
- Suitable for sequential read/write operations.
- Cannot be used as a boot volume.

**Example:** Big data processing and log processing.

### D. Cold HDD (sc1)

- Low-cost HDD storage.
- Designed for infrequently accessed data.
- Cannot be used as a boot volume.

**Example:** Old application logs or rarely accessed datasets.

---

## 3. EBS Snapshots

**Snapshot = Backup of an EBS Volume**

An EBS snapshot is a point-in-time backup of an EBS volume.

### Why use snapshots?

- Back up data.
- Restore data after accidental deletion.
- Create a new EBS volume from a backup.
- Copy data to another AWS Region.
- Create an AMI for launching EC2 instances.

### How snapshots work

1. Create an EBS volume of 100 GB.
2. Store application data.
3. Take Snapshot 1.
4. Modify some data.
5. Take Snapshot 2.

AWS stores only the changed blocks in subsequent snapshots. Snapshots are **incremental**, which helps reduce storage costs.

### Practical: Create an EBS Snapshot

1. Open the AWS Console.
2. Navigate to **EC2 → Elastic Block Store → Volumes**.
3. Select the EBS volume.
4. Click **Actions → Create snapshot**.
5. Enter a description, for example `ubuntu-backup`.
6. Click **Create snapshot**.
7. Go to **Snapshots** and check the status until it becomes **Completed**.

### Restore from a Snapshot

1. Go to **EC2 → Snapshots**.
2. Select your snapshot.
3. Click **Actions → Create volume from snapshot**.
4. Select the required Availability Zone.
5. Create the volume.
6. Attach it to an EC2 instance in the same AZ.
7. Mount the volume in Linux.

Example Linux commands:

```bash
lsblk
```

Identify the new disk, for example `/dev/nvme1n1`.

```bash
sudo mkdir /backup
sudo mount /dev/nvme1n1 /backup
```

> **Note:** Only mount an existing filesystem. If the restored disk already has a filesystem such as ext4, do **not** format it with `mkfs`, because that would erase its data.

---

## 4. EBS Multi-Attach

*Advanced EBS feature.*

### What is Multi-Attach?

Amazon EBS Multi-Attach allows a single EBS volume to be attached to multiple EC2 instances simultaneously.

Normally:

- One EBS volume → One EC2 instance

With Multi-Attach:

- One EBS volume → Multiple EC2 instances

### Example Scenario

Suppose you have 3 EC2 instances running a clustered application:

```
EC2-1     EC2-2     EC2-3
   \        |        /
    Shared EBS Volume (io2)
    Read & Write access
```

All three EC2 instances can read and write to the shared volume.

### Multi-Attach Important Points

| Feature | Details |
|---|---|
| Supported volume types | io1, io2 |
| Maximum instances | Up to 16 Nitro-based instances |
| Availability Zone | All instances must be in the same AZ |
| Read access | Yes |
| Write access | Yes |
| Boot volume | Not supported |
| File system | Requires cluster-aware coordination for safe concurrent access |

> **Important:** You cannot simply mount a normal ext4 or XFS filesystem on all three servers simultaneously and expect safe concurrent writes. This can cause filesystem corruption. Use a clustered filesystem and an appropriate coordination mechanism.
