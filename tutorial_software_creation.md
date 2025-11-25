# Tutorial: Building AlphaFold 3 Software Image
## AlphaFold 3 Cluster - Dry Run Documentation

**Status**: Completed
**Completed**: <DATE>
**Account**: <EMAIL>
**Project ID**: `af3-cluster-dryrun`

---

## Prerequisites

- gcloud CLI configured and authenticated
- Project created and billing enabled
- Sufficient quota for Cloud Build resources
- Application Default Credentials (ADC) configured

---

## Overview

This tutorial covers building the AlphaFold 3 software container image using Google Cloud Build and Apptainer (formerly Singularity). The process creates a custom container that will be deployed across all cluster compute nodes.

**Time required**: 45-60 minutes

---

## Clone Software Computing Examples Repository

Navigate to home directory and clone repository:

```bash
cd ~
git clone https://github.com/GoogleCloudPlatform/scientific-computing-examples.git
cd scientific-computing-examples/apptainer/builders/cloud/buildstep
```

**What this provides**: Build tools and configurations for creating Apptainer containers in Cloud Build.

---

## Create Cloud Build Environment

### Submit Initial Build Configuration

```bash
gcloud builds submit --config cloudbuild.yaml .
```

**Expected time**: Several minutes

**What this does**: Sets up the Cloud Build environment with necessary dependencies.

### Create Worker Pool

```bash
gcloud builds worker-pools create mypool --region=us-central1 --worker-disk-size=100 --worker-machine-type=e2-highmem-8
```

**Flags**:
- `--region`: Must match cluster region (`us-central1`)
- `--worker-disk-size`: 100GB disk for build process
- `--worker-machine-type`: High-memory machine for container builds

**Output**: Worker pool creation confirmation.

**Important**: Worker pool incurs costs while active. Remove after build completes.

---

## Create Cloud Repositories

Create artifact repositories for storing container images:

```bash
gcloud artifacts repositories create docker --repository-format=docker --location=us
gcloud artifacts repositories create sifs --repository-format=docker --location=us
```

**Repositories created**:
- `docker`: Docker container images
- `sifs`: Singularity/Apptainer SIF files

**Location**: `us` (multi-region for reliability)

**Output**: Repository creation confirmation for each.

---

## Build the Software

### Set Project ID Variable

```bash
PROJECT_ID=$(gcloud config get-value project)
```

Captures current project ID for use in build command.

### Submit Build Job

```bash
gcloud builds submit --region=us-central1 \
  --config=~/google_cloud_compute_setup_documentation/cluster-toolkit/examples/science/af3-slurm/adm/apptainer_cloudbuild.yaml \
  --worker-pool=projects/${PROJECT_ID}/locations/us-central1/workerPools/mypool
```

**Important notes**:
- Path assumes `google_cloud_compute_setup_documentation` is in home directory
- Adjust path if repository cloned elsewhere
- Build uses worker pool created earlier

**Expected time**: 30-45 minutes

**What this builds**:
- AlphaFold 3 Apptainer container
- All required dependencies and libraries
- GPU support (CUDA, cuDNN)

**Output**: Build logs stream to terminal. Success message on completion.

---

## Remove the Build Environment

After build completes, remove worker pool to stop incurring costs:

```bash
gcloud builds worker-pools delete mypool --region=us-central1
```

**Confirmation prompt**: Type `Y` to confirm deletion.

**Important**: Delete immediately after build completes to minimize costs.

---

## Verify Upload

### Navigate to Artifact Registry

Visit Artifact Registry in Cloud Console:
```
https://console.cloud.google.com/artifacts?project=af3-cluster-dryrun
```

Or navigate via Console:
1. Open main menu (☰)
2. Select **Artifact Registry**

### Confirm Repositories

Verify three repositories exist:
- `docker`: Docker format repository
- `gcr.io`: Legacy Container Registry (auto-created)
- `sifs`: Apptainer SIF repository

### Check Container Images

Click into `sifs` repository:
- Should contain AlphaFold 3 container image
- Note image name and tag for deployment configuration

---

## Build Artifacts

**Container location**: `us-docker.pkg.dev/${PROJECT_ID}/sifs/alphafold3`

**Size**: Approximately 5-10 GB

**Purpose**: Deployed to all compute nodes during cluster creation.

---

## Costs

**Cloud Build**:
- Worker pool: ~$0.25-0.50/hour (e2-highmem-8)
- Build time: ~45 minutes
- Estimated cost: $0.20-0.40 per build

**Artifact Registry**:
- Storage: $0.10/GB/month
- Container size: 5-10GB
- Estimated cost: $0.50-1.00/month

**Important**: Delete worker pool after build to avoid ongoing charges.

---

## Troubleshooting

**Error: "Worker pool not found"**
- Verify region matches: `us-central1`
- Check worker pool created successfully

**Error: "Permission denied"**
- Verify Application Default Credentials configured
- Check Cloud Build API enabled
- Verify service account permissions

**Build fails or times out**
- Check Cloud Build logs in Console
- Verify sufficient quota for build resources
- Increase worker-disk-size if disk space error

**Slow build**
- Normal for first build (30-45 minutes)
- Subsequent builds may use cached layers

---

## Checklist

Before proceeding to cluster deployment:

- [ ] scientific-computing-examples repository cloned
- [ ] Cloud Build environment configured
- [ ] Worker pool created
- [ ] Artifact repositories created (docker, sifs)
- [ ] Build submitted and completed successfully
- [ ] Worker pool deleted
- [ ] Container image visible in Artifact Registry
- [ ] Container name/tag recorded

---

## Next Steps

After software image built:
- Configure cluster deployment YAML with container image path
- Generate Terraform configuration
- Proceed with cluster deployment

See: `tutorial_terraform_planning.md`

---

**Document Version**: 1.0
**Last Updated**: 2025-10-28
**Status**: Completed