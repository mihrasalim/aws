# AWS S3 — Buckets, Versioning, Lifecycle Policies & Static Website Hosting

Amazon S3 (Simple Storage Service) is an object storage service provided by AWS. It lets you store and retrieve data from anywhere over the internet or through AWS services.

> **Highly important for DevOps.**

S3 is commonly used for:

- Storing images, videos, and documents
- Hosting static websites
- Storing backups
- Saving application logs
- Storing Terraform state files
- Hosting artifacts from CI/CD pipelines

---

## 1. S3 Buckets

### What is an S3 Bucket?

An S3 bucket is a container used to store objects (files) in Amazon S3. Think of it as a folder or storage container in the cloud.

### Example

Imagine you are building an e-commerce website. You can create a bucket called `mihras-ecommerce-assets`.

Inside that bucket, you can store:

```
mihras-ecommerce-assets/
├── images/
│   ├── laptop.jpg
│   ├── mobile.jpg
│   └── headphone.jpg
├── documents/
│   └── invoice.pdf
├── videos/
│   └── product-demo.mp4
└── index.html
```

### Important S3 concepts

| Term | Explanation |
|------|-------------|
| Bucket | Container for storing objects |
| Object | A file stored in S3 |
| Object Key | Unique identifier/path of an object inside a bucket |
| Region | AWS geographical location where the bucket is created |
| Storage Class | Determines storage cost and access characteristics |
| IAM Policy | Controls permissions |
| Bucket Policy | Resource-based policy for bucket access |

### S3 bucket naming rules

- Bucket names must be globally unique within the AWS partition
- Use lowercase letters
- Avoid spaces
- Names generally must be between 3 and 63 characters
- Bucket names cannot be changed after creation

Example: `devops-training-mihras-2026`

---

## 2. S3 Versioning

**Purpose:** data protection

### What is Versioning?

S3 Versioning keeps multiple versions of the same object in a bucket. It helps you recover files that are accidentally overwritten or deleted.

### Real-world example

Suppose you upload a file called `index.html`.

Initially:

```
index.html → Version 1
```

You edit the file and upload it again:

```
index.html → Version 2 (Current)
index.html → Version 1 (Previous)
```

If you accidentally upload incorrect code, you can restore Version 1.

```mermaid
flowchart LR
    A[Upload index.html] --> B[Version 1]
    B --> C[Upload modified index.html]
    C --> D[Version 2 becomes current]
    D --> E[Version 1 retained]
    E --> F[Restore Version 1]
```

### What happens when you delete a file?

In a versioning-enabled bucket, a normal delete request usually creates a **Delete Marker**. The previous object version remains available for recovery.

> **Important:** Permanently deleting a specific version ID removes that version and is not recoverable through versioning alone.

### Versioning states

| State | Explanation |
|-------|-------------|
| Unversioned | Default state; does not retain multiple versions |
| Enabled | Stores versions for new object writes |
| Suspended | Stops creating new unique versions in the usual way, but previously stored versions remain |

> Once versioning has been enabled on a bucket, you cannot return it to the unversioned state; you can only suspend it.

### How to enable versioning in the AWS Console

1. Open the AWS Console
2. Search for **S3**
3. Select your bucket
4. Open the **Properties** tab
5. Find **Bucket Versioning**
6. Click **Edit**
7. Select **Enable**
8. Save changes

### AWS CLI commands

Enable versioning:

```bash
aws s3api put-bucket-versioning \
  --bucket my-devops-bucket \
  --versioning-configuration Status=Enabled
```

Check versioning:

```bash
aws s3api get-bucket-versioning \
  --bucket my-devops-bucket
```

List object versions:

```bash
aws s3api list-object-versions \
  --bucket my-devops-bucket
```

---

## 3. S3 Lifecycle Policies

**Purpose:** cost optimization

### What is a Lifecycle Policy?

An S3 Lifecycle Policy is a set of rules that automatically manages objects throughout their lifetime. It can:

- Move objects to cheaper storage classes
- Delete objects after a specified period
- Manage old versions of objects
- Reduce storage costs

### Real-world example

Imagine you store application logs in S3.

| Object age | Action |
|------------|--------|
| 0–30 days | Keep in S3 Standard |
| After 30 days | Move to S3 Standard-IA |
| After 90 days | Move to S3 Glacier Flexible Retrieval |
| After 365 days | Delete (if retention policy allows) |

```mermaid
flowchart LR
    A[Application Logs Uploaded] --> B[S3 Standard]
    B -->|30 days| C[S3 Standard-IA]
    C -->|90 days| D[S3 Glacier Flexible Retrieval]
    D -->|365 days| E[Expiration / Deletion]
```

