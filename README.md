# Create S3 Buckets with Terraform

An Infrastructure as Code (IaC) project demonstrating how to provision, secure, configure, and upload files to an Amazon S3 bucket using **Terraform** and the **AWS CLI**.

---

## 📋 Table of Contents
- [Project Overview](#project-overview)
- [Architecture & Resources Created](#architecture--resources-created)
- [Prerequisites](#prerequisites)
- [Project Structure](#project-structure)
- [Step-by-Step Setup & Deployment](#step-by-step-setup--deployment)
- [Troubleshooting & Lessons Learned](#troubleshooting--lessons-learned)
- [Cleanup](#cleanup)

---

## 🎯 Project Overview
The goal of this project is to automate the creation and management of an Amazon S3 bucket without manually using the AWS Management Console. Using a declarative Terraform configuration (`main.tf`), this project defines the desired end-state of the cloud storage infrastructure, enforces strict public access controls, configures bucket versioning, and uploads a local image object directly to S3.

---

## 🏗️ Architecture & Resources Created
The `main.tf` configuration provisions the following AWS resources in the `us-east-1` region:

1. **`aws_s3_bucket.my_bucket`**: Provisions a globally unique S3 bucket (`nextwork-unique-bucket-mollancho-12121212`).
2. **`aws_s3_bucket_public_access_block.my_bucket_public`**: Secures the bucket by blocking all public ACLs, public bucket policies, and cross-account public access.
3. **`aws_s3_bucket_versioning.my_bucket_versioning`**: Configures versioning settings on the bucket (`Disabled` by default, easily toggled to `Enabled`).
4. **`aws_s3_object.image`**: Uploads a local file (`image.png`) into the provisioned S3 bucket.

---

## 🛠️ Prerequisites
Before running this project, ensure you have the following installed and configured:
* **AWS Account** with IAM permissions to manage S3 buckets and objects.
* **Terraform** (`v1.17.2` or later).
* **AWS CLI** configured with your IAM Access Key ID and Secret Access Key.

---

## 📁 Project Structure
```text
nextwork_terraform/
├── main.tf          # Main Terraform configuration defining provider and S3 resources
├── image.png        # Local sample image uploaded as an S3 object
└── README.md        # Project documentation
```

---

## 🚀 Step-by-Step Setup & Deployment

### 1. Clone the Repository
```bash
git clone https://github.com
cd S3-Buckets-with-Terraform
```

### 2. Configure AWS Credentials
Authenticate your terminal session with AWS using the AWS CLI:
```bash
aws configure
```
Enter your **AWS Access Key ID**, **AWS Secret Access Key**, default region (`us-east-1`), and output format (`None`).

> **⚠️ Security Note:** Never commit your AWS Access Keys, `.terraform/` directory, or `*.tfstate` files to GitHub.

### 3. Prepare Your Local Asset
Ensure a file named `image.png` exists in the root of your project directory (or update the `source` path inside `main.tf`).
```bash
touch image.png
```

### 4. Initialize, Plan, and Apply
Run the core Terraform workflow in sequence:

1. **Initialize the working directory** (downloads the `hashicorp/aws` provider plugin):
   ```bash
   terraform init
   ```
2. **Preview the execution plan** (validates syntax and previews infrastructure changes):
   ```bash
   terraform plan
   ```
3. **Provision the infrastructure** (creates the S3 bucket, security blocks, versioning, and uploads the object):
   ```bash
   terraform apply
   ```
   Type `yes` when prompted to confirm.

---

## 💡 Troubleshooting & Lessons Learned
* **Credential Validation (`SignatureDoesNotMatch`)**: Running `terraform plan` without properly configured IAM credentials triggers an `STS: GetCallerIdentity` 403 error. Re-verifying the AWS Secret Access Key via `aws configure` resolves authentication issues.
* **Missing Local File (`no such file or directory`)**: Terraform requires local files referenced in `aws_s3_object` (`source = "image.png"`) to exist before running `terraform apply`. Because Terraform is idempotent, re-running `terraform apply` after adding the missing file safely skips already-created resources and uploads only the pending S3 object.

---

## 🧹 Cleanup
To avoid ongoing AWS storage charges, destroy all provisioned resources when finished:
```bash
terraform destroy
```
Type `yes` when prompted to confirm deletion.
