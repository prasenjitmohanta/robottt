# Cloud Practitioner AWS — Exam Answers
**Centurion University of Technology and Management | B.TECH CUCS1010 | Odd Semester 2025-26**

---

# Part-A: Short Questions (Q.1) [10 × 2 = 20 Marks]

---

### a. What is the use of an Internet Gateway in AWS VPC?

An **Internet Gateway (IGW)** is a horizontally scaled, redundant, and highly available VPC component that allows communication between instances in a VPC and the internet. Its main uses are:

1. **Provides Internet Access** — It enables resources (like EC2 instances) in public subnets to connect to the internet for sending and receiving traffic.
2. **NAT for Public IPs** — It performs network address translation (NAT) for instances that have been assigned public IPv4 addresses, translating between private and public IPs.

Without an IGW attached to a VPC, no resource inside the VPC can reach the internet directly.

---

### b. Why do we use Multi-Factor Authentication (MFA)?

**MFA** adds an extra layer of security beyond just a username and password. We use it because:

1. **Enhanced Security** — Even if a password is compromised, the attacker cannot access the account without the second authentication factor (e.g., a code from a hardware token or authenticator app).
2. **Compliance** — MFA helps organizations meet regulatory and compliance requirements (e.g., PCI-DSS, HIPAA) by implementing strong authentication for sensitive operations.

MFA typically combines something you **know** (password) with something you **have** (a device generating a time-based code).

---

### c. What does SaaS mean?

**SaaS** stands for **Software as a Service**. It is a cloud computing service model in which the cloud provider hosts and manages the complete application, and users access it over the internet — typically through a web browser.

**Examples:** Gmail, Microsoft 365, Salesforce, Dropbox.

Users don't need to manage the underlying infrastructure, platform, or application code; the provider handles everything including updates, security patches, and availability.

---

### d. What is Amazon Route 53 used for?

**Amazon Route 53** is a highly available and scalable **Domain Name System (DNS)** web service. It is used for:

1. **Domain Registration** — Register and manage domain names (e.g., `example.com`).
2. **DNS Routing** — Translates human-readable domain names into IP addresses and routes end-user requests to appropriate resources (EC2, S3, Load Balancers, etc.) using various routing policies (simple, weighted, latency-based, failover, geolocation).

The name "Route 53" refers to TCP/UDP **port 53**, the standard port for DNS.

---

### e. What is the difference between object storage and block storage?

| Feature | Object Storage (e.g., S3) | Block Storage (e.g., EBS) |
|---|---|---|
| **Data Structure** | Stores data as objects (file + metadata + unique ID) in a flat namespace | Stores data in fixed-size blocks on raw storage volumes |
| **Access Method** | Accessed via HTTP/REST APIs | Attached as a volume to an instance; accessed like a local hard drive |
| **Use Case** | Unstructured data — images, videos, backups, logs | Databases, operating systems, transactional workloads requiring low-latency I/O |
| **Modifiability** | Entire object must be re-uploaded to modify | Individual blocks can be modified in place |

---

### f. What is AWS Global Infrastructure?

**AWS Global Infrastructure** is the physical and logical foundation on which all AWS services are built. It consists of:

1. **Regions** — Geographically separated areas (e.g., `us-east-1`, `ap-south-1`), each containing multiple data centers. There are 30+ Regions globally.
2. **Availability Zones (AZs)** — Each Region has 2 or more isolated data center groups connected through low-latency links, ensuring high availability and fault tolerance.
3. **Edge Locations / Points of Presence** — 400+ locations worldwide used by CloudFront (CDN) and Route 53 to cache content closer to end users.

This design ensures **low latency, fault tolerance, and high availability** for applications deployed on AWS.

---

### g. What is AWS Lambda, and how does it help developers run code without managing servers?

**AWS Lambda** is a **serverless compute service** that lets you run code in response to events without provisioning or managing servers.

**How it helps:**
1. **No Server Management** — Developers upload their code (as a function), and AWS automatically handles all the underlying compute infrastructure — server provisioning, scaling, patching, and maintenance.
2. **Event-Driven Execution** — Lambda functions are triggered by events (e.g., an S3 upload, an API Gateway request, a DynamoDB update). You pay only for the compute time consumed (per millisecond), with no charge when the code is not running.

**Supported Languages:** Python, Node.js, Java, C#, Go, Ruby, etc.

---

### h. What is the AWS Shared Responsibility Model?

The **AWS Shared Responsibility Model** defines the division of security responsibilities between **AWS** and the **customer**:

1. **AWS is responsible for "Security OF the Cloud"** — Physical infrastructure, hardware, networking, hypervisor, and the global infrastructure (Regions, AZs, Edge locations).
2. **Customer is responsible for "Security IN the Cloud"** — Customer data, IAM configuration, operating system patches, network/firewall configurations, encryption, and application-level security.

In short, AWS secures the foundation; the customer secures what they build and put on top of it.

---

### i. What is the purpose of AWS CloudTrail?

**AWS CloudTrail** is a service that enables **governance, compliance, and operational and risk auditing** of your AWS account. Its purposes are:

1. **Logging API Activity** — It records all API calls made in your AWS account (who did what, when, and from where), including actions from the console, CLI, SDKs, and other services.
2. **Security Auditing & Compliance** — The logs help detect unauthorized access, investigate security incidents, and demonstrate compliance with regulatory standards.

CloudTrail logs can be stored in S3 and analyzed using Athena or CloudWatch.

---

### j. What is the difference between Amazon RDS and DynamoDB?

