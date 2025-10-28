# Tutorial: Configuring the AF3 Cluster
## AlphaFold 3 Cluster - Dry Run Documentation

**Status**: Configuration planning (not deployed)
**Project ID**: `af3-cluster-dryrun`

---

## Clone Cluster Toolkit

```bash
cd ~/Desktop/google_cloud_compute_setup_documentation
git clone https://github.com/GoogleCloudPlatform/cluster-toolkit.git
cd cluster-toolkit/examples/science/af3-slurm/
```

---

## Understanding the Configuration Files

Two files work together:

1. **`af3-slurm.yaml`** = Blueprint (infrastructure definition) - don't edit
2. **`af3-slurm-deployment.yaml`** = Deployment variables - **edit this**

The deployment file contains: project settings, bucket names, node counts, etc.

---

## What is a GCS Bucket?

**GCS = Google Cloud Storage**

A bucket is a cloud storage container that:
- Stores large files (model weights, databases)
- All cluster nodes can access
- Persists even if VMs are deleted
- Names must be globally unique (like domain names)

---

## Our Configuration Choices

**Use case**: Structure prediction with precomputed MSAs

**Decisions**:
1. **Skip datapipeline partition** (don't need MSA computation)
2. **Use 80GB A100 GPUs** (a2-ultragpu-1g machines)
3. **4 GPUs maximum** (match quota request - see `tutorial_quota_requests.md`)
4. **Skip database bucket** (using precomputed MSAs, no template search)
5. **Need model weights bucket** (for AF3 parameters)

---

## Configure the Deployment

Backup the original:
```bash
cp af3-slurm-deployment.yaml af3-slurm-deployment.yaml.original
```

Edit `af3-slurm-deployment.yaml` with these changes:

### Section 1: Project Settings
```yaml
vars:
  deployment_name: af3-slurm
  project_id: af3-cluster-dryrun        # YOUR PROJECT ID
  region: us-central1                    # MATCH QUOTA REQUEST
  zone: us-central1-a                    # MATCH QUOTA REQUEST
```

### Section 2: Buckets
```yaml
  modelweights_bucket: "af3-dryrun-weights"   # PLAN BUCKET NAME
  database_bucket: ""                          # SKIP DATABASES
```

### Section 3: Default Partitions
```yaml
  default_datapipeline_partition: $(vars.datapipeline_c3dhm_partition)
  default_datapipeline_timeout: 5400
  default_inference_partition: $(vars.inference_a2u_partition)    # CHANGE TO A2U
  default_inference_timeout: 3600
```

### Section 4: Datapipeline - Disable
```yaml
  datapipeline_c3dhm_partition:
    name: datac3d
    machine_type: c3d-highmem-180
    memory: 60
    cpu_count: 8
    node_count_static: 0
    node_count_dynamic: 0              # SET TO 0
```

### Section 5: Inference G2 - Disable
```yaml
  inference_g2_partition:
    name: infg2
    machine_type: g2-standard-12
    memory: 46
    cpu_count: 12
    node_count_static: 0
    node_count_dynamic: 0              # SET TO 0
```

### Section 6: Inference A2 - Disable
```yaml
  inference_a2_partition:
    name: infa2
    machine_type: a2-highgpu-1g
    memory: 80
    cpu_count: 12
    node_count_static: 0
    node_count_dynamic: 0              # SET TO 0
```

### Section 7: Inference A2 Ultra - Enable
```yaml
  inference_a2u_partition:
    name: infa2u
    machine_type: a2-ultragpu-1g       # 80GB A100
    memory: 160
    cpu_count: 12
    node_count_static: 0
    node_count_dynamic: 4              # MATCH QUOTA (4 GPUs)
```

---

## Validate Configuration Against Quotas

Check against `tutorial_quota_requests.md`:

| Resource | Quota Requested | Config Value | Match? |
|----------|----------------|--------------|--------|
| A100 80GB GPUs | 4 | node_count_dynamic: 4 | ✓ |
| Region | us-central1 | region: us-central1 | ✓ |
| Zone | us-central1-a | zone: us-central1-a | ✓ |
| C3D CPUs | Not requested | node_count: 0 | ✓ |

Configuration matches quota requests.

---

## What Will Be Deployed

When you run `terraform apply` (after quota approval):

**Infrastructure**:
- VPC network and firewall rules
- Login node (for SSH and job submission)
- Controller node (Slurm scheduler)
- Compute nodes (0-4 A100 nodes, autoscaling)

**Storage**:
- GCS bucket mounted to all nodes
- Shared filesystem for jobs

**Software**:
- AlphaFold 3 container
- Slurm job scheduler
- Job submission scripts

**Not deployed yet** - this is configuration only.

---

## Create GCS Bucket (When Ready)

After quota approval, create the model weights bucket:

```bash
gsutil mb -p af3-cluster-dryrun -l us-central1 gs://af3-dryrun-weights/
```

Upload AF3 model weights:
```bash
gsutil -m cp /path/to/af3/weights/* gs://af3-dryrun-weights/
```

---

## Configuration Checklist

Completed:

- [x] Original file backed up (af3-slurm-deployment.yaml.original)
- [x] Configuration file edited (af3-slurm-deployment.yaml)
- [x] Project ID set (af3-cluster-dryrun)
- [x] Region/zone match quota requests (us-central1/us-central1-a)
- [x] Inference partition configured (A2 Ultra, 4 nodes)
- [x] Datapipeline disabled (0 nodes)
- [x] Database bucket skipped (empty string)
- [x] Model weights bucket name planned (af3-dryrun-weights)
- [x] Configuration validated against quotas

Still needed:

- [ ] **Quotas approved** (WAIT FOR THIS)
- [ ] GCS bucket created
- [ ] AF3 model weights uploaded

---

## Next Steps

**Wait for quota approval** (2-5 business days)

When approved, see next tutorial for:
1. Creating GCS bucket
2. Uploading AF3 model weights
3. Deploying the cluster

---

**Document Version**: 1.1
**Last Updated**: 2025-10-28