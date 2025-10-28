# Google Cloud Account Setup Plan
## For AlphaFold 3 Cluster Deployment - Dry Run

**Purpose**: This document outlines the complete account setup procedure for a test GCP account before implementing in the production kamounlab account.

---

## Phase 1: Account Creation & Initial Setup

### 1.1 Create Google Cloud Account
**Requirements**:
- Google account (Gmail or Google Workspace)
- Valid payment method (credit card) for identity verification
- Phone number for verification

**Steps**:
1. Navigate to https://cloud.google.com/
2. Click "Get started for free" or "Console"
3. Sign in with Google account
4. Complete account verification
5. Accept Terms of Service

**New Account Benefits**:
- $300 free credits (90-day expiration) for new GCP accounts
- Good for testing without spending real money
- Note: Some GPU quotas may be restricted on new accounts

**Decision Point**:
- For dry run: Create personal Google account or use existing one
- For production: Will use existing kamounlab account

---

## Phase 2: Billing Setup

### 2.1 Configure Billing Account
**Steps**:
1. Navigate to Billing section in GCP Console
2. Create billing account
3. Add payment method (required even with free credits)
4. Set up billing alerts to avoid unexpected charges

### 2.2 Budget and Alerts Configuration
**Recommended for Dry Run**:
- Set budget limit: $50-100 (conservative for testing)
- Create alerts at: 50%, 75%, 90%, 100% of budget
- Configure email notifications

**Budget Alert Thresholds**:
```
Alert at $25  (50%) - First warning
Alert at $37  (75%) - Review usage
Alert at $45  (90%) - Critical warning
Alert at $50 (100%) - Stop/evaluate immediately
```

**For Production (kamounlab account)**:
- Budget will be ~$200,000
- More granular monitoring required
- Consider using committed use discounts for GPUs

---

## Phase 3: Project Setup

### 3.1 Create Project
**Steps**:
1. Go to Console → Select project dropdown → New Project
2. Project name: `af3-cluster-test` (or similar)
3. Organization: None (for personal account) or your organization
4. Location: No organization (for test) or appropriate folder
5. Note the Project ID (auto-generated, globally unique)

**Naming Convention**:
- Test: `af3-cluster-test-[initials]`
- Production: `af3-cluster-kamounlab-prod`

### 3.2 Link Billing to Project
1. Select project
2. Navigate to Billing
3. Link billing account created in Phase 2

---

## Phase 4: Enable Required APIs

### 4.1 Core APIs (Required)
Enable these APIs via Console or gcloud:

```bash
gcloud services enable compute.googleapis.com
gcloud services enable storage.googleapis.com
gcloud services enable cloudresourcemanager.googleapis.com
gcloud services enable iam.googleapis.com
gcloud services enable serviceusage.googleapis.com
```

**APIs Needed**:
1. **Compute Engine API** - For VM instances
2. **Cloud Storage API** - For database and results storage
3. **Cloud Resource Manager API** - For project management
4. **IAM API** - For permissions management
5. **Service Usage API** - For enabling other services

### 4.2 Additional APIs (Likely Needed)
```bash
gcloud services enable file.googleapis.com          # Filestore (if using NFS)
gcloud services enable logging.googleapis.com       # Cloud Logging
gcloud services enable monitoring.googleapis.com    # Cloud Monitoring
gcloud services enable deploymentmanager.googleapis.com  # Deployment Manager
```

---

## Phase 5: Quota Requests

### 5.1 Understanding Quotas
GCP limits resource usage through quotas to prevent abuse and manage capacity. New accounts often have low quotas that must be increased.

### 5.2 Required Quotas for AF3 Cluster

**Based on af3-slurm blueprint requirements**:

#### CPU Quotas (per region):
- **C3D CPUs**: 540 cores (3 × c3d-highmem-180)
  - Used for data pipeline (database searches)
  - High-memory nodes for parallel Jackhmmer searches

#### GPU Quotas (per region):
- **NVIDIA A100 GPUs**: 10 GPUs
  - Machine types: a2-highgpu-1g, a2-ultragpu-1g
  - For structure prediction inference

- **NVIDIA L4 GPUs**: 10 GPUs (alternative/testing)
  - Machine type: g2-standard-4 or g2-standard-8
  - Lower cost option for testing

- **NVIDIA H100 GPUs**: 10 GPUs (optional, premium)
  - Machine type: a3-highgpu-8g
  - Best performance, highest cost

#### Storage Quotas:
- **Persistent Disk SSD**: 10 TB
- **Cloud Storage**: Unlimited (standard)