| Feature | Amazon RDS | Amazon DynamoDB |
|---|---|---|
| **Type** | Relational Database Service (SQL) | NoSQL Database Service (Key-Value / Document) |
| **Data Model** | Structured data with tables, rows, columns; uses SQL queries | Flexible schema with tables, items, and attributes; uses key-based access |
| **Engines** | MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, Aurora | Proprietary AWS-managed engine |
| **Scaling** | Vertical scaling (larger instance sizes); read replicas for horizontal read scaling | Automatic horizontal scaling with virtually unlimited throughput |
| **Best For** | Complex queries, joins, transactions, ACID compliance | High-speed, high-scale applications with simple access patterns |

---
---

# Part-B: Long Questions [5 × 12 = 60 Marks]

---

## Q.2(a) — Cloud Deployment Models, Service Models & Benefits [12 Marks]

### i) Types of Cloud Deployment Models (6 Marks)

#### 1. Public Cloud
A cloud environment owned and operated by a third-party provider (e.g., AWS, Azure, GCP) and shared among multiple organizations (tenants) over the public internet.

| Advantages | Disadvantages |
|---|---|
| No upfront capital investment | Less control over infrastructure |
| High scalability and elasticity | Potential security/privacy concerns |
| Pay-as-you-go pricing | Dependent on internet connectivity |

#### 2. Private Cloud
A cloud infrastructure dedicated exclusively to a single organization, hosted either on-premises or by a third-party provider.

| Advantages | Disadvantages |
|---|---|
| Greater control and customization | High initial cost for setup & maintenance |
| Enhanced security and privacy | Limited scalability compared to public cloud |
| Meets strict compliance requirements | Requires in-house expertise |

#### 3. Hybrid Cloud
A combination of public and private clouds, connected together, allowing data and applications to move between them.

| Advantages | Disadvantages |
|---|---|
| Flexibility — run sensitive workloads privately, others publicly | Complex management and integration |
| Cost optimization | Requires robust networking between clouds |
| Business continuity and disaster recovery | Potential data transfer latency and cost |

#### 4. Community Cloud
A cloud infrastructure shared by several organizations with common concerns (e.g., security requirements, compliance, industry standards) — such as hospitals, government agencies, or banks.

| Advantages | Disadvantages |
|---|---|
| Cost shared among member organizations | Limited to the community's scope |
| Meets specific community regulatory needs | Less flexible than a public cloud |
| Collaborative environment | Governance among members can be complex |

---

### ii) Service Models of Cloud Computing (4 Marks)

| Model | Full Form | Description | Example |
|---|---|---|---|
| **IaaS** | Infrastructure as a Service | Provides basic computing resources — virtual machines, storage, and networking. The user manages the OS, applications, and data. | AWS EC2, S3, Azure VMs |
| **PaaS** | Platform as a Service | Provides a platform for developers to build, deploy, and manage applications without managing the underlying infrastructure. Includes OS, middleware, runtime. | AWS Elastic Beanstalk, Google App Engine |
| **SaaS** | Software as a Service | Delivers fully managed software applications over the internet. The user simply uses the application; everything else is managed by the provider. | Gmail, Salesforce, Microsoft 365 |

**Simple analogy:**
- **IaaS** = Renting an empty plot — you build and manage the house.
- **PaaS** = Renting a furnished house — you just bring your belongings.
- **SaaS** = Staying in a hotel — everything is ready to use.

---

### iii) Key Features and Benefits of Cloud Computing (2 Marks)

1. **On-Demand Self-Service** — Provision resources instantly without human intervention.
2. **Broad Network Access** — Accessible from anywhere via internet on any device.
3. **Elasticity & Scalability** — Scale up or down automatically based on demand.
4. **Pay-As-You-Go Pricing** — Pay only for resources consumed, reducing waste.
5. **High Availability & Fault Tolerance** — Multi-AZ and multi-Region deployments ensure uptime.
6. **Security** — Enterprise-grade security with encryption, IAM, and compliance certifications.
7. **Speed & Agility** — Deploy globally in minutes rather than weeks.
8. **Disaster Recovery** — Built-in backup and recovery mechanisms.

---

## Q.2(b) — Amazon EBS [12 Marks]

### i) What is Amazon EBS? Types of EBS Volumes (6 Marks)

**Amazon Elastic Block Store (EBS)** is a high-performance block storage service designed for use with Amazon EC2 instances. EBS volumes behave like raw, unformatted block devices that can be attached to EC2 instances and used as hard drives. They persist independently from the life of the instance.

**Types of EBS Volumes:**

| Volume Type | Name | Description | Use Case |
|---|---|---|---|
| **gp3 / gp2** | General Purpose SSD | Balanced price-performance SSD storage. gp3 offers 3,000 baseline IOPS. | Boot volumes, dev/test environments, small databases |
| **io2 / io1** | Provisioned IOPS SSD | High-performance SSD with guaranteed IOPS (up to 64,000). | Mission-critical databases (Oracle, SAP), I/O-intensive workloads |
| **st1** | Throughput Optimized HDD | Low-cost HDD optimized for high throughput (up to 500 MB/s). | Big data, data warehousing, log processing |
| **sc1** | Cold HDD | Lowest cost HDD storage for infrequently accessed data. | Archival, infrequent access workloads |

---

### ii) Steps to Attach an EBS Volume to an EC2 Instance (3 Marks)

