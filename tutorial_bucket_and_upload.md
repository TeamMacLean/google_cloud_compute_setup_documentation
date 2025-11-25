# Tutorial: Creating GCS Buckets and Uploading Data
## AlphaFold 3 Cluster - Dry Run Documentation

**Status**: Completed
**Completed**: <DATE>
**Account**: <EMAIL>
**Project ID**: `af3-cluster-dryrun`

---

## Prerequisites

- Quota approval received
- gcloud CLI configured
- AF3 model weights available locally or on HPC storage

---

## Create GCS Buckets

### Bucket Naming

Bucket names must be **globally unique** across all of Google Cloud.

**Our buckets**:
- Weights: `af3-dryrun-weights`
- Databases: `af3-dryrun-databases`

**Production buckets**: Choose unique names (e.g., `kamounlab-af3-weights`, `kamounlab-af3-databases`)

### Create Weights Bucket Command

```bash
gsutil mb -p af3-cluster-dryrun -l us-central1 gs://af3-dryrun-weights/
```

**Flags**:
- `-p` : Project ID
- `-l` : Location (region) - must match cluster region
- `gs://` : Google Storage protocol

**Output**: Bucket created confirmation.

### Create Database Bucket Command

```bash
gsutil mb -p af3-cluster-dryrun -l us-central1 gs://af3-dryrun-databases/
```

**Important**: Region must match cluster region (`us-central1` in this case) for optimal performance and to avoid egress charges.

**Output**: Bucket created confirmation.

---

## Upload AF3 Model Weights

### Locate Weights

**Your situation**: Weights stored on HPC isilon storage
**File**: `af3.bin` or similar (provided by Google DeepMind)

### Transfer from HPC to Local

If weights on remote HPC:
```bash
# SSH to HPC and copy to local machine
scp user@hpc:/path/to/af3.bin ~/Downloads/
```

Or mount HPC storage and access directly.

### Upload to GCS Bucket

Single file:
```bash
gsutil cp ~/Downloads/af3.bin gs://af3-dryrun-weights/
```

Multiple files (if weights split):
```bash
gsutil -m cp ~/Downloads/af3_weights/* gs://af3-dryrun-weights/
```

**Flag `-m`**: Parallel upload for faster transfer

**Expected time**: Depends on file size and connection speed
- ~300MB file: Few minutes
- ~1GB file: 5-10 minutes

---

## Verify Upload

List bucket contents:
```bash
gsutil ls gs://af3-dryrun-weights/
```

Should show uploaded files.

Check file size matches:
```bash
gsutil ls -lh gs://af3-dryrun-weights/
```

Shows file sizes in human-readable format.

---

## Optional: Upload Additional Data

If uploading precomputed MSAs or other data:

```bash
# Create subdirectory structure
gsutil cp -r ~/my_msas/ gs://af3-dryrun-weights/msas/
```

Maintains directory structure in bucket.

---

## Bucket Permissions

**Default**: Project service accounts can access
**VMs will**: Automatically have read access via service account

No additional permission configuration needed for cluster VMs.

---

## Storage Costs

**Pricing** (us-central1, Standard storage):
- $0.020 per GB per month
- No egress charges within same region

**Example**:
- 300MB weights file = ~$0.006/month
- 1GB data = ~$0.02/month

Minimal cost for model weights.

---

## Security Considerations

**AF3 weights are restricted** - only for licensed users.

**Bucket security**:
- Not publicly accessible
- Only project resources can access
- Consider bucket-level IAM if sharing across projects

**For production**: Review access policies with security team.

---

## Test Access

Download file back to verify:
```bash
gsutil cp gs://af3-dryrun-weights/af3.bin ~/test_download.bin
```

Compare checksums:
```bash
# Original file
md5sum ~/Downloads/af3.bin

# Downloaded file
md5sum ~/test_download.bin
```

Should match.

---

## Troubleshooting

**Error: "Bucket name already exists"**
- Bucket names are globally unique
- Choose different name

**Error: "Permission denied"**
- Verify gcloud authentication: `gcloud auth list`
- Verify project: `gcloud config get-value project`

**Slow upload**
- Use `-m` flag for parallel transfer
- Check network connection
- Consider using GCP Cloud Shell for faster upload

---

## Checklist

Before cluster deployment:

- [ ] Weights bucket created in correct region
- [ ] Database bucket created in correct region
- [ ] AF3 weights uploaded
- [ ] Upload verified with `gsutil ls`
- [ ] File sizes match original
- [ ] Bucket names match deployment config

---

## Next Steps

After bucket and data ready:
- Deploy cluster infrastructure
- Cluster VMs will mount bucket automatically
- Submit test AF3 job

See: Deployment tutorial (when created)

---

**Document Version**: 2.0
**Last Updated**: 2025-10-28
**Status**: Completed