#### Networking:
- **In-use IP addresses**: 50
- **Forwarding rules**: 10

### 5.3 Quota Request Process

**Check Current Quotas**:
1. Console → IAM & Admin → Quotas
2. Filter by region (e.g., us-central1)
3. Search for specific resources (e.g., "GPUs all regions")

**Request Quota Increases**:
1. Select the quota to increase
2. Click "Edit Quotas"
3. Enter new limit
4. Provide justification (be specific):

**Example Justification**:
```
Request: Increase NVIDIA A100 GPUs in us-central1 from 0 to 10

Justification:
Running high-throughput AlphaFold 3 protein structure prediction
cluster for academic research. Require A100 GPUs for inference
workload. Using autoscaling Slurm cluster via GCP Cluster Toolkit.
Batch processing of structural biology predictions for non-commercial
research purposes.
```

**Expected Timeline**:
- Automatic approval: Minutes to hours (small increases)
- Manual review: 2-5 business days (large increases, GPUs)
- May require email/phone verification for new accounts

**Test Account Strategy**:
- Start with minimal quotas (1-2 GPUs) for initial testing
- Request full quotas only if needed for realistic testing
- For dry run, may not need full production quotas

### 5.4 Region Selection

**Recommended Regions for AF3 Workload**:
1. **us-central1** (Iowa) - Good GPU availability, moderate cost
2. **us-east4** (Virginia) - Good availability
3. **europe-west4** (Netherlands) - EU option

**Considerations**:
- GPU availability varies by region
- Quota requests are per-region
- Cost varies slightly by region
- Data egress costs if transferring results out

**Decision**: Choose one region for dry run to simplify quota management

---

## Phase 6: IAM Setup

### 6.1 Service Accounts

**Why Needed**:
- Cluster Toolkit deploys resources using service accounts
- VMs run with service account credentials
- Separates permissions from user accounts

**Required Service Accounts**:

1. **Terraform Service Account** (for deployment)
   - Role: Editor or custom role with compute/storage permissions
   - Used by: Cluster Toolkit deployment process

2. **Compute Service Account** (for VMs)
   - Role: Compute Instance Admin, Storage Admin
   - Used by: Slurm nodes accessing storage/databases

**Creation Steps**:
```bash
# Create Terraform service account
gcloud iam service-accounts create terraform-sa \
    --display-name="Terraform Deployment Account"

# Grant necessary roles
gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:terraform-sa@PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/editor"

# Create compute service account
gcloud iam service-accounts create slurm-compute-sa \
    --display-name="Slurm Compute Nodes"

gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:slurm-compute-sa@PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/compute.instanceAdmin.v1"

gcloud projects add-iam-policy-binding PROJECT_ID \
    --member="serviceAccount:slurm-compute-sa@PROJECT_ID.iam.gserviceaccount.com" \
    --role="roles/storage.objectAdmin"
```

### 6.2 User Permissions

**For Test Account** (single user):
- User account: Owner role (full access)
- Simple for testing

**For Production** (team access):
- PI/Lead: Project Owner
- Researchers: Compute Instance Admin, Storage Object Admin
- Billing admin: Billing Account Administrator
- Principle of least privilege

---

## Phase 7: Local Tool Installation

### 7.1 Install Google Cloud SDK (gcloud CLI)

**macOS** (current platform):
```bash
# Download and install
curl https://sdk.cloud.google.com | bash

# Restart shell
exec -l $SHELL

# Verify installation
gcloud version
```

**Initialize gcloud**:
```bash
gcloud init

# Follow prompts:
# - Login with Google account
# - Select project
# - Set default region/zone
```

**Configure defaults**:
```bash
gcloud config set project PROJECT_ID
gcloud config set compute/region us-central1
gcloud config set compute/zone us-central1-a
```

### 7.2 Install Terraform

**macOS**:
```bash
# Using Homebrew
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Verify
terraform version
```

**Alternative** (direct download):
- Download from: https://www.terraform.io/downloads
- Install to /usr/local/bin/

### 7.3 Install Git
```bash
# Check if already installed
git --version

# If not installed (macOS):
brew install git
```

### 7.4 Authenticate gcloud for Terraform
```bash
# Application default credentials
gcloud auth application-default login

# This creates credentials that Terraform can use
```

---

## Phase 8: Initial Validation

### 8.1 Verify Account Setup