1. **Create an EBS Volume:**
   - Go to **EC2 Console → Elastic Block Store → Volumes → Create Volume**.
   - Select volume type, size, and **Availability Zone** (must match the EC2 instance's AZ).
   - Click **Create Volume**.

2. **Attach the Volume:**
   - Select the newly created volume → Click **Actions → Attach Volume**.
   - Choose the target **EC2 instance** from the dropdown.
   - Specify the **device name** (e.g., `/dev/sdf`).
   - Click **Attach**.

3. **Mount the Volume (inside the instance via SSH):**
   ```bash
   # Check the attached device
   lsblk
   # Create a file system (only for new volumes)
   sudo mkfs -t ext4 /dev/xvdf
   # Create a mount point
   sudo mkdir /mnt/mydata
   # Mount the volume
   sudo mount /dev/xvdf /mnt/mydata
   ```

---

### iii) What is an EBS Snapshot? (3 Marks)

An **EBS Snapshot** is a **point-in-time backup** of an EBS volume, stored in Amazon S3 (managed by AWS). Key points:

- **Incremental Backups** — Only the blocks that have changed since the last snapshot are saved, reducing storage costs and time.
- **Restorable** — You can create a new EBS volume from a snapshot in any Availability Zone within the same Region (or copy it to another Region).
- **Use Cases** — Disaster recovery, data migration across AZs/Regions, creating AMIs (Amazon Machine Images).
- **Automation** — AWS Data Lifecycle Manager can automate snapshot creation and deletion on a schedule.

---
---

## Q.3(a) — AWS IAM [12 Marks]

### i) Main Features of AWS IAM (6 Marks)

**AWS Identity and Access Management (IAM)** is a service that helps you securely control access to AWS resources. Key features:

1. **Fine-Grained Access Control** — You can grant specific permissions to specific users for specific resources. For example, allow a user to only read from an S3 bucket but not delete objects.

2. **Centralized User Management** — Manage all user accounts, credentials, and permissions from a single place.

3. **IAM Roles** — Allow services or users to temporarily assume permissions without sharing long-term credentials.
   - *Example:* An EC2 instance can assume an IAM role to access S3 without storing access keys on the instance.

4. **Policy-Based Permissions** — Permissions are defined using JSON policy documents specifying `Allow` or `Deny` for specific actions.
   - *Example policy:*
   ```json
   {
     "Effect": "Allow",
     "Action": "s3:GetObject",
     "Resource": "arn:aws:s3:::my-bucket/*"
   }
   ```

5. **Multi-Factor Authentication (MFA)** — Add an extra layer of security for privileged accounts.

6. **Identity Federation** — Allow external users (corporate directory, Google, Facebook) to access AWS resources using temporary credentials.

7. **Free to Use** — IAM is offered at no additional charge.

---

### ii) Difference Between IAM Users, Groups, Roles, and Policies (3 Marks)

| Component | Description | Example |
|---|---|---|
| **IAM User** | An identity representing a person or application that interacts with AWS. Has permanent long-term credentials (password, access keys). | A developer named "Ravi" with console access |
| **IAM Group** | A collection of IAM users. Permissions assigned to the group apply to all members. | "Developers" group with EC2 and S3 access |
| **IAM Role** | A temporary identity with specific permissions that can be assumed by users, services, or applications. No permanent credentials. | An EC2 instance assuming a role to access DynamoDB |
| **IAM Policy** | A JSON document that defines permissions (Allow/Deny for specific actions on specific resources). Attached to users, groups, or roles. | A policy granting `s3:PutObject` permission |

---

### iii) How MFA Increases Security of AWS Accounts (3 Marks)

**Multi-Factor Authentication (MFA)** increases security by requiring **two or more verification factors** to authenticate:

1. **Factor 1 — Something you know:** Username + Password.
2. **Factor 2 — Something you have:** A time-based one-time password (TOTP) from a virtual MFA device (e.g., Google Authenticator) or a physical hardware token.

**Benefits:**
- Even if a password is stolen (via phishing, brute force, or data breach), the attacker **cannot log in** without the second factor.
- AWS recommends enabling MFA for the **root account** and all **privileged IAM users**.
- It can be enforced for critical operations like deleting resources or changing billing settings.
- Supports **virtual MFA devices**, **U2F security keys** (YubiKey), and **hardware MFA tokens**.

---

## Q.3(b) — Amazon EC2 [12 Marks]

### i) EC2 Instance Life Cycle (6 Marks)

The **EC2 Instance Life Cycle** describes the various states an instance goes through from launch to termination.

**Diagram:**

```
                    ┌──────────┐
       Launch ──►   │ Pending  │
                    └────┬─────┘
                         │
                         ▼
                    ┌──────────┐      Stop       ┌──────────┐
                    │ Running  │ ──────────────► │ Stopping │
                    └────┬─────┘                 └────┬─────┘
                         │                            │
                    Terminate                         ▼
                         │                      ┌──────────┐     Start    ┌──────────┐
                         │                      │ Stopped  │ ──────────► │ Pending  │
                         ▼                      └────┬─────┘             └──────────┘
                  ┌──────────────┐                   │
                  │ Shutting-down│              Terminate
                  └──────┬──────┘                    │
                         │                           ▼
                         ▼                    ┌──────────────┐
                  ┌──────────────┐            │ Shutting-down│
                  │ Terminated   │            └──────┬───────┘
                  └──────────────┘                   │
                                                     ▼
                                              ┌──────────────┐
                                              │ Terminated   │
                                              └──────────────┘
```

**States Explained:**
| State | Description |
|---|---|
| **Pending** | Instance is being prepared and launching; not yet available |
| **Running** | Instance is running and ready for use; billing starts here |
| **Stopping** | Instance is in the process of being stopped (EBS-backed only) |
| **Stopped** | Instance is shut down; no compute charges (EBS storage charges still apply) |
| **Shutting-down** | Instance is being prepared for termination |
| **Terminated** | Instance is permanently deleted; cannot be restarted |

**Additional Actions:**
- **Reboot** — Restarts the instance without changing its state or public IP (does not go through Stopped state).
- **Hibernate** — Saves the RAM contents to EBS, then stops the instance. On restart, it resumes from where it left off.

---

### ii) Types of EC2 Instances (5 Marks)

| Family | Type | Description | Use Case |
|---|---|---|---|
| **General Purpose** | t3, t3a, m5, m6i | Balanced compute, memory, and networking | Web servers, small databases, dev environments |
| **Compute Optimized** | c5, c6i, c7g | High-performance processors | Batch processing, gaming servers, HPC, ML inference |
| **Memory Optimized** | r5, r6i, x2idn | Large memory capacity | In-memory databases (Redis), real-time big data analytics |
| **Storage Optimized** | i3, d3, h1 | High sequential read/write to large local datasets | Data warehousing, distributed file systems, HDFS |
| **Accelerated Computing** | p4d, g5, inf1 | Hardware accelerators (GPUs, FPGAs) | Machine learning training, video rendering, scientific simulations |

---

### iii) Elastic IP vs Public IP in EC2 (1 Mark)

| Feature | Public IP | Elastic IP |
|---|---|---|
| **Assignment** | Automatically assigned from AWS pool at launch | Manually allocated and associated by the user |
| **Persistence** | Changes when the instance is stopped and restarted | **Static** — stays the same across stop/start cycles |
| **Cost** | Free while instance is running | Free when associated with a running instance; **charged when idle** (not associated) |
| **Remapping** | Cannot be moved to another instance | Can be quickly remapped to another instance (useful for failover) |

---
---

## Q.4(a) — Amazon DynamoDB [12 Marks]

### i) Main Features and Benefits of DynamoDB (5 Marks)

**Amazon DynamoDB** is a fully managed, serverless, NoSQL database service that delivers single-digit millisecond performance at any scale.

**Key Features:**
1. **Serverless** — No servers to provision, patch, or manage. Automatically scales tables to adjust for capacity and maintain performance.
2. **High Performance** — Consistent single-digit millisecond response times regardless of data size.
3. **Fully Managed** — AWS handles hardware provisioning, setup, configuration, replication, software patching, and cluster scaling.
4. **Flexible Schema** — No fixed schema; each item can have different attributes.
5. **Built-in Security** — Encryption at rest (AWS KMS), IAM-based access control, VPC endpoints.
6. **Global Tables** — Multi-Region, multi-active replication for globally distributed applications.
7. **Event-Driven Programming** — DynamoDB Streams capture item-level changes and can trigger AWS Lambda functions.
8. **On-Demand & Provisioned Capacity Modes** — Choose pay-per-request or pre-provisioned throughput.
9. **Backup and Restore** — On-demand backups and Point-in-Time Recovery (PITR) for up to 35 days.

**Benefits:**
- No operational overhead, virtually unlimited scale, pay only for what you use, and built-in HA with data replicated across 3 AZs.

---

### ii) Data Model Concepts — Tables, Items, and Attributes (4 Marks)

#### 1. Table
A **table** is a collection of data. It is the top-level entity in DynamoDB. Each table must have a **primary key** defined at creation time.

> *Example:* A table called `Students` that stores student records.

#### 2. Item
An **item** is a single data record in a table — equivalent to a "row" in relational databases. Each item is uniquely identified by its primary key.

> *Example:* One student record — `{ StudentID: 101, Name: "Ravi", Age: 20, Course: "B.Tech" }` is one item.

#### 3. Attribute
An **attribute** is a fundamental data element — a name-value pair — equivalent to a "column" in relational databases. Each item is composed of one or more attributes.

> *Example:* `Name: "Ravi"` is an attribute, where `Name` is the attribute name and `"Ravi"` is the attribute value.

**Primary Key Types:**
- **Partition Key (Simple Primary Key):** A single attribute that uniquely identifies each item. Example: `StudentID`.
- **Partition Key + Sort Key (Composite Primary Key):** Two attributes combined to uniquely identify items. Example: `StudentID` (Partition) + `CourseCode` (Sort).

---

### iii) Data Types in DynamoDB (3 Marks)

DynamoDB supports three categories of data types:

**1. Scalar Types** (single-valued):
| Type | Code | Description | Example |
|---|---|---|---|
| String | S | UTF-8 text | `"Ravi"` |
| Number | N | Numeric (integer or float) | `25`, `3.14` |
| Binary | B | Binary data (Base64 encoded) | Images, compressed data |
| Boolean | BOOL | True or false | `true` |
| Null | NULL | Unknown or undefined | `null` |

**2. Document Types** (complex, nested):
| Type | Code | Description | Example |
|---|---|---|---|
| List | L | Ordered collection (like an array) | `["Cricket", "Football", "Chess"]` |
| Map | M | Unordered collection of key-value pairs (like JSON object) | `{"Street": "MG Road", "City": "Mumbai"}` |

**3. Set Types** (multi-valued, unique elements):
| Type | Code | Description | Example |
|---|---|---|---|
| String Set | SS | Set of strings | `{"Red", "Blue", "Green"}` |
| Number Set | NS | Set of numbers | `{1, 2, 3, 4}` |
| Binary Set | BS | Set of binary values | Set of binary data |

---

## Q.4(b) — Amazon S3 [12 Marks]

### i) What is Amazon S3? Benefits and Use Cases (4 Marks)

**Amazon Simple Storage Service (S3)** is an object storage service offering industry-leading scalability, data availability, security, and performance. It stores data as **objects** inside **buckets**.

**Benefits:**
1. **Durability** — 99.999999999% (11 9's) durability; data is replicated across at least 3 AZs.
2. **Scalability** — Virtually unlimited storage; scales automatically.
3. **Security** — Supports encryption (SSE-S3, SSE-KMS, SSE-C), IAM policies, bucket policies, ACLs, and VPC endpoints.
4. **Cost-Effective** — Multiple storage classes (Standard, Intelligent-Tiering, Glacier) to optimize cost.
5. **High Availability** — 99.99% availability SLA.
6. **Versioning** — Keep multiple versions of an object to protect against accidental deletes.

**Use Cases:**
- Static website hosting
- Backup and disaster recovery
- Data lake and big data analytics
- Media storage and distribution (images, videos)
- Application data storage (logs, configurations)
- Archive storage (using Glacier)

---

### ii) Steps to Create a Bucket and Upload an Object (4 Marks)

**Step 1: Create an S3 Bucket**
1. Sign in to the **AWS Management Console**.
2. Navigate to **S3** service.
3. Click **"Create bucket"**.
4. Enter a **globally unique bucket name** (e.g., `my-university-bucket-2025`).
5. Select the **AWS Region** (e.g., `ap-south-1 (Mumbai)`).
6. Configure settings:
   - **Object Ownership** — ACLs disabled (recommended).
   - **Block Public Access** — Keep enabled for security (default).
   - **Bucket Versioning** — Enable if needed.
   - **Encryption** — Choose default encryption (SSE-S3).
7. Click **"Create bucket"**.

**Step 2: Upload an Object**
1. Open the newly created bucket.
2. Click **"Upload"**.
3. Click **"Add files"** or **"Add folder"** and select the file(s) to upload.
4. (Optional) Set **storage class** (Standard, Intelligent-Tiering, etc.).
5. (Optional) Configure **permissions and metadata**.
6. Click **"Upload"** to complete the process.

The uploaded object gets a unique URL: `https://my-university-bucket-2025.s3.amazonaws.com/filename.pdf`

---

### iii) What is an S3 Bucket Policy? (4 Marks)

An **S3 Bucket Policy** is a **resource-based JSON policy** attached directly to an S3 bucket. It defines what actions are allowed or denied, for which principals (users, accounts, services), on which resources (bucket and/or objects).

**Key Features:**
- Applied at the **bucket level** (not the IAM user level).
- Can grant **cross-account access** to other AWS accounts.
- Can make a bucket or objects **public** or restrict access to specific IPs/VPCs.
- Uses standard IAM policy language with `Effect`, `Principal`, `Action`, `Resource`, and optional `Condition`.

**Example — Allow public read access to all objects in a bucket:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadAccess",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-university-bucket-2025/*"
    }
  ]
}
```

---
---

## Q.5(a) — AWS KMS [12 Marks]

### i) Cryptographic Keys — Symmetric vs Asymmetric Encryption (6 Marks)

**Cryptographic Keys** are secret values used by encryption algorithms to transform plaintext into ciphertext (encryption) and back (decryption). They form the foundation of data security.

#### Symmetric Key Encryption
- Uses a **single key** for both encryption and decryption.
- **Faster** and suitable for encrypting large volumes of data.
- The challenge is securely sharing the key between sender and receiver.

**Example:** AES (Advanced Encryption Standard)
```
Plaintext → [Encrypt with Key K] → Ciphertext → [Decrypt with Key K] → Plaintext
```
*Example:* Alice encrypts a file with key `K` and sends it to Bob. Bob uses the **same key** `K` to decrypt it.

#### Asymmetric Key Encryption
- Uses a **pair of keys** — a **public key** (for encryption) and a **private key** (for decryption).
- **Slower** but solves the key distribution problem.
- The public key is shared openly; the private key remains secret.

**Example:** RSA (Rivest-Shamir-Adleman)
```
Plaintext → [Encrypt with Public Key] → Ciphertext → [Decrypt with Private Key] → Plaintext
```
*Example:* Bob shares his **public key**. Alice encrypts a message using Bob's public key. Only Bob can decrypt it with his **private key**.

| Feature | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared key | Public + Private key pair |
| Speed | Fast | Slower |
| Key Distribution | Difficult (must share securely) | Easy (public key is openly shared) |
| Use Case | Data encryption at rest | Digital signatures, SSL/TLS, key exchange |
| Example Algorithms | AES, DES, 3DES | RSA, ECC, DSA |

---

### ii) What is AWS KMS? Key Types and Features (6 Marks)

**AWS Key Management Service (KMS)** is a fully managed service that makes it easy to create and control **encryption keys** used to encrypt your data across AWS services and applications.

**Key Types in AWS KMS:**

1. **AWS Managed Keys** — Automatically created and managed by AWS services (e.g., `aws/s3`, `aws/ebs`). You cannot manage their rotation or policies directly.
2. **Customer Managed Keys (CMKs)** — Keys created and fully managed by you. You control key policies, rotation, enable/disable, and deletion.
3. **AWS Owned Keys** — Keys that AWS uses internally across multiple accounts. Not visible in your account.
4. **Symmetric Keys** — Default type; a single 256-bit AES key for encrypt and decrypt.
5. **Asymmetric Keys** — RSA or ECC key pairs for encryption/decryption or signing/verification.

**Major Features Ensuring Security and Auditability:**

1. **Centralized Key Management** — Create, rotate, disable, and delete keys from a single console or API.
2. **Integration with AWS Services** — Seamlessly encrypts data in S3, EBS, RDS, DynamoDB, Lambda, etc.
3. **Automatic Key Rotation** — Customer managed keys can be automatically rotated every year.
4. **Access Control** — Key policies + IAM policies define who can use or manage each key.
5. **Audit with CloudTrail** — Every use of a KMS key is logged in AWS CloudTrail, providing a complete audit trail of who used which key, when, and for what.
6. **Compliance** — KMS is validated under FIPS 140-2 (hardware security modules), meeting strict regulatory requirements.
7. **Envelope Encryption** — KMS generates a data key; the data key encrypts your data; the KMS key encrypts the data key. This provides both performance and security.

---

## Q.5(b) — AWS VPC [12 Marks]

### i) What is AWS VPC? Benefits and Diagram (4 Marks)

**Amazon Virtual Private Cloud (VPC)** is a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define. It gives you complete control over your networking environment.

**Benefits:**
1. **Isolation** — Resources in a VPC are logically isolated from other VPCs and the public internet.
2. **Customizable Network** — Define your own IP address range, create subnets, configure route tables and gateways.
3. **Security** — Use Security Groups (instance-level firewall) and Network ACLs (subnet-level firewall) for layered security.
4. **Connectivity Options** — Connect to on-premises networks via VPN or AWS Direct Connect.
5. **Scalability** — Easily expand your network as needed.

**VPC Architecture Diagram:**

```
┌─────────────────────── AWS Cloud ──────────────────────────┐
│  ┌──────────────────── VPC (10.0.0.0/16) ────────────────┐ │
│  │                                                         │ │
│  │  ┌─── Public Subnet (10.0.1.0/24) ──┐                 │ │
│  │  │  ┌──────────┐    ┌──────────┐     │                 │ │
│  │  │  │   EC2    │    │   EC2    │     │    ┌─────────┐  │ │
│  │  │  └──────────┘    └──────────┘     │    │Internet │  │ │
│  │  └───────────────────────────────────┘    │Gateway  │──┼─┼──► Internet
│  │              │ Route Table                └─────────┘  │ │
│  │              ▼                                         │ │
│  │  ┌─── Private Subnet (10.0.2.0/24) ─┐                 │ │
│  │  │  ┌──────────┐    ┌──────────┐     │                 │ │
│  │  │  │   RDS    │    │   EC2    │     │                 │ │
│  │  │  └──────────┘    └──────────┘     │                 │ │
│  │  └───────────────────────────────────┘                 │ │
│  │                                                         │ │
│  └─────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

