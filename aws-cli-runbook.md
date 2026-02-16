# AWS Account & Credentials Runbook (Solo Account)

Purpose
It defines who can access AWS, how credentials are created, and how to verify access after changes.

---

### CLI Access Verification

Run locally:

    aws sts get-caller-identity

Expected result:
- Correct Account ID
- ARN references an IAM user (not root)
- No errors

If this fails, access keys were deleted or are invalid and must be recreated.

---

## 3. AWS CLI Installation (macOS)

Install:

    brew install awscli

Verify:

    aws --version

---

## 4. Creating Access Keys (Primary IAM User Only)

In the AWS Console:

1. IAM → Users → Primary IAM user
2. Security credentials
3. Create access key
4. Use case: CLI
5. Save (to secure location):
    - Access Key ID 
    - Secret Access Key

Note:
The secret access key is shown once only.

---
## 5. Configure AWS CLI Locally

Run:

    aws configure

Enter:
- AWS Access Key ID
- AWS Secret Access Key 
- Default region (example: us-west-2)
- Output format: json

This creates:
- ~/.aws/credentials
- ~/.aws/config

---

## 6. CLI Sanity Check (Afterwards)

Run:

    aws sts get-caller-identity

Expected ARN format:

    arn:aws:iam::<account-id>:user/<primary-user>

If the ARN shows root, stop and fix immediately.

---

## 7. Emergency Recovery Procedures

### If Primary IAM User Is Broken

1. Log in as root
2. Reset IAM user password
3. Create new access keys
4. Re-run aws configure

---

### If Root Is Inaccessible

- Use Recovery IAM user
- If needed, contact AWS Support (billing access required)
