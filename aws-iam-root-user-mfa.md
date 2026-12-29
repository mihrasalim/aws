# AWS IAM, Root User & MFA

**Topics:** IAM | Root User | IAM Users | MFA | Security Best Practices | Practical Demo

---

## Part 1: IAM and Identities

### 1. What is IAM in AWS?

AWS IAM stands for **Identity and Access Management**.

**Definition:** IAM is an AWS service that allows us to manage identities and control who can access AWS resources and what actions they are allowed to perform.

In simple words: *IAM is the security system of AWS that controls who can access what.*

**Real-life example: Company office**

Imagine a company with 100 employees:

- The CEO can access all departments.
- The HR manager can access employee records.
- The accountant can access financial records.
- A security guard can access the entrance security system.

Every employee has different permissions. AWS IAM works in a similar way.

| Company | AWS |
|---|---|
| CEO | Root user |
| Employee | IAM user |
| ID card | AWS credentials |
| Access permissions | IAM policies |
| Security verification | MFA |

**Why do we need IAM?**

Without IAM:

- Everyone might have excessive access.
- Resources could be deleted accidentally.
- Unauthorized users might access sensitive information.
- Security becomes difficult to manage.

IAM helps implement the **principle of least privilege**: give each identity only the permissions it needs.

---

### 2. What is the AWS Root User?

**Definition:** The AWS Root User is the identity created when you first create an AWS account. It is associated with the email address used to register the account and the account's original password.

**Example**

- Email: `admin@example.com`
- Password: Your account password
- AWS Account ID: `123456789012`

The identity associated with the original account email and password is the Root User.

> **Important:** The root user is **not** an IAM user. It exists separately from IAM users and roles.

**Root User characteristics**

1. Has unrestricted access to the AWS account by default.
2. Can access account-level and billing-related functions.
3. Can perform certain actions that IAM users and roles cannot.
4. Is not controlled by IAM policies in the same way as IAM users.
5. Should be protected using MFA.
6. Should not be used for everyday AWS administration.

**What can the Root User do?**

- Change account settings.
- Manage account-level security and credentials.
- Close the AWS account.
- Perform certain account-level tasks.
- Access billing and payment settings, subject to account configuration.

**Classroom example**

Tell students:

> "Imagine the root user is the owner of a company. The owner has the ultimate authority over the company. But the owner does not need to do every daily task personally."

Similarly, the AWS root user should be reserved for tasks that specifically require root access.

---

### 3. What is an IAM User?

**Definition:** An IAM User is an identity created inside an AWS account to represent a person or application that needs AWS access.

**Example**

Suppose you are managing an AWS account for a company. You create these IAM users:

| IAM User | Role | Access |
|---|---|---|
| mihras-admin | Administrator | Broad AWS administration |
| developer1 | Developer | Development resources |
| tester1 | Tester | Testing resources |
| trainee1 | Student | Limited lab resources |

Each user can have different permissions.

**IAM User characteristics**

- Created by the Root User or an authorized IAM administrator.
- Can have console access, programmatic access, or both, depending on setup.
- Permissions are assigned through IAM policies.
- Can be included in IAM groups.
- Can have MFA configured.
- Does not automatically have administrator permissions.

> **Important concept:** Creating an IAM user does not automatically give it permission to use EC2, S3, or other AWS services. Permissions must be granted.

---

### 4. Root User vs IAM User

| Feature | Root User | IAM User |
|---|---|---|
| Created when | AWS account is created | Created by an authorized identity |
| Identity | Account owner identity | Individual or application identity |
| Access | Full account access by default | Depends on permissions |
| Email | Account's original email | Can have its own username |
| Password | Account root password | Individual user password |
| MFA | Strongly recommended / required to configure | Recommended |
| Permissions | Unrestricted by default | Granted through policies |
| Daily usage | Avoid | Use only when appropriate |
| Can create IAM users? | Yes | Only if permitted |
| Can delete AWS account? | Yes, root-only account task | No, not as a normal IAM user |

**Important classroom point:** The root user is not simply an IAM user with `AdministratorAccess`. It is a separate identity with special account-level capabilities.

AWS recommends avoiding routine root-user usage. For workforce access, **AWS IAM Identity Center** and **IAM roles with temporary credentials** are generally preferred over creating long-term IAM users.

---

## Part 2: MFA (Multi-Factor Authentication)

### 5. What is MFA?

**Definition:** MFA stands for Multi-Factor Authentication. It adds an additional authentication factor to the normal sign-in process. Instead of relying only on a password, the user must also prove their identity using another factor.

**Why do we need MFA?**

Suppose a hacker discovers your AWS password.

**Without MFA:**

1. Hacker enters your email or username.
2. Hacker enters your password.
3. Hacker may access your AWS account.