---

### ii) Steps to Create VPC and Subnet Using AWS Console (4 Marks)

**Creating a VPC:**
1. Open the **AWS Management Console** → Navigate to **VPC** service.
2. Click **"Your VPCs"** in the left sidebar → Click **"Create VPC"**.
3. Choose **"VPC only"** or **"VPC and more"** (which auto-creates subnets, route tables, etc.).
4. Enter:
   - **Name tag:** `MyVPC`
   - **IPv4 CIDR block:** `10.0.0.0/16`
   - **Tenancy:** Default
5. Click **"Create VPC"**.

**Creating a Subnet:**
1. In the VPC Dashboard, click **"Subnets"** → **"Create subnet"**.
2. Select the **VPC** created above (`MyVPC`).
3. Enter:
   - **Subnet name:** `PublicSubnet-1`
   - **Availability Zone:** Select one (e.g., `ap-south-1a`)
   - **IPv4 CIDR block:** `10.0.1.0/24`
4. Click **"Create subnet"**.
5. (Optional) To make it a **public subnet:**
   - Create an **Internet Gateway** and attach it to the VPC.
   - Edit the subnet's **Route Table** to add a route: `0.0.0.0/0 → Internet Gateway`.
   - Enable **"Auto-assign public IPv4 address"** in subnet settings.

