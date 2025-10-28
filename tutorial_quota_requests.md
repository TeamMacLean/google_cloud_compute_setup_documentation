# Tutorial: Requesting Resource Quotas
## AlphaFold 3 Cluster - Dry Run Documentation

**Completed**: 2025-10-28
**Project ID**: `af3-cluster-dryrun`
**Region**: us-central1

---

## What Are Quotas?

**Quotas are permission limits** on how many resources you can use in Google Cloud.

By default, new projects have **very low or zero quotas** for expensive resources like GPUs. This prevents accidental spending and abuse.

**Before you can create VMs with GPUs**, you must:
1. Request a quota increase
2. Provide justification for why you need the resources
3. Wait for Google to approve (typically 2-5 business days)

**You cannot skip this step.** If you try to deploy the cluster without approved quotas, deployment will fail.

---

## What Quotas Do We Need?

For AlphaFold 3 structure prediction (inference only, with precomputed MSAs):

**A2 GPU Instances**:
- These are machines with NVIDIA A100 GPUs attached
- Used for running the structure prediction
- When you request A2 quotas, you get:
  - GPUs (the graphics processors for computation)
  - CPUs (bundled with the GPU instances)
  - RAM (bundled with the GPU instances - **no separate quota needed**)

**What We're Requesting**:
- **A100 GPU quota**: 4 GPUs (for dry run testing)
- **A2 CPU quota**: CPUs that come with A2 instances

**What We're NOT Requesting**:
- C3D CPUs (high-memory CPU-only instances for MSA computation - not needed since we have precomputed MSAs)
- Separate RAM quota (RAM is automatically included with machine types)

---

## Important: Time Delays

⚠️ **Quota approval takes 2-5 business days** (sometimes longer for new accounts or large requests)

**Timeline**:
- Submit request: 5 minutes
- Wait for approval: 2-5 business days
- You'll receive email notification when approved or if more info needed

**Plan accordingly**: Request quotas early, then proceed with other setup tasks while waiting.

---

## Prerequisites

- Must have upgraded to full paid account in billing
- Project must be selected
- APIs must be enabled

---

## Accessing Quota Management

1. Main menu (☰) → **IAM and admin** → **Quotas and system limits**
2. Ensure correct project is selected

---

## Requesting NVIDIA A100 GPU Quota

### Steps:

1. In the filter box, enter: **"NVIDIA A100"**
2. Select: **`compute.googleapis.com/committed_nvidia_a100_80Gb_gpus`**
3. Enter region filter: **us-central1**
4. You will see one quota line displayed
5. Click the **3 vertical dots** at the end of the quota row
6. Select "Edit quota"
7. Enter number of GPUs required: **4** (for dry run)
8. Provide justification:

```
Request: Increase NVIDIA A100 GPUs in us-central1 from 0 to 4

Justification:
Running high-throughput AlphaFold 3 protein structure prediction
cluster for academic research. Require A100 GPUs for inference
workload. Using autoscaling Slurm cluster via GCP Cluster Toolkit.
Batch processing of structural biology predictions for non-commercial
research purposes.
```

9. Click **"Next"**
10. Click **"Submit request"**

---

## Requesting A2 CPU Quota

### Steps:

1. In the filter box, enter: **"A2 CPUS"**
2. Select the appropriate A2 CPU quota for us-central1
3. Click the **3 vertical dots** at the end of the quota row
4. Select "Edit quota"
5. Enter number of CPUs required
6. Provide justification (similar to GPU justification)
7. Click **"Next"**
8. Click **"Submit request"**

---

## Quotas Requested

- **NVIDIA A100 80GB GPUs**: 4 in us-central1
- **A2 CPUs**: [Number] in us-central1

---

## After Submitting Requests

**What happens next**:
1. You'll see a confirmation that the request was submitted
2. The quota page will show "Pending" status for your requests
3. Google will review your request (2-5 business days typically)
4. You'll receive an email when:
   - Request is approved
   - More information is needed
   - Request is denied (rare for legitimate use cases)

**While waiting**:
- Proceed with other setup tasks (install gcloud CLI, configure tools)
- Check email daily for approval notifications
- Check the quota page to see if status changed from "Pending" to approved

**If approved**:
- Quota page will show your new limit (e.g., 4 A100 GPUs)
- You can now deploy VMs that use those resources

**If denied or more info requested**:
- Respond to the email with additional details
- May need to verify your use case or provide more justification

---

## Approval Timeline

- **Typical for GPUs**: 2-5 business days (manual review)
- **Sometimes faster**: Minutes to hours (rare for GPU requests)
- **New accounts**: May take longer or require additional verification
- **Notification**: Email sent to your Google account

⚠️ **Do not proceed with cluster deployment until quotas are approved**

---

**Document Version**: 1.1
**Last Updated**: 2025-10-28