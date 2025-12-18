# AWS S3 Integration Setup Guide

This guide explains how to set up AWS S3 integration for the workflow framework.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Getting AWS Credentials](#getting-aws-credentials)
3. [Environment Configuration](#environment-configuration)
4. [Installation](#installation)
5. [Usage Examples](#usage-examples)
6. [Troubleshooting](#troubleshooting)

---

## Prerequisites

- AWS Account (create one at https://aws.amazon.com)
- S3 bucket created (we'll use `matt-mcm` as an example)
- Python 3.10 or higher

---

## Getting AWS Credentials

### Step 1: Create an IAM User

1. Log in to the [AWS Console](https://console.aws.amazon.com)
2. Navigate to **IAM** (Identity and Access Management)
3. Click **Users** → **Add users**
4. Enter a username (e.g., `workflow-s3-user`)
5. Select **Access key - Programmatic access**
6. Click **Next: Permissions**

### Step 2: Set Permissions

**Option A: Full S3 Access (Simple)**
1. Click **Attach existing policies directly**
2. Search for and select `AmazonS3FullAccess`
3. Click **Next: Tags** → **Next: Review** → **Create user**

**Option B: Restricted Access (Recommended for Production)**
1. Click **Create policy**
2. Use this JSON policy (replace `matt-mcm` with your bucket name):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:DeleteObject",
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::matt-mcm",
                "arn:aws:s3:::matt-mcm/*"
            ]
        }
    ]
}
```

3. Name it `WorkflowS3Access` and create it
4. Go back to user creation and attach this policy

### Step 3: Save Your Credentials

After creating the user, you'll see:
- **Access Key ID** (e.g., `AKIAIOSFODNN7EXAMPLE`)
- **Secret Access Key** (e.g., `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`)

**⚠️ IMPORTANT:** Save these credentials immediately - you won't be able to see the secret key again!

---

## Environment Configuration

### Step 1: Update `.env` File

Edit the `.env` file in your project root:

```bash
# AWS / S3 Configuration
AWS_ACCESS_KEY_ID=your-access-key-here
AWS_SECRET_ACCESS_KEY=your-secret-key-here
AWS_DEFAULT_REGION=us-east-2
AWS_S3_BUCKET=matt-mcm
```

Replace:
- `your-access-key-here` with your actual Access Key ID
- `your-secret-key-here` with your actual Secret Access Key
- `us-east-2` with your bucket's region (Ohio is `us-east-2`)
- `matt-mcm` with your bucket name

### Step 2: Verify `.env` is Gitignored

The `.gitignore` file should contain:

```
.env
.env.local
*.env
```

This prevents accidentally committing your credentials to Git.

---

## Installation

### Install Dependencies

```bash
# Install boto3 and click
pip install -r app/workflow/requirements.txt

# Or install just these packages
pip install boto3 click
```

### Verify Installation

```bash
python -c "import boto3; print(boto3.__version__)"
python -c "import click; print(click.__version__)"
```

---

## Usage Examples

### Python API Usage

#### Upload a File

```python
from app.utils.s3_storage import save_to_s3

# Upload a file
s3_uri = save_to_s3(
    local_path="data.json",
    s3_key="results/data.json"  # Optional: defaults to filename
)
print(f"Uploaded to: {s3_uri}")
```

#### Upload JSON Data

```python
from app.utils.s3_storage import save_json_to_s3

# Upload Python dict as JSON
data = {
    "forecast": "result",
    "probability": 0.75,
    "timestamp": "2025-12-17"
}

s3_uri = save_json_to_s3(
    data=data,
    s3_key="forecasts/2025-12-17.json"
)
```

#### Download a File

```python
from app.utils.s3_storage import download_from_s3

# Download from S3
local_path = download_from_s3(
    s3_key="results/data.json",
    local_path="./downloads/data.json"
)
```

#### List Files

```python
from app.utils.s3_storage import list_s3_files

# List all files
files = list_s3_files()

# List files in a folder
files = list_s3_files(prefix="results/")

for file in files:
    print(f"{file['Key']} - {file['Size']} bytes")
```

#### Using the S3Client Class

```python
from app.utils.s3_storage import S3Client

# Create client
client = S3Client()

# Upload with metadata
client.upload_file(
    local_path="report.pdf",
    s3_key="reports/2025/report.pdf",
    metadata={"version": "1.0", "author": "matt"}
)

# Check if file exists
if client.file_exists("reports/2025/report.pdf"):
    print("File exists!")

# Delete a file
client.delete_file("old/deprecated.json")
```

---

### CLI Usage

#### Upload a File

```bash
# Upload with default key (filename)
python -m app.cli s3 upload data.json

# Upload with custom S3 key
python -m app.cli s3 upload data.json --key results/data.json

# Upload to different bucket
python -m app.cli s3 upload data.json --bucket my-other-bucket

# Upload with metadata
python -m app.cli s3 upload data.json -m version=1.0 -m author=matt
```

#### Download a File

```bash
# Download to current directory
python -m app.cli s3 download results/data.json

# Download to specific path
python -m app.cli s3 download results/data.json --output ./downloads/data.json

# Download from different bucket
python -m app.cli s3 download results/data.json --bucket my-other-bucket
```

#### List Files

```bash
# List all files (table format)
python -m app.cli s3 list

# List files in a folder
python -m app.cli s3 list --prefix results/

# List as simple list of URIs
python -m app.cli s3 list --format list

# List as JSON
python -m app.cli s3 list --format json

# Limit number of files
python -m app.cli s3 list --max-keys 100
```

#### Check if File Exists

```bash
python -m app.cli s3 exists results/data.json
# Exit code: 0 if exists, 1 if not
```

#### Delete a File

```bash
python -m app.cli s3 delete results/old_data.json
# Prompts for confirmation
```

---

## Troubleshooting

### Error: "AWS credentials not found"

**Problem:** boto3 can't find your credentials.

**Solution:**
1. Verify `.env` file exists in project root
2. Check that `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` are set
3. Ensure no typos in the variable names
4. Try running from project root directory

### Error: "Bucket name must be provided"

**Problem:** No bucket name configured.

**Solution:**
Add `AWS_S3_BUCKET=your-bucket-name` to `.env` file

### Error: "Access Denied"

**Problem:** IAM user doesn't have permission for the operation.

**Solution:**
1. Verify IAM policy allows the operation (e.g., `s3:PutObject` for uploads)
2. Check that the bucket name in the policy matches your bucket
3. Wait a few minutes for IAM changes to propagate

### Error: "The specified bucket does not exist"

**Problem:** Bucket name is wrong or doesn't exist.

**Solution:**
1. Check bucket name in AWS Console
2. Verify `AWS_S3_BUCKET` in `.env` matches exactly
3. Ensure you're using the correct region

### Files Upload but Don't Appear in Console

**Problem:** Wrong region selected in AWS Console.

**Solution:**
1. Check region dropdown in AWS Console (top right)
2. Switch to the region specified in `AWS_DEFAULT_REGION` (e.g., `us-east-2`)

---

## Security Best Practices

1. **Never commit `.env` to Git** - it's in `.gitignore` for a reason
2. **Use restrictive IAM policies** - only grant necessary permissions
3. **Rotate credentials regularly** - create new access keys periodically
4. **Use different credentials for dev/prod** - separate AWS accounts if possible
5. **Monitor S3 access logs** - enable logging for audit trails

---

## Additional Resources

- [AWS S3 Documentation](https://docs.aws.amazon.com/s3/)
- [boto3 Documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- [IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)

---

For questions or issues, please check the main [README.md](../README.md) or open an issue in the repository.