---

### iii) Components of VPC (4 Marks)

| Component | Description |
|---|---|
| **Subnets** | Segments of the VPC's IP range. Can be **public** (internet-facing) or **private** (internal only). |
| **Route Tables** | Define rules for directing network traffic. Each subnet is associated with a route table. |
| **Internet Gateway (IGW)** | Allows communication between VPC resources and the internet. |
| **NAT Gateway** | Enables instances in **private subnets** to access the internet without being directly accessible from the internet. |
| **Security Groups** | **Stateful** instance-level virtual firewall controlling inbound and outbound traffic. |
| **Network ACLs (NACLs)** | **Stateless** subnet-level firewall providing an additional layer of security. |
| **Elastic IP Addresses** | Static public IPv4 addresses that can be associated with instances or NAT Gateways. |
| **VPC Peering** | Connects two VPCs privately so resources can communicate as if on the same network. |
| **VPN Gateway** | Enables encrypted VPN connection between VPC and on-premises network. |
| **VPC Endpoints** | Allow private connections from VPC to AWS services (S3, DynamoDB) without using the internet. |

---
---

## Q.6(a) — AWS Well-Architected Framework [12 Marks]

### i) Define AWS Well-Architected Framework — Purpose and Benefits (5 Marks)

The **AWS Well-Architected Framework** is a set of best practices, design principles, and architectural guidelines developed by AWS to help cloud architects build secure, high-performing, resilient, and efficient infrastructure for their applications.