> **Note:** This is an example rule. Storage class transitions have minimum-duration and cost considerations. Actual timing depends on the configured rule and object eligibility.

### S3 Storage Classes

| Storage Class | Best Use |
|---------------|----------|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Access patterns that change |
| S3 Standard-IA | Infrequently accessed data |
| S3 One Zone-IA | Infrequent access, single AZ |
| S3 Glacier Instant Retrieval | Archive data needing instant retrieval |
| S3 Glacier Flexible Retrieval | Archive data with retrieval delay |
| S3 Glacier Deep Archive | Long-term archival |

### Lifecycle Policy types

**Transition Action** — moves an object from one storage class to another.
Example: S3 Standard → S3 Glacier.

**Expiration Action** — expires objects after a specified time.
Example: delete logs after 365 days.

**Noncurrent Version Expiration** — permanently deletes older versions after a retention period.
Example: delete noncurrent versions after 60 days.

### How to create a Lifecycle Policy

1. Open the S3 Console
2. Select your bucket
3. Go to **Management**
4. Select **Lifecycle rules**
5. Click **Create lifecycle rule**
6. Enter a rule name, e.g. `archive-old-logs`
7. Choose a filter such as the prefix `logs/`
8. Select transition or expiration actions
9. Configure the number of days
10. Create the rule

S3 Lifecycle rules support filters such as prefixes and object tags.

---

## 4. S3 Static Website Hosting

**Purpose:** web hosting

### What is Static Website Hosting?

Static Website Hosting lets you host a website using files stored in an S3 bucket. You do not need an EC2 instance or a web server such as Apache or Nginx for basic static hosting.

### What is a static website?

A static website consists of files such as:

- HTML
- CSS
- JavaScript
- Images
- Fonts

Example:

```
portfolio/
├── index.html
├── style.css
├── script.js
└── images/
    └── profile.png
```

### Architecture

```mermaid
flowchart LR
    U[User / Browser] --> W[S3 Website Endpoint]
    W --> B[S3 Bucket]
    B --> F1[index.html]
    B --> F2[style.css]
    B --> F3[script.js]
    B --> F4[images]
```

When a user visits the website:

1. The browser sends an HTTP request
2. S3 receives the request through the website endpoint
3. S3 returns the `index.html` file
4. The browser loads CSS, JavaScript, and images
5. The website is displayed to the user

---

## 5. Practical Demo — Host a Website in S3

### Step 1: Create a bucket

- Open the AWS Console
- Search **S3**
- Click **Create bucket**
- Bucket name: `mihras-static-website-demo-2026` (must be globally unique)
- Select your AWS Region
- For a direct public S3 website, configure public access appropriately

### Step 2: Create website files

Create an `index.html` file:

```html
<!DOCTYPE html>
<html>
<head>
    <title>DevOps Training</title>
</head>
<body>
    <h1>Welcome to DevOps Training</h1>
    <p>Hosted using Amazon S3 Static Website Hosting.</p>
</body>
</html>
```

### Step 3: Upload the file

Upload `index.html` to the S3 bucket.

### Step 4: Enable Static Website Hosting

1. Select the bucket
2. Click **Properties**
3. Scroll to **Static website hosting**
4. Click **Edit**
5. Select **Enable**
6. Choose **Host a static website**
7. Index document: `index.html`
8. Save changes

### Step 5: Configure public access

For a direct public S3 website endpoint, the objects must be publicly readable. A bucket policy can grant `s3:GetObject` access to the website files:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadForWebsite",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

Replace `YOUR-BUCKET-NAME` with your actual bucket name.

**Important security notes:**

- This policy makes the objects publicly readable
- You must also configure S3 Block Public Access appropriately for this public hosting approach
- Never store passwords, secrets, private files, or sensitive information in this public bucket
- For production websites, a common best practice is to use **CloudFront with a private S3 bucket and Origin Access Control (OAC)** rather than exposing the bucket publicly

### Step 6: Access the website

S3 provides a **Website Endpoint** under the bucket's Static website hosting properties. The endpoint has a format similar to:

```
http://BUCKET-NAME.s3-website-REGION.amazonaws.com
```

Open that endpoint in a browser and your website should display.

> S3 website endpoints support HTTP, not HTTPS directly. CloudFront can provide HTTPS.

---

## 6. S3 Concepts — Quick Comparison

| Feature | Purpose |
|---------|---------|
| S3 Bucket | Stores files and objects |
| Versioning | Keeps previous versions of objects |
| Lifecycle Policy | Automatically moves or deletes objects |
| Static Website Hosting | Hosts HTML/CSS/JS websites |
| Bucket Policy | Controls access to bucket objects |
| CloudFront | CDN for faster, secure website delivery |