**Checklist**:
```bash
# 1. Check gcloud configuration
gcloud config list

# 2. Verify project access
gcloud projects describe PROJECT_ID

# 3. Check enabled APIs
gcloud services list --enabled

# 4. Verify quotas
gcloud compute project-info describe --project=PROJECT_ID

# 5. Test compute access
gcloud compute zones list

# 6. Test storage access
gsutil ls  # Should return empty or list buckets
```

### 8.2 Create Test Resources (Optional)

**Minimal test to verify everything works**:
```bash
# Create a small test VM
gcloud compute instances create test-vm \
    --machine-type=e2-micro \
    --zone=us-central1-a \
    --image-family=ubuntu-2004-lts \
    --image-project=ubuntu-os-cloud

# SSH to test
gcloud compute ssh test-vm --zone=us-central1-a

# Delete when done
gcloud compute instances delete test-vm --zone=us-central1-a
```

### 8.3 Cost Monitoring Setup

**Create budget (via Console or gcloud)**:
1. Console → Billing → Budgets & alerts
2. Set amount and alert thresholds
3. Add email notifications

**Enable detailed billing export** (optional but recommended):
- Export billing data to BigQuery for analysis
- Helps understand costs during dry run

---

## Phase 9: Documentation & Handoff Preparation

### 9.1 Document Decisions Made

**Create record of**:
- Project ID and name
- Region/zone selected
- Quotas requested and approved
- Service accounts created
- Any issues encountered and solutions

### 9.2 Screenshot/Record Key Configurations

**Capture**:
- Quota request justifications (for reuse in production)
- Billing alert configurations
- IAM role assignments
- API enablement list

### 9.3 Differences Between Test and Production

**Track**:
- Smaller quotas in test vs. full quotas in production
- Personal account vs. kamounlab account
- Budget differences ($50-100 test vs. $200k production)
- Any security/compliance requirements for production

---

## Phase 10: Pre-Cluster Deployment Checklist

**Before proceeding to cluster build, verify**:

- [ ] GCP account created and accessible
- [ ] Billing configured with alerts
- [ ] Project created and billing linked
- [ ] All required APIs enabled
- [ ] Quota requests submitted (and ideally approved)
- [ ] Service accounts created with appropriate roles
- [ ] gcloud CLI installed and authenticated
- [ ] Terraform installed
- [ ] Git installed
- [ ] Default region/zone configured
- [ ] Test VM successfully created and deleted
- [ ] Cost monitoring enabled
- [ ] Documentation started for handoff

---

## Estimated Timeline

| Phase | Task | Est. Time |
|-------|------|-----------|
| 1 | Account creation | 15 minutes |
| 2 | Billing setup | 15 minutes |
| 3 | Project setup | 10 minutes |
| 4 | Enable APIs | 10 minutes |
| 5 | Quota requests | 30 min (+ 2-5 days wait) |
| 6 | IAM setup | 30 minutes |
| 7 | Tool installation | 30 minutes |
| 8 | Validation | 30 minutes |
| 9 | Documentation | 30 minutes |
| **Total Active Time** | **~3 hours** |
| **Total Calendar Time** | **3-7 days** (waiting for quotas) |

---

## Risk Considerations

### Test Account Risks
1. **Quota denials** - New accounts may have restricted GPU access
   - Mitigation: Provide detailed justification, consider using established account

2. **Cost overruns** - Forgetting to shut down resources
   - Mitigation: Strict budget alerts, daily checks

3. **Free credit expiration** - $300 credits expire in 90 days
   - Mitigation: Track activation date, plan timeline

### Production Account Risks
1. **Insufficient quota** - Delays in approval for large quotas
   - Mitigation: Request quotas weeks in advance

2. **Budget management** - $200k needs careful monitoring
   - Mitigation: Detailed cost tracking, autoscaling policies

3. **Security** - Shared account access
   - Mitigation: Proper IAM roles, audit logging

---

## Next Steps

After account setup completion:
1. Proceed to **Cluster Build Plan** (document 02)
2. Clone Cluster Toolkit repository
3. Configure af3-slurm blueprint
4. Deploy test cluster

---

## Questions to Resolve Before Production

1. Does kamounlab account already exist? If yes, skip account creation
2. Who will have billing admin access?
3. What is the organization structure (if any)?
4. Are there institutional security/compliance requirements?
5. Preferred region (US/EU/other)?
6. Timeline for quota approval in production account?
7. Support contacts at Google (if any via grant)?

---

**Document Version**: 1.0
**Created**: For AlphaFold 3 GCP deployment dry run
**Next Review**: After test account setup completion