**Purpose:**
- Provides a consistent approach to evaluate architectures against best practices.
- Helps identify areas of improvement in cloud workloads.
- Guides architects in making informed decisions about trade-offs.

**Benefits:**
1. **Risk Identification** — Identify and mitigate architectural risks early.
2. **Cost Optimization** — Eliminate waste and use the most cost-effective resources.
3. **Informed Decisions** — Understand the pros and cons of architectural choices.
4. **Best Practices** — Leverage AWS's years of experience across thousands of customers.
5. **Continuous Improvement** — The Framework provides a review process (Well-Architected Review) to periodically assess workloads.
6. **Standardization** — Provides a common language for discussing architecture across teams.

---

### ii) Four Pillars of the AWS Well-Architected Framework (4 Marks)

The Framework consists of **6 pillars**. Here are four explained with examples:

#### 1. Operational Excellence
**Focus:** Running and monitoring systems to deliver business value and continuously improve processes.

**Key Practices:**
- Automate operations (use CloudFormation, IaC).
- Monitor with CloudWatch; set alarms.
- Perform post-incident analysis.

*Example:* Using AWS CloudFormation to deploy infrastructure as code, enabling repeatable and version-controlled deployments.

#### 2. Security
**Focus:** Protecting information, systems, and assets while delivering business value through risk assessment and mitigation.

**Key Practices:**
- Implement IAM with least privilege access.
- Enable encryption at rest and in transit.
- Enable CloudTrail for audit logging.

*Example:* Using IAM roles instead of access keys for EC2 instances, and enabling MFA for the root account.

#### 3. Reliability
**Focus:** Ensuring a workload performs its intended function correctly and consistently, and can recover from failures.

**Key Practices:**
- Design for multi-AZ deployments.
- Implement auto-scaling.
- Use backup and disaster recovery strategies.

*Example:* Deploying an application across 3 Availability Zones with an Auto Scaling Group and an Application Load Balancer, so if one AZ fails, traffic is routed to healthy AZs.

