# AWS IAM – Explained for Complete Beginners

*Beginner-friendly classroom explanation*

Imagine you are teaching AWS to students who have never used cloud computing before.

Before explaining IAM, tell them this:

> "Imagine you are working in a company. The company has an AWS account where it stores files, runs servers, and hosts applications. Not every employee should have permission to do everything. IAM helps the company control who can access what."

---

## 1. What is IAM?

IAM stands for **Identity and Access Management**.

In simple words:

> IAM is a security service in AWS that controls who can access AWS and what they are allowed to do.

Let's take a real-world example. Imagine a college.

In a college:

- Principal can access all departments.
- Teachers can access their classrooms.
- Students can access only their learning materials.
- Lab assistants can manage computers.

Everyone has different permissions. AWS IAM works in a similar way.

| College | AWS IAM |
|---|---|
| Principal | Administrator |
| Teacher | IAM User |
| Department | IAM Group |
| Permission rules | IAM Policy |
| Temporary authority | IAM Role |

Now let's understand each topic one by one.

---

## 2. IAM Policies (JSON)

### What is a Policy?

A policy is simply a **permission document**.

Imagine a teacher tells a student:

> "You can enter the computer lab, but you cannot enter the principal's office."

This is a permission rule. In AWS, we write permission rules using JSON.

### What is JSON?

JSON is a format used to store and organize information.

Example:

```json
{
  "name": "Mihras",
  "role": "DevOps Trainer",
  "department": "IT"
}
```

Explain to students:

- `name` is the field.
- `Mihras` is the value.
- `role` describes the job.
- Curly braces `{}` contain the information.

AWS uses JSON to define permissions.

### Example: Allow a user to read S3 files

Imagine AWS S3 is a storage room. A student can view and download files, but cannot delete files.

Policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::mybucket/*"
    }
  ]
}
```

Let's explain it in the simplest way.

#### Version

```json
"Version": "2012-10-17"
```

This is the version of the policy language. It is **not** the date when the policy was created.

#### Effect

```json
"Effect": "Allow"
```

Effect means whether the action is allowed or denied. There are two values:

- **Allow** = Permission granted.
- **Deny** = Permission blocked.

Example:

```json
"Effect": "Deny"
```

This means the action is not permitted.

#### Action

```json
"Action": "s3:GetObject"
```

Action means **what** the user can do. For example:

| Action | Simple meaning |
|---|---|
| `s3:GetObject` | Download a file |
| `s3:PutObject` | Upload a file |
| `s3:DeleteObject` | Delete a file |
| `s3:ListBucket` | View the list of files |
| `ec2:StartInstances` | Start a server |
| `ec2:StopInstances` | Stop a server |

#### Resource

```json
"Resource": "arn:aws:s3:::mybucket/*"
```

Resource means **where** the user can perform the action. Here:

- `mybucket` is the S3 bucket.
- `*` means all objects inside that bucket.

### Easy way to remember a JSON Policy

```
IAM Policy = Permission Rule
Effect + Action + Resource

Allow + Download + Files in mybucket
```

---

## 3. IAM Groups

### What is an IAM Group?

An IAM Group is a **collection of IAM Users**.

Imagine you are a trainer in an IT institute. You have 20 students. All students need permission to access the AWS training S3 bucket. Instead of giving permission to each student individually, you create one group.

Example:

```
DevOps Students Group
Permission: S3 Read Only

├── Student 1
├── Student 2
└── Student 3
```

All students receive the permissions attached to the group.

### Real-world company example

A company has:

- 10 Developers
- 5 DevOps Engineers
- 2 Administrators

You can create three groups:

| Group | Permission |
|---|---|
| Developers | Access to development resources |
| DevOps | Manage infrastructure |
| Administrators | Administrative access |

### Advantages of IAM Groups

1. Easy to manage users.
2. Saves time.
3. Permissions can be managed centrally.
4. When a new employee joins, add them to the correct group.

> **Important:** An IAM Group contains users. It does not contain other groups or roles.

---

## 4. IAM Roles

### What is an IAM Role?

An IAM Role is an identity that provides **temporary permissions** to a trusted entity.

Imagine you have a house. You give your friend a temporary key to enter your house while you are away. The key works only for a limited period.

An IAM Role works similarly: a trusted entity assumes the role and receives temporary credentials.

### AWS Example: EC2 accessing S3

- EC2 is a virtual server.
- S3 is a storage service.
- EC2 needs to download a file from S3.

**Question:** How can EC2 access S3 securely?

**Answer:** Assign an IAM Role to EC2.

The process:

1. Create an IAM Role.
2. Give the role S3 read permission.
3. Assign the role to EC2.
4. EC2 receives temporary credentials.
5. EC2 can read files from S3.

### Why use IAM Roles?

**Without a role:** You might store permanent access keys inside the server. This is risky.

**With a role:** AWS provides temporary credentials automatically to the authorized workload.

Remember this:

- **IAM User** = A person or identity
- **IAM Role** = Temporary permissions that a trusted entity can assume

### IAM User vs IAM Role

| IAM User | IAM Role |
|---|---|
| Represents a user or identity | Provides assumable permissions |
| May have permanent access keys | Uses temporary credentials when assumed |
| Often used for individual access | Often used for AWS services |
| Example: DevOps Engineer | Example: EC2 accessing S3 |

---

## 5. CLI Access Keys

### First, what is AWS CLI?

CLI stands for **Command Line Interface**. It means controlling AWS using commands in a terminal.

For example, you can start an EC2 instance using a command instead of opening the AWS Console.

```bash
aws ec2 start-instances --instance-ids i-1234567890abcdef0
```

### What are Access Keys?

Access Keys are credentials that allow **programmatic access** to AWS.

Imagine you have an AWS account and you want to access AWS from your Ubuntu terminal. AWS needs to verify your identity. An access key pair can be used for this purpose.

There are two parts:

- **Access Key ID** – Identifies the access key.
- **Secret Access Key** – Secret credential used to sign AWS requests.

Think of it like this:

- Access Key ID = Username
- Secret Access Key = Password-like secret

*This is an analogy, not a literal username/password login.*

### How to configure AWS CLI

**Step 1: Install AWS CLI**

On Ubuntu, AWS CLI v2 can be installed using the official AWS installation instructions.

Check installation:

```bash
aws --version
```

**Step 2: Configure AWS CLI**

```bash
aws configure
```

It asks for:

```
AWS Access Key ID:
AWS Secret Access Key:
Default region name:
Default output format:
```

Example:

```
AWS Access Key ID: YOUR_ACCESS_KEY
AWS Secret Access Key: YOUR_SECRET_KEY
Default region name: ap-south-1
Default output format: json
```

**Step 3: Verify the identity**

```bash
aws sts get-caller-identity
```

This command shows which AWS identity your CLI is using.

**Step 4: List S3 buckets**

```bash
aws s3 ls
```

If you have permission, AWS will display the buckets.

---

## 6. Connect All Four Topics Together

This is the most important part of your class.

Imagine a company hires a new DevOps Engineer. The company follows this process:

1. **Create IAM User** – Create a user named `devops-user`.
2. **Create IAM Group** – Create a group named `DevOps-Team`.
3. **Create IAM Policy** – Allow the required EC2 and S3 actions.
4. **Attach Policy to Group** – The group receives the permissions.
5. **Add User to Group** – The DevOps user inherits the group's permissions.
6. **Configure CLI Access** – The user can access AWS using an approved authentication method.
7. **Use IAM Role for EC2** – The EC2 server gets temporary permissions to access S3 securely.

---

## Final Revision

| Concept | Key question it answers |
|---|---|
| **IAM User** | Who is accessing AWS? |
| **IAM Group** | Which users share permissions? |
| **IAM Policy** | What actions are allowed? |
| **IAM Role** | What permissions can a trusted entity assume? |
| **CLI Access Keys** | How can the CLI authenticate using credentials? |