**With MFA:**

1. Hacker enters your username.
2. Hacker enters your password.
3. AWS asks for an additional authentication factor.
4. Hacker cannot normally complete sign-in without that factor.

MFA provides an additional layer of protection.

---

### 6. How MFA works

```mermaid
flowchart TD
    A[User opens AWS Console] --> B[Enter Username / Email]
    B --> C[Enter Password]
    C --> D[AWS verifies password]
    D --> E[MFA challenge]
    E --> F[Enter MFA code or use security key]
    F --> G{Authentication successful?}
    G -- Yes --> H[Access AWS Console]
    G -- No --> I[Access denied]
```

**Real-life example:** Imagine your house has two locks.

- Lock 1: Main door key.
- Lock 2: Fingerprint verification.

Even if someone steals your key, they still need your fingerprint. This is the basic concept of MFA.

---

### 7. Types of MFA in AWS

1. **Virtual MFA Device** (common for labs)
   An authenticator application generates time-based one-time passwords (TOTP), usually six-digit codes.
   Examples: Google Authenticator, Microsoft Authenticator, Authy (where available).

2. **Hardware Security Key**
   A physical key used for authentication, such as a FIDO2 security key.
   Example: YubiKey.

3. **Hardware TOTP Token**
   A physical device that generates time-based numeric authentication codes.

4. **Passkeys**
   A modern authentication method using cryptographic credentials, sometimes unlocked with a fingerprint, face, or device PIN.

> **Trainer note:** For a beginner practical, a virtual authenticator app is often the easiest way to demonstrate MFA. AWS recommends phishing-resistant passkeys and security keys wherever possible.

---

## Part 3: Practicals

### 8. Practical: Enable MFA for the AWS Root User (Live Demo)

1. Open <https://aws.amazon.com/console/>
2. Sign in using the Root User email and password.
3. Open the account menu in the top-right corner.
4. Select **Security credentials**.
5. Find **Multi-factor authentication (MFA)**.
6. Select **Assign MFA device**.
7. Enter a device name.
8. Select an authenticator app or another supported MFA method.
9. If using an authenticator app, scan the QR code.
10. Enter the generated codes as prompted.
11. Complete the setup.

Now, whenever the root user signs in, AWS will require the configured MFA authentication factor.

> **Safety:** Do this only on an AWS training account you control. Keep the recovery email and phone number accessible, and consider registering a backup MFA device. Root MFA is required to be configured for AWS accounts, with AWS enforcing the registration flow.

---

### 9. Practical: Enable MFA for an IAM User

1. Sign in to AWS using an authorized administrative identity.
2. Search for **IAM**.
3. Click **Users**.
4. Select the IAM user.
5. Open the **Security credentials** tab.
6. Find **Multi-factor authentication (MFA)**.
7. Select **Assign MFA device**.
8. Enter the device name.
9. Choose the supported MFA type.
10. Configure and verify it.

After configuration, the IAM user will use MFA during sign-in according to the account's authentication settings.

---

## Part 4: Best Practices and Revision

### 10. IAM Security Best Practices

Explain these important points to students:

1. **Protect the Root User**
   - Enable MFA.
   - Do not share root credentials.
   - Avoid everyday root-user access.
   - Do not create root access keys for routine use.

2. **Apply Least Privilege**
   Give users only the permissions they require.

3. **Enable MFA**
   Add an extra layer of authentication to protect identities.

4. **Use IAM Groups**
   Group users with similar job responsibilities and assign permissions through groups.

5. **Prefer Temporary Credentials**
   Use IAM roles and temporary credentials for applications and workloads instead of long-term access keys wherever possible.

These align with AWS IAM security best practices.

---

### 11. Classroom Revision

| Question | Answer |
|---|---|
| What is IAM? | Identity and Access Management |
| What is the Root User? | Original AWS account identity with full access by default |
| What is an IAM User? | Identity created inside AWS for access |
| What is MFA? | Multi-Factor Authentication |
| Why enable MFA? | To provide additional authentication security |
| What is least privilege? | Give only required permissions |
| Should we use Root User daily? | No |
| What is a virtual MFA device? | An authenticator application that generates authentication codes |

### Suggested class flow (60-minute teaching session)

| Time | Topic |
|---|---|
| 0 min | IAM Introduction |
| 4 min | Root User |
| 8 min | IAM Users |
| 12 min | MFA Explanation |
| 16 min | Live Practical |

**One important point to tell your students:**

> "The Root User is the owner of the AWS account. IAM Users are identities created to access AWS with specific permissions. MFA protects these identities by adding another authentication factor."

---

## Official AWS References

- AWS Root User documentation
- IAM Security Best Practices
- AWS MFA documentation