#### 4. Performance Efficiency
**Focus:** Using computing resources efficiently to meet system requirements and maintaining that efficiency as demand changes.

**Key Practices:**
- Select the right resource types and sizes.
- Use managed services (RDS, DynamoDB, Lambda).
- Monitor performance with CloudWatch.

*Example:* Using Amazon CloudFront (CDN) to cache static content at edge locations, reducing latency for global users.

---

### iii) Sustainability Pillar — Reducing Environmental Impact (3 Marks)

The **Sustainability Pillar** (the 6th pillar, added in 2021) focuses on minimizing the environmental impact of running cloud workloads.

**How it helps reduce environmental impact:**

1. **Right-Sizing Resources** — Use only the compute, storage, and memory you need. Over-provisioned resources waste energy. AWS Compute Optimizer helps identify right-sizing opportunities.

2. **Using Managed and Serverless Services** — Services like Lambda, Fargate, and DynamoDB are shared, multi-tenant services where AWS maximizes resource utilization, meaning less energy per customer workload.

3. **Region Selection** — Choose AWS Regions powered by renewable energy. AWS is committed to reaching 100% renewable energy by 2025. Running workloads in such Regions directly reduces carbon footprint.

4. **Efficient Storage** — Use appropriate storage classes (e.g., S3 Intelligent-Tiering, Glacier) and delete unnecessary data. Lifecycle policies can automatically transition or expire old data.

5. **Maximizing Utilization** — Use Auto Scaling to match capacity to demand, avoiding idle resources. Spot Instances reuse spare AWS capacity.

6. **Sustainable Software Patterns** — Optimize code to run faster and consume fewer resources; use efficient data formats and compression.

**AWS provides the Customer Carbon Footprint Tool** to track, measure, and forecast carbon emissions associated with your AWS usage.

---

## Q.6(b) — AWS Pricing & Cost Management [12 Marks]

### i) Different AWS Pricing Models (5 Marks)

| Pricing Model | Description | Best For |
|---|---|---|
| **On-Demand** | Pay per hour or per second with no commitments. No upfront cost. Most flexible but most expensive per unit. | Short-term, unpredictable workloads; testing and development |
| **Reserved Instances (RI)** | Commit to using a specific instance type for 1 or 3 years in exchange for a significant discount (up to 72% off On-Demand). Can pay All Upfront, Partial Upfront, or No Upfront. | Steady-state, predictable workloads (e.g., production databases) |
| **Savings Plans** | Commit to a consistent amount of compute usage ($/hour) for 1 or 3 years. More flexible than RIs (applies across instance families, Regions, OS). Up to 72% savings. | Flexible long-term compute commitments |
| **Spot Instances** | Bid for unused AWS EC2 capacity at up to 90% discount. However, instances can be interrupted with 2-minute notice when AWS needs capacity back. | Fault-tolerant, flexible workloads — batch jobs, big data, CI/CD |
| **Dedicated Hosts** | Entire physical server dedicated to your use. Helps meet compliance/licensing requirements. Billed per host. | Regulatory compliance, server-bound software licenses (e.g., Windows Server, SQL Server) |
| **Free Tier** | Selected services have a free usage tier for 12 months (e.g., 750 hrs/month of t2.micro EC2, 5GB S3). Some services are always free (Lambda: 1M requests/month). | Learning, experimentation, small projects |

---

### ii) What is AWS Budgets? Features and Benefits (5 Marks)

**AWS Budgets** is a cost management tool that allows you to set custom budgets to track your AWS costs and usage. You receive alerts when your spending exceeds (or is forecasted to exceed) the thresholds you define.

**Main Features:**
1. **Cost Budgets** — Set a budget for total monthly spending (e.g., "Alert me if my monthly bill exceeds $500").
2. **Usage Budgets** — Track specific service usage (e.g., "Alert me if EC2 hours exceed 1000").
3. **Reservation Budgets** — Monitor RI and Savings Plan utilization and coverage.
4. **Custom Alerts** — Set multiple thresholds (e.g., 50%, 80%, 100% of budget) with alerts via email or SNS.
5. **Budget Actions** — Automatically take action when a threshold is breached (e.g., apply an IAM policy to deny new resource creation).
6. **Forecasting** — AWS uses historical data to forecast future spending and alert you proactively.

**Benefits:**
- Prevents unexpected large bills ("bill shock").
- Promotes accountability by tracking spending per team, project, or department using cost allocation tags.
- Enables proactive cost management rather than reactive.
- Easy to set up from the Billing Console with no additional charge (first 2 budgets are free).

---

### iii) What is AWS Cost Explorer? (2 Marks)

**AWS Cost Explorer** is a free, built-in tool in the AWS Billing Console that lets you **visualize, understand, and manage** your AWS costs and usage over time.

**Key Features:**
- **Interactive Charts** — View daily, monthly, or custom time-range cost data with filtering by service, Region, account, tag, etc.
- **Cost Breakdown** — See which services, linked accounts, or tags are driving costs.
- **Forecasting** — Predicts future costs for up to 12 months based on historical patterns.
- **Reserved Instance/Savings Plan Recommendations** — Suggests RI or Savings Plan purchases to reduce costs based on your usage patterns.
- **Granular Filtering** — Filter by service (EC2, S3, RDS), usage type, instance type, Region, and more.
- **Custom Reports** — Save custom reports and share them with stakeholders.

Cost Explorer helps organizations answer questions like: *"How much did we spend on EC2 last quarter?"* or *"Which team is spending the most?"*

---
---

# Part-C: Short Notes (Q.7 — Answer Any Four) [4 × 5 = 20 Marks]

---

### a. VPC Peering

**VPC Peering** is a networking connection between two VPCs that enables the routing of traffic between them privately using AWS's internal network (no public internet involved).

**Key Points:**
- Traffic between peered VPCs stays on the **AWS backbone network** — low latency, high bandwidth.
- Can peer VPCs across **different AWS accounts** and **different Regions** (inter-Region peering).
- **Not transitive** — If VPC-A is peered with VPC-B, and VPC-B is peered with VPC-C, VPC-A **cannot** communicate with VPC-C through VPC-B. A separate peering connection is needed.
- **CIDR blocks must not overlap** — The IP address ranges of the two VPCs cannot conflict.
- Requires **route table entries** in both VPCs to direct traffic to the peering connection.

**Setup Steps:**
1. Create a peering connection request from VPC-A.
2. Accept the request in VPC-B.
3. Update route tables in both VPCs to point traffic to the peering connection.
4. Update Security Groups/NACLs to allow the desired traffic.

**Use Case:** Connecting a shared services VPC (logging, monitoring) with application VPCs across an organization.

---

### b. Simple Storage Service (Amazon S3)

**Amazon S3** is a scalable, durable, and highly available **object storage service** from AWS.

**Key Characteristics:**
- Stores data as **objects** (file + metadata) inside **buckets** (containers).
- **11 9's of durability** (99.999999999%) — data is redundantly stored across at least 3 AZs.
- **Unlimited storage** — no limit on the number or total size of objects.
- Each object can be up to **5 TB** in size.
- Accessible via **REST API, CLI, SDK, or Console**.

**Storage Classes:**
| Class | Use Case |
|---|---|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Unknown or changing access patterns |
| S3 Standard-IA | Infrequently accessed but rapid retrieval needed |
| S3 One Zone-IA | Non-critical, infrequently accessed data |
| S3 Glacier Instant/Flexible | Archive with fast or hours-long retrieval |
| S3 Glacier Deep Archive | Long-term archive, 12-hour retrieval; cheapest |

**Features:** Versioning, lifecycle policies, bucket policies, encryption, static website hosting, cross-region replication, event notifications (trigger Lambda).

---

### c. AWS Well-Architected Framework

The **AWS Well-Architected Framework** provides best practices and guidelines for designing and operating reliable, secure, efficient, cost-effective, and sustainable workloads in AWS.

**Six Pillars:**
1. **Operational Excellence** — Automate operations, monitor systems, continuously improve.
2. **Security** — Protect data, identities, and infrastructure. Use least privilege, encrypt everything.
3. **Reliability** — Ensure workloads recover from failures and scale to meet demand.
4. **Performance Efficiency** — Use the right resource types, sizes, and services for the workload.
5. **Cost Optimization** — Eliminate waste, use Reserved/Spot instances, right-size resources.
6. **Sustainability** — Minimize environmental impact by maximizing utilization and using efficient architectures.

**AWS Well-Architected Tool** — A free tool in the console to review workloads against Framework best practices and get recommendations.

---

### d. DynamoDB

**Amazon DynamoDB** is a fully managed, serverless, **NoSQL key-value and document database** that delivers single-digit millisecond performance at any scale.

**Key Features:**
- **Serverless** — No infrastructure to manage; scales automatically.
- **Performance** — Consistent <10ms latency, regardless of table size.
- **Flexible Schema** — No fixed schema; each item can have different attributes.
- **Primary Key** — Partition key (mandatory) + optional sort key.
- **Capacity Modes** — On-Demand (pay-per-request) or Provisioned (specify RCU/WCU).
- **Global Tables** — Multi-Region, multi-active replication.
- **DynamoDB Streams** — Capture real-time item changes; trigger Lambda.
- **DAX** — In-memory cache for DynamoDB, reducing read latency to microseconds.
- **Security** — Encryption at rest, IAM policies, VPC endpoints.

**Use Cases:** Gaming leaderboards, IoT data, session management, e-commerce carts, real-time analytics.

---

### e. Route 53

**Amazon Route 53** is a scalable and highly available **Domain Name System (DNS)** web service.

**Three Main Functions:**
1. **Domain Registration** — Purchase and manage domain names directly from AWS.
2. **DNS Routing** — Resolve domain names to IP addresses. Supports multiple routing policies:
   - **Simple** — Single resource mapping.
   - **Weighted** — Distribute traffic by percentage.
   - **Latency-Based** — Route to the lowest-latency region.
   - **Failover** — Active-passive failover.
   - **Geolocation** — Route based on user's geographic location.
   - **Multi-Value Answer** — Return multiple healthy IPs.
3. **Health Checks** — Monitor the health of endpoints and automatically route traffic away from unhealthy ones.

**Key Features:**
- 100% Availability SLA.
- Integrates with ELB, S3, CloudFront, and other AWS services.
- Supports public and private DNS (within VPCs).
- Named after **Port 53**, the standard DNS port.

---

### f. CloudTrail

**AWS CloudTrail** is a service for **governance, compliance, operational auditing, and risk auditing** of your AWS account.

**What it Does:**
- Records **API calls** made in your account — from the console, CLI, SDKs, and other AWS services.
- Each log entry (event) includes: who made the call, when, from which IP, what action, on which resource, and the result.

**Types of Events:**
| Type | Description |
|---|---|
| **Management Events** | Operations on resources (e.g., creating EC2, modifying IAM) — enabled by default |
| **Data Events** | Operations on data within resources (e.g., S3 GetObject, Lambda Invoke) — must be explicitly enabled |
| **Insights Events** | Detects unusual activity in your account (e.g., spike in API calls) |

**Key Features:**
- Logs are stored in **S3 buckets** for long-term retention.
- Can send events to **CloudWatch Logs** for real-time monitoring and alerting.
- Supports **multi-Region** and **organization-wide** trails.
- Always enabled — the last 90 days of management events are visible in the CloudTrail console for free.

**Use Cases:** Security investigation, compliance auditing, troubleshooting operational issues, detecting unauthorized access